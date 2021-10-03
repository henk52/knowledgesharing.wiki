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

```text
first-chart/
first-chart/values.yaml
first-chart/templates
first-chart/templates/_helpers.tpl
first-chart/templates/deployment.yaml
first-chart/templates/serviceaccount.yaml
first-chart/templates/hpa.yaml
first-chart/templates/ingress.yaml
first-chart/templates/NOTES.txt
first-chart/templates/service.yaml
first-chart/templates/tests
first-chart/templates/tests/test-connection.yaml
first-chart/Chart.yaml
first-chart/charts
first-chart/.helmignore
```
