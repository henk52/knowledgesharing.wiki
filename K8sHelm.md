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

### Files

* .helmignore
* Chart.lock
* Chart.yaml
* templates
* values*.yaml


| File/Directory | Required | Notes |
|----------------|----------|-------|
| Chart.yaml     | yes      | metadata about the helm chart TODO embellish |
| templates/     | yes(*)   | kubernets resourcesin yaml format. *) not required if dependencies are declared in Chart.yaml |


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
* charts/ - store sub-charts that are depeendencies of the top level chart
* .helmignore


Helm plugins

* helm secrets
* helm unittest
* helm monitor

`helm plugin CMD`