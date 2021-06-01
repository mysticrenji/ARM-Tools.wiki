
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

Template can be read from tpl file

We can indents for content taken from a template tpl file. In the main file, include piping with indent as below

 {{ include "mychart.version" . | indent 4 }}
 
Github as Helm Repo

Create a repo with index.yaml
helm repo index .
git add and push