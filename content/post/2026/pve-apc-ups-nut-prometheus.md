---
title: "PVE 9 的 APC UPS 关机策略与 Prometheus 监控"
date: 2026-12-02
comments: on
categories: [PVE]
tags: [PVE, UPS, NUT, Prometheus, Grafana, Alloy]
id: 202612020047
no_image: https://cdn.jsdelivr.net/gh/lslvxy/imgs@main/pics/20230406161428.jpg
description: "记录 APC Back-UPS 从 apcupsd 迁移到 NUT、停电 5 分钟关机、用 nut_exporter 采集 UPS 指标，以及通过 Grafana Alloy 把 PVE 9 指标写入 Prometheus 的配置和验证过程。"
---

家里的 APC Back-UPS BK650M2-CH 通过 USB 接在 PVE 宿主机上。此前由 `apcupsd` 负责停电关机，这次把它迁到 Network UPS Tools（NUT），把持续断电的关机等待时间从 30 秒调到 5 分钟，再把 UPS 指标接入已有的 Prometheus 和 Grafana。排查过程中还清理了一个指向旧 OpenTelemetry Collector 的抓取任务。[此前的 PVE 9 与 Alloy 配置](/2026/04/pve-opentelemetry-grafana-alloy/)

## 两条指标链路

177 是 PVE 宿主机，121 是运行 Prometheus 和 Grafana 的 LXC，Alloy 也部署在 121。配置示例中的 `<PVE_INTERNAL_ADDR>` 和 `<MONITOR_INTERNAL_ADDR>` 分别替换为 PVE 宿主机和监控容器在内部网桥上的地址。UPS 指标由 Prometheus 主动抓取，PVE 宿主机指标由 `pvestatd` 主动推送。

```text
APC UPS ──USB──> NUT ──本机 3493──> nut_exporter:9199
                                         ↑ Prometheus 每 15 秒抓取

PVE pvestatd ──OTLP HTTP──> Alloy:4318 ──Remote Write──> Prometheus
                                                          ↑ Grafana 查询
```

停电判断和关机都在 177 本机完成。即使 121 停机，NUT 也能继续读取 USB UPS 并执行关机策略。

## PVE 宿主机 177 上的 NUT 配置

Debian 13 的 `nut-client` 与 `apcupsd` 存在包冲突。我先保留原配置和回装包，确认 UPS 处于市电在线状态，再切换到 Debian 的 `nut-server` 和 `nut-client`。切换前用 `apt-get -s install nut-server nut-client` 可以看到软件包会怎样变动。

Debian 13 自带的 NUT 2.8.1 能读取这台 UPS 的状态。USB 探测还发现，这台 APC 把来电恢复所需的指令放在厂商自定义的 `APCGeneralCollection` 下，旧驱动缺少对应的 `shutdown.return` 映射。我沿用 Debian 打包的 `upsd` 和 `upsmon`，从 NUT 上游的 Debian 13 构建包 `nut-server_2.8.5.1904+g61b83b63-0_amd64.deb` 提取 `usbhid-ups` 2.8.5.1，放在 `/usr/local/lib/nut/`。换上这个包含修复的驱动后，实机命令列表出现了 `shutdown.return`。[APC 型号兼容记录](https://networkupstools.org/ddl/APC/Back-UPS_BK650M2-CH.html) · [NUT 上游修复](https://github.com/networkupstools/nut/pull/3566)

`/etc/nut/nut.conf` 使用本机独立模式。`/etc/nut/upsd.conf` 只配置 `LISTEN localhost 3493`，让 `upsmon` 和 exporter 在本机访问。

```ini
MODE=standalone
NUT_CONFPATH=/etc/nut
NUT_STATEPATH=/run/nut
NUT_ALTPIDPATH=/run/nut
```

`/etc/nut/ups.conf` 把驱动目录指向 `/usr/local/lib/nut`，开机和关机时会用同一个驱动。

```ini
driverpath = /usr/local/lib/nut
statepath = /run/nut
maxretry = 3

[apc-ups]
    driver = usbhid-ups
    port = auto
    vendorid = 051d
    productid = 0002
    desc = "APC Back-UPS BK650M2-CH"
    pollinterval = 2
    pollfreq = 5
    ignorelb
    override.battery.charge.low = 21
    override.battery.runtime.low = 601
```

用电池供电时，**持续断电 5 分钟、电量 ≤20%、预计续航 ≤10 分钟**，任一条件先满足就触发关机。这里的驱动用 `<` 对整数电量和剩余秒数判断低电，所以配置写 `21` 和 `601`，才包含恰好 20% 和 600 秒的边界。[当前驱动的低电判断](https://github.com/networkupstools/nut/blob/61b83b63/drivers/dstate.c)

`upsd.users` 中为本机 `upsmon` 账户配置 `upsmon primary` 权限。`upsmon.conf` 的 `MONITOR` 行使用同一密码，下面的 `CHANGE_ME` 是占位符。两份含密码的配置由 `root:nut` 持有，权限为 `0640`。

```ini
MONITOR apc-ups@localhost 1 upsmon CHANGE_ME primary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h now"
POWERDOWNFLAG /etc/killpower
POLLFREQ 2
POLLFREQALERT 2
HOSTSYNC 15
DEADTIME 15
FINALDELAY 0
NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONBATT SYSLOG+EXEC
NOTIFYFLAG ONLINE SYSLOG+EXEC
```

`/etc/nut/upssched.conf` 在进入电池供电时启动两个定时器，恢复市电时取消。60 秒的定时器只写一条通知日志。300 秒的定时器到期后，回调再次确认 UPS 仍处于 `OB`，再通过 `upsmon` 发起强制关机流程。Debian 的关机钩子会在系统关机末期按 `POWERDOWNFLAG` 调用驱动。[NUT 定时器和提前关机文档](https://github.com/networkupstools/nut/blob/master/docs/scheduling.txt)

```ini
CMDSCRIPT /etc/nut/apc-upssched-cmd
PIPEFN /run/nut/upssched/upssched.pipe
LOCKFN /run/nut/upssched/upssched.lock

AT ONBATT apc-ups@localhost START-TIMER on-battery-shutdown 300
AT ONBATT apc-ups@localhost START-TIMER on-battery-notify 60
AT ONLINE apc-ups@localhost CANCEL-TIMER on-battery-shutdown
AT ONLINE apc-ups@localhost CANCEL-TIMER on-battery-notify
```

`/etc/nut/apc-upssched-cmd` 由 `root:nut` 持有，权限为 `0750`。定时器的套接字目录由 Debian 的 NUT 软件包创建。

```sh
#!/bin/sh
set -eu

status=$(/usr/bin/upsc apc-ups@localhost ups.status 2>/dev/null) || exit 0
case " $status " in
  *" OB "*) ;;
  *) exit 0 ;;
esac

case "$1" in
  on-battery-shutdown)
    /usr/bin/logger -t nut-upssched -- "APC UPS on battery for 5 minutes, initiating shutdown"
    exec /usr/sbin/upsmon -c fsd
    ;;
  on-battery-notify)
    /usr/bin/logger -t nut-upssched -- "APC UPS on battery for 60 seconds"
    ;;
esac
```

## 用二进制安装 nut_exporter

177 的架构是 `x86_64`，使用 DRuggeri 的 Linux AMD64 发布文件。下载后按发布页公布的 SHA-256 校验，再把二进制安装到 `/usr/local/bin/nut_exporter`。[nut_exporter v3.3.0 发布页](https://github.com/DRuggeri/nut_exporter/releases/tag/v3.3.0)

```bash
asset=nut_exporter-v3.3.0-linux-amd64
curl -fL -o "$asset" \
  "https://github.com/DRuggeri/nut_exporter/releases/download/v3.3.0/$asset"
printf '%s  %s\n' \
  8183da720ff547b7be56cc60505a3e0b731ccbf23aa18b3e297159b261500d8a "$asset" \
  | sha256sum -c - && sudo install -m 0755 "$asset" /usr/local/bin/nut_exporter
```

`/etc/systemd/system/nut_exporter.service` 让 exporter 访问本机 `upsd`，并在内部网桥监听 `<PVE_INTERNAL_ADDR>:9199`。systemd 的地址规则放行回环和 121 的内部网地址。UPS 数据从 `/ups_metrics` 获取，`/metrics` 则提供 exporter 自身的指标。[nut_exporter 配置文档](https://github.com/DRuggeri/nut_exporter)

```ini
[Unit]
Description=Prometheus exporter for the local APC UPS
Wants=network-online.target nut-server.service
After=network-online.target nut-server.service

[Service]
DynamicUser=yes
ExecStart=/usr/local/bin/nut_exporter \
  --web.listen-address=<PVE_INTERNAL_ADDR>:9199 \
  --nut.server=localhost \
  --nut.vars_enable=battery.charge,battery.runtime,battery.voltage,battery.voltage.nominal,input.voltage,input.voltage.nominal,ups.load,ups.realpower.nominal,ups.status
Restart=on-failure
RestartSec=5s
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
IPAddressDeny=any
IPAddressAllow=localhost <MONITOR_INTERNAL_ADDR>/32

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nut_exporter.service
```

## 监控容器 121 上的 Alloy 与 Prometheus

PVE 的数据中心选项里添加一个 OpenTelemetry 指标服务器，Server 填 `<MONITOR_INTERNAL_ADDR>`，Port 填 `4318`。对应的 `/etc/pve/status.cfg` 条目如下。

```text
opentelemetry: prometheus
    server <MONITOR_INTERNAL_ADDR>
    port 4318
```

121 在 `/opt/monitor` 用 Docker Compose 运行 Alloy、Prometheus 和 Grafana。Alloy 通过 `4318` 接收 PVE 的 OTLP HTTP 数据，转换后写到 Compose 网络里的 `http://prometheus:9090/api/v1/write`。Prometheus 启动参数包含 `--web.enable-remote-write-receiver`，`9090` 由容器网络里的 Alloy 和 Grafana 访问。[Alloy 的 OTLP 转发文档](https://grafana.com/docs/alloy/latest/collect/opentelemetry-to-lgtm-stack/) · [Prometheus 启动参数](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/)

```hcl
otelcol.receiver.otlp "pve_receiver" {
  http {
    endpoint = ":4318"
  }

  output {
    metrics = [otelcol.exporter.prometheus.to_prometheus.input]
  }
}

otelcol.exporter.prometheus "to_prometheus" {
  forward_to = [prometheus.remote_write.local_prom.receiver]
}

prometheus.remote_write "local_prom" {
  endpoint {
    url = "http://prometheus:9090/api/v1/write"
  }
}
```

旧的 `pve-metrics` 抓取任务仍请求 `otel-collector:8889`，而这个容器早已停用。排查时直接查询 `proxmox_node_*`，发现最新样本距查询时间只有几秒，两次查询之间也有新数据入库。后来从 Compose 和 Prometheus 清掉了旧 Collector 的配置，并移除了旧镜像。新的 `pve-alloy` 抓取 Alloy 自己的 `12345/metrics`，用来观察接收和写入情况。目标名 `grafana-alloy.` 末尾的点让容器的 DNS 查询使用原名，避免附加外部搜索域。

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  - job_name: pve-alloy
    static_configs:
      - targets: ['grafana-alloy.:12345']

  - job_name: pve-apc-ups
    metrics_path: /ups_metrics
    params:
      ups: [apc-ups]
    static_configs:
      - targets: ['<PVE_INTERNAL_ADDR>:9199']
        labels:
          ups: apc-ups
```

单台 UPS 的响应里，电量、续航等指标没有 `ups` 标签。因此我在 Prometheus 的抓取目标上补了 `ups: apc-ups`，让仪表盘可以用同一组条件筛选。更新现有绑定挂载的配置文件后，用 `promtool` 检查，再通知 Prometheus 重载。

```bash
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker kill --signal=HUP prometheus
```

## Grafana 和复测

Grafana 复用已有的 Prometheus 数据源 `http://prometheus:9090`。UPS 仪表盘的 UID 是 `pve-apc-ups`。Compose 把 `grafana-nut-provider.yml` 挂到 `/etc/grafana/provisioning/dashboards/nut.yml`，把 `grafana-dashboards/nut/` 只读挂到 `/etc/grafana/provisioned-dashboards/nut`。Provider 的 `options.path` 指向后一个目录，面板 JSON 引用同一 Grafana 组织内已有的 Prometheus 数据源 UID。[Grafana 文件配置文档](https://grafana.com/docs/grafana/latest/administration/provisioning/)

用 Grafana Explore 或 Prometheus API 查询时，可以从下面这些表达式开始。

| 检查项 | PromQL |
| --- | --- |
| UPS 市电状态 | `network_ups_tools_ups_status{job="pve-apc-ups",ups="apc-ups",flag="OL"}` |
| UPS 电量 | `network_ups_tools_battery_charge{job="pve-apc-ups",ups="apc-ups"}` |
| UPS 续航（秒） | `network_ups_tools_battery_runtime{job="pve-apc-ups",ups="apc-ups"}` |
| PVE 近 1 分钟负载 | `proxmox_node_cpustat_avg1_ratio{job="proxmox-ve",node="pve"}` |
| PVE 内存样本距今（秒） | `time() - timestamp(proxmox_node_memory_memused_bytes{job="proxmox-ve",node="pve"})` |
| Alloy 远程写入失败数 | `prometheus_remote_storage_samples_failed_total{job="pve-alloy"}` |

这次确认了 UPS 在线，电量为 100%，预计续航约 26 分 32 秒。Prometheus 的自身监控、`pve-alloy` 和 `pve-apc-ups` 均为 `UP`，Grafana 的 9 个 UPS 面板查询均返回数据。清理旧 Collector 后，177 的 CPU、内存和磁盘仍有新样本入库。判断 PVE 推送是否正常时，可以连续查询 `timestamp(...)`，确认时间戳继续更新。

关机策略用隔离的 `upssched` 模拟进行了验证，确认能启动 300 秒计时、恢复市电时能取消。`upscmd -l apc-ups@localhost` 可以查看驱动是否列出 `shutdown.return`，`upsdrvctl -t shutdown` 可以预演关机时调用的驱动路径。真实断电、整机关闭和来电恢复尚未实测。
