# DevOps Monitoring

## Introduction

### Purpose

### References

* http://www.devopsbookmarks.com/
* https://docs.docker.com/v17.09/engine/userguide/networking/default_network/binding/
* https://devops.com/


## Installing and configuring

### Set-up the host

1. sudo sysctl -w vm.max_map_count=262144
  * for the elk stack to run
  * https://github.com/docker-library/elasticsearch/issues/111


#### Set-up forwarding to ELK

1. docker run --publish-all=true --name elk docker.io/sebp/elk
2. docker ps
  * 5044 - logstash
  * 5601 - kibana
  * 9200 - elasticsearch - REST
  * 9300 - elasticsearch - for nodes communication



1.  docker inspect 8a57a403e858 | grep IPAddress

NOT NEEDED
2. sudo iptables -t nat -A PREROUTING -i eno1 -p tcp --dport 5601 -j DNAT --to 172.17.0.2:5601
  * eno1 - The NIC that is connected to the lan
  * 5601 - kibana
5. sudo iptables-save 

#### debugging
* sudo tcpdump -nn  -i eno1 port 5601

### ELK
1. docker pull sebp/elk

### Grafana 
1. docker pull grafana/grafana
2. docker run --publish-all=true --name grafana grafana/grafana


https://discuss.elastic.co/t/grafana-6-1-4-502-error-connecting-to-elasticsearch-7-0-0-datasource/178766/3

### prometheus

1. docker pull prom/prometheus