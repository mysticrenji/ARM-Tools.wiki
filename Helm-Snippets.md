
https://masterminds.github.io/sprig/

Helm dry run-

helm install dry-run --debug [chartname] [chartlocation]

Remove extra lines in the helm template-

{{- if eq .Values.infra.region "us-e" }}
ha: true
{{- end }}