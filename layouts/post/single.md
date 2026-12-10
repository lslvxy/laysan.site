# {{ .Title }}

- **URL**: {{ .Permalink }}
- **Published**: {{ .Date.Format "2006-01-02" }}
{{- if ne .Lastmod .Date }}
- **Updated**: {{ .Lastmod.Format "2006-01-02" }}
{{- end }}
{{- with .Params.categories }}
- **Categories**: {{ delimit . ", " }}
{{- end }}
{{- with .Params.tags }}
- **Tags**: {{ delimit . ", " }}
{{- end }}

---

{{ .RawContent -}}
