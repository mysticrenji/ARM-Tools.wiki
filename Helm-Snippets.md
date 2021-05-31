
https://masterminds.github.io/sprig/

Helm dry run-

helm install dry-run --debug [chartname] [chartlocation]

Remove extra lines in the helm template-

{{- if eq .Values.infra.region "us-e" }}
ha: true
{{- end }}

Template in Helm -

 {{- define "mychart.systemlables" }}
   labels:
     drive: ssd
     machine: frontdrive
     rack: 4c
     vcard: 8g
 {{- end }}

Value has to called using template -  
 {{- template "mychart.systemlables" }}
 