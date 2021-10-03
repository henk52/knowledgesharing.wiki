# Helm

* helm install first-chart .
* 

### Installation

1. sudo snap install helm


#### Creating your own chart

1. mkdir helm-course
2. cd helm-course
3. helm create first-chart
4. find first-chart

* values.yaml - various config values?
* templates/
  * _helpers.tpl
  * deployment.yaml
  * serviceaccount.yaml
  * hpa.yaml
  * ingress.yaml
  * NOTES.txt
  * service.yaml
  * tests/
    * test-connection.yaml
* Chart.yaml
* charts/ - store sub-charts that are depeendencies of the top level chart
* .helmignore
