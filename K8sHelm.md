# Helm

* helm create first-chart
* helm lint .
* helm template first-chart .
  * show how changes you have made?
* helm install first-chart .
* helm upgrade first-chart .
* helm history first-chart
* helm rollback first-chart
  * helm rollback first-chart 2
* helm show values bitnami/wordpress --version 13.2.1

## Helm Chart

The primary purpose of a Helm chart is to create and manage the Kubernetes resources that make up an application(Lrn).

### Files

* .helmignore
* Chart.lock
* Chart.yaml
* templates
* values*.yaml


|  File/Directory     | Required | Notes |
|---------------------|----------|-------|
| .helmignore         | no       | list of files and dirs that should be omitted from the hellm chart's packaging. |
| Chart.lock          | (*)      | A files used to save the previously applied dependency versions. *) Helm's dependency mgmt will create if missing. |
| Chart.yaml          | yes      | metadata about the helm chart TODO embellish |
| charts/             | (*)      | store sub-charts that are dependencies of the top level chart *) Helm's dependency mgmt will create if missing. |
| crds/               | no       | Custom Resource Definition(CRD) YAML resources to be installed before resources under 'templates/' TODO figure out what this is about??? |
| LICENSE             | no       | charts license. |
| README.md           | no(*)       |  *) every chart should contain this file as a best practice. |
| templates/          | yes(*)   | defines the Kubernetes resources to be deployed *) not required if dependencies are declared in Chart.yaml |
| templates/NOTES.txt | no       | Provide usage instructions during chart installation. displayed in the terminal when someone downloads this chart. |
| values.yaml         | no(*)    | Charts default values. *) every chart should contain this file as a best practice. |
| values.schema.json  | no       | charts values schema in JSON format. |

#### Types

* string: 
* integer: 
* boolean:
  * true
  * false
  * yes
  * no
  * on
  * off
  * y
  * n
  * Y
  * N
* list

#### Go templates '{{ }}'

It seems that '{{ }}' are referred to as Go templates(lrn103)

* Go templates beginning with `.Values` will reference values defined in a values.yaml
* https://helm.sh/docs/chart_template_guide/builtin_objects/


* .Release - provided by helm/read from helm


#### templates/

It seems like this contains the .yaml files you would normally use for kubernetes, like configmap.yaml, service.yaml etc.

These files are templating files, which can contain references to variables '{{ .Release.Name }}', these templates will be rendered into full kubernetes yaml files, during install and upgrade.

#### values.yaml

This file declares all of a chart's default values, which are referenced by Go templates and processed by Helm to dynamically generate Kubernetes resources(lrn).

### Installing Helm

1. curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
2. sudo apt-get install apt-transport-https --yes
3. echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
4. sudo apt-get update
5. sudo apt-get install helm


#### Creating your own chart

1. mkdir helm-course
2. cd helm-course
3. helm create first-chart
4. find first-chart

* values.yaml - various config values? Used in the interpretation of the various other files like the files in 'templates/'
* templates/ - used for generating kubernetes manifests
  * _helpers.tpl
  * deployment.yaml
  * serviceaccount.yaml
  * hpa.yaml
  * ingress.yaml
  * NOTES.txt - displayed in the terminal when someone downloads this chart.
  * service.yaml
  * tests/
    * test-connection.yaml
* Chart.yaml
* charts/ - store sub-charts that are dependencies of the top level chart
* .helmignore


Helm plugins

* helm secrets
* helm unittest
* helm monitor

`helm plugin CMD`