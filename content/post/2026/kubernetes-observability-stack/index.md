---
title: "Kubernetes 观测实践：用 Alloy、Prometheus、Loki 和 Tempo 串起三种信号"
date: 2026-12-09T13:30:00+08:00
slug: kubernetes-observability-stack
description: "在 Kubernetes 用 Helm 部署 Alloy、Prometheus、kube-state-metrics、单体 Loki、单体 Tempo 和 Grafana，以普通 Spring Boot 验证指标、Pod 日志、OTLP 链路及双向跳转。"
categories: [Kubernetes]
tags: [Alloy, Prometheus, Loki, Tempo, Grafana, OpenTelemetry, Spring Boot]
comments: on
---

排查一次慢请求时，通常先从指标确认影响范围，再用日志找到具体请求，最后看 Trace 中的 Span 耗时。要让三步能连起来，应用需要把同一个 Trace ID 写进日志，Grafana 也需要知道如何把这个 ID 带到另一个数据源。

本文用一个只有 `GET /hello` 的 Spring Boot 应用，在 Kubernetes 搭一套单副本观测环境。Alloy 负责采集和转发，Prometheus、Loki、Tempo 各存一种信号，Grafana 提供查询入口。示例使用两个独立命名空间和临时存储，适合学习、开发和故障复现。

## 1. 三条数据路径

```text
Spring Boot /actuator/prometheus ─┐
kube-state-metrics /metrics ──────┴→ Alloy ── remote_write ─→ Prometheus ─┐
Spring Boot stdout → Pod 日志 API ───→ Alloy ── Loki push ────→ Loki ──────┼→ Grafana
Spring Boot OTLP HTTP /v1/traces ────→ Alloy ── OTLP HTTP ────→ Tempo ─────┘
```

| 信号 | 从哪里采集 | 到哪里查 |
| --- | --- | --- |
| 应用指标 | Alloy 抓 Spring Boot 的 `/actuator/prometheus` | Prometheus / PromQL |
| Kubernetes 对象状态 | kube-state-metrics 将 Pod、Deployment 和 ReplicaSet 状态转成指标，Alloy 抓取 | Prometheus / PromQL |
| 应用日志 | Alloy 通过 Kubernetes API 读取容器 stdout | Loki / LogQL |
| 请求链路 | Spring Boot 通过 OTLP/HTTP 将 Span 发到 Alloy | Tempo / TraceQL 或按 Trace ID 查询 |

kube-state-metrics 反映 API 对象的状态，例如 Deployment 实际有几个可用副本。容器实时 CPU 和内存用量需要另接 kubelet/cAdvisor 或相应的采集源。对于日志，示例使用单副本 Alloy Deployment 通过 Pod 日志 API 采集，RBAC 限定在演示应用的 namespace。大规模采集可评估按节点读取文件，减少 kubelet 和 API 的日志读取压力。 [Alloy Pod 日志采集说明](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.kubernetes/)

## 2. 用 Helm 部署基础组件

需要 Kubernetes、Helm 3 或兼容版本、JDK 21+、Maven、镜像构建工具。如果在远程集群运行，需要让节点能拉取演示镜像。下表的数字是 **Helm chart 版本**，用于复现本文的配置键名。

| 组件 | Chart | 版本 | 配置 |
| --- | --- | --- | --- |
| Prometheus | `prometheus-community/prometheus` | 31.0.2 | [values-prometheus.yaml](examples/values-prometheus.yaml) |
| kube-state-metrics | `prometheus-community/kube-state-metrics` | 9.1.1 | [values-kube-state-metrics.yaml](examples/values-kube-state-metrics.yaml) |
| Loki | `grafana/loki` | 7.7.0 | [values-loki.yaml](examples/values-loki.yaml) |
| Tempo | `grafana/tempo` | 1.24.4 | [values-tempo.yaml](examples/values-tempo.yaml) |
| Grafana | `grafana/grafana` | 10.5.15 | [values-grafana.yaml](examples/values-grafana.yaml) |
| Alloy | `grafana/alloy` | 1.16.0 | [values-alloy.yaml](examples/values-alloy.yaml) · [config.alloy](examples/config.alloy) · [RBAC](examples/alloy-rbac.yaml) |

可以逐个下载配置，也可以从博客仓库取完整示例。执行前检查当前 Kubernetes context。

```bash
git clone --depth 1 https://github.com/lslvxy/laysan.site.git
cd laysan.site/content/post/2026/kubernetes-observability-stack/examples

helm repo add grafana https://grafana.github.io/helm-charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl config current-context
kubectl create namespace observability-lab
kubectl create namespace telemetry-demo
kubectl apply -f alloy-rbac.yaml

helm upgrade --install prometheus prometheus-community/prometheus \
  --version 31.0.2 -n observability-lab -f values-prometheus.yaml
helm upgrade --install kube-state-metrics prometheus-community/kube-state-metrics \
  --version 9.1.1 -n observability-lab -f values-kube-state-metrics.yaml
helm upgrade --install loki grafana/loki \
  --version 7.7.0 -n observability-lab -f values-loki.yaml
helm upgrade --install tempo grafana/tempo \
  --version 1.24.4 -n observability-lab -f values-tempo.yaml
helm upgrade --install grafana grafana/grafana \
  --version 10.5.15 -n observability-lab -f values-grafana.yaml
helm upgrade --install alloy grafana/alloy \
  --version 1.16.0 -n observability-lab -f values-alloy.yaml \
  --set-file alloy.configMap.content=config.alloy

kubectl -n observability-lab get pods,svc
```

### Prometheus 和 kube-state-metrics

Prometheus 启用 `--web.enable-remote-write-receiver`，Alloy 把已抓取的样本写到 `http://prometheus-server/api/v1/write`。示例关闭 chart 自带的抓取任务，并单独部署 kube-state-metrics。这样应用和 Kubernetes 状态各只有一条抓取链路。Prometheus 的 **Targets** 页面此时为空也正常，实际抓取目标在 Alloy 里。用于高吞吐场景时，应单独评估写入后端和容量，Prometheus 文档将这个接收器定位在有限的用例。 [Prometheus remote write 接收接口](https://prometheus.io/docs/prometheus/3.16/querying/api/#remote-write-receiver)

kube-state-metrics 使用命名空间级 Role，只读取 `telemetry-demo`，示例启用 Deployment、Pod 和 ReplicaSet 三类对象的采集。

### Loki 和 Tempo 单体模式

- **Loki** 使用 `SingleBinary`、一个副本和 `replication_factor: 1`。TSDB 使用 schema v13，日志路径挂在 `/var/loki`。Alloy 调用 `/loki/api/v1/push`，Grafana 查询同一个 Loki Service。 [Loki 单体 Helm 安装说明](https://grafana.com/docs/loki/latest/setup/install/helm/install-monolithic/)
- **Tempo** 使用 `grafana/tempo` 单体 chart，一个进程负责接收、存储和查询。OTLP/HTTP 数据走 `4318`，Grafana 查询走 `3200`。本地块与 WAL 共用挂在 `/var/tempo` 的数据卷。 [Tempo Helm 部署说明](https://grafana.com/docs/tempo/latest/set-up-for-tracing/setup-tempo/deploy/kubernetes/helm-chart/)

示例用 `emptyDir` 存储指标、日志和 Trace。Pod 被替换后数据会丢失，配置的保留时长只约束存活期间的数据。长期使用时，为 Prometheus 和 Grafana 选择合适的持久卷，为 Loki 和 Tempo 规划对象存储、容量和访问控制。示例中的接收端和查询端只使用 ClusterIP，Grafana 通过本机端口转发访问。

### Alloy 的采集规则

`discovery.kubernetes` 只发现 `telemetry-demo` 中标记 `app=spring-demo` 的 Pod。指标抓取进一步要求 `prometheus.io/scrape: "true"`，并选择名为 `http` 的容器端口。日志沿用 `namespace`、`app`、`pod` 和 `container` 标签。Trace ID 只出现在日志正文中，避免按请求把 Loki 日志流切碎。

Spring Boot 将 Trace POST 到 Alloy 的 `/v1/traces`。Alloy 批处理后通过 `otelcol.exporter.otlphttp` 发到 Tempo。该 exporter 的 `endpoint` 写 Service 和端口，会自动附加 `/v1/traces`。

```bash
kubectl -n observability-lab port-forward svc/alloy 12345:12345
```

打开 `http://127.0.0.1:12345` 查看发现、抓取、转发组件的状态。若 Alloy 找不到 Pod，先看 namespace、标签选择器和 ServiceAccount 是否取得了 `get/list/watch pods` 与 `get pods/log` 权限。

## 3. 部署普通 Spring Boot 应用

示例基于 Spring Boot 4.2.0，依赖 Web MVC、Actuator、Micrometer Prometheus Registry 和 OpenTelemetry Starter。控制器每次访问 `/hello` 都记录一行 `hello request received`。 [应用源码](examples/demo/src/main/java/example/telemetry/DemoApplication.java) · [pom.xml](examples/demo/pom.xml) · [application.yaml](examples/demo/src/main/resources/application.yaml) · [Dockerfile](examples/demo/Dockerfile) · [Deployment](examples/demo.yaml)

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus
  tracing:
    sampling:
      probability: 1.0
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://alloy.observability-lab.svc:4318/v1/traces
  otlp:
    metrics:
      export:
        enabled: false
logging:
  pattern:
    correlation: 'trace_id=%X{traceId:-} span_id=%X{spanId:-} '
```

`/actuator/prometheus` 提供指标，OTLP 只发送 Trace，日志仍走 stdout。Spring MVC 请求处理期间，Micrometer Tracing 将 Trace ID 和 Span ID 写入日志的 MDC。演示使用 100% Trace 采样，便于每次请求后都能查询到 Trace。 [Spring Boot Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)

```bash
(cd demo && mvn clean package)
docker build -t spring-observability-demo:1.0.0 demo
kubectl apply -f demo.yaml
kubectl -n telemetry-demo rollout status deploy/spring-demo
kubectl -n telemetry-demo port-forward svc/spring-demo 18080:8080
```

在 OrbStack 这类共享镜像存储的环境，Pod 可直接用本地构建的镜像。kind 可以加载镜像，远程集群则应将镜像推到集群可用的 registry，并在清单中填写实际镜像地址。

另开一个终端，连续发几次请求，等待一次抓取和转发周期。

```bash
for i in 1 2 3 4 5; do
  curl -fsS http://127.0.0.1:18080/hello
done
kubectl -n telemetry-demo logs deploy/spring-demo | grep 'hello request received'
```

## 4. 在 Grafana 查询，并从日志跳到 Trace

在一个终端读取 chart 生成的 Grafana 管理员密码，在另一个终端保持端口转发运行。用 `admin` 登录 `http://127.0.0.1:3000`，打开 **Explore**，选最近 15 分钟。

```bash
kubectl -n observability-lab get secret grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
kubectl -n observability-lab port-forward svc/grafana 3000:80
```

### 指标和日志查询

在 Prometheus 选下面三条中的任意一条。应用抓取成功时 `up` 为 1。后两条分别查看应用累计收到的请求和 Deployment 可用副本。

```promql
up{job="spring-demo", namespace="telemetry-demo"}
http_server_requests_seconds_count{job="spring-demo", uri="/hello"}
kube_deployment_status_replicas_available{namespace="telemetry-demo", deployment="spring-demo"}
```

在 Loki 选下面的 LogQL。展开一条 `hello request received`，记下日志里的 `trace_id`。

```logql
{namespace="telemetry-demo", app="spring-demo"} |= "hello request received"
```

### Loki → Tempo

Loki 数据源的 **Derived fields** 从日志正文捕获 32 位十六进制 Trace ID。点击日志详情中的 **Open trace in Tempo**，Grafana 拿这个 ID 到 `uid: tempo` 的数据源查询。示例 provisioning 的核心字段如下。 [Grafana 日志与链路关联](https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/configure-trace-to-logs/)

```yaml
derivedFields:
  - name: TraceID
    datasourceUid: tempo
    matcherRegex: 'trace_id=([0-9a-f]{32})\b'
    url: '$${__value.raw}'
    urlDisplayLabel: Open trace in Tempo
```

### Tempo → Loki

打开 Trace，点选 `GET /hello` 的 Span，再选 **Logs for this span**。Tempo 数据源通过 `tracesToLogsV2` 把查询交给 `uid: loki`，先用稳定的 stream 标签缩小范围，再用 Trace ID 搜索日志正文。查询时间从 Span 的起止时间向前、向后各扩一分钟。

```yaml
tracesToLogsV2:
  datasourceUid: loki
  spanStartTimeShift: '-1m'
  spanEndTimeShift: '1m'
  filterByTraceID: false
  filterBySpanID: false
  customQuery: true
  query: '{namespace="telemetry-demo", app="spring-demo"} |= "trace_id=$${__span.traceId}"'
```

上面的双美元符号用于 provisioning 转义，使 Grafana 保存并在运行时展开 `${__value.raw}` 与 `${__span.traceId}`。示例的查询已经显式按 Trace ID 过滤，所以两个自动过滤开关关闭。这个写法会找出同一个 Trace 在该应用内的相关日志。如果需要只看当前 Span，可在自定义查询中追加 Span ID，或按日志字段重新配置默认过滤。 [Tempo 数据源 provisioning](https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/provision/)

## 5. 用同一个请求定位三条链路

| 现象 | 可以马上查什么 |
| --- | --- |
| Prometheus 没有应用指标 | 看 Alloy 是否发现 Pod、是否选中了 `http` 端口，再确认 remote write receiver 已开启 |
| Loki 有日志，日志没有 Tempo 链接 | 查看日志正文是否有非空的 `trace_id`，核对正则、Tempo UID 和 provisioning 后的变量 |
| 日志可以点开链接，Tempo 查不到 Trace | 用同一个 ID 直接查 Tempo，核对采样、OTLP 地址、协议和 Alloy exporter 的错误日志 |
| Tempo 有 Span，回查 Loki 为空 | 在 Loki 直接运行同一条 LogQL，核对标签、Trace ID 和时间窗口 |
| kube-state-metrics 没有其他 namespace 的数据 | 核对 `namespaces`、`collectors` 和对应 Role 的作用范围 |

一个完整的验收结果是同一次 `GET /hello` 有 Prometheus 请求样本，Loki 查到带 Trace ID 的日志，Tempo 按该 ID 找到 HTTP Span。两边的跳转共享这个 ID，排障时就能从一条具体日志走到整条请求链路，再回到同一时间段的应用日志。

2026-12-09 在 Kubernetes 开发集群的两个独立命名空间执行了本文示例。Prometheus 收到 `/hello` 的请求计数和 kube-state-metrics 副本指标，Loki 收到 Pod stdout。将 Grafana 已加载的 Derived field 提取结果用于 Tempo 查询，返回了对应的 HTTP Span。把这个 ID 带入 Tempo 数据源配置中的 LogQL，也查回了同一条日志。
