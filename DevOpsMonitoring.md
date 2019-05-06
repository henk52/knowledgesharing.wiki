# DevOps Monitoring

## Introduction

### Purpose

### References

* http://www.devopsbookmarks.com/
* https://docs.docker.com/v17.09/engine/userguide/networking/default_network/binding/
* https://devops.com/


## Installing and configuring

### Set-up the host



#### Set-up forwarding to ELK

1. sudo sysctl -w vm.max_map_count=262144
2. docker run --publish-all=true --name elk docker.io/sebp/elk:5615
3. docker ps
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

1. sudo vi /etc/sysctl.conf
  * vm.max_map_count=262144
2. docker pull sebp/elk

### Grafana 
* https://fabianlee.org/2017/01/15/grafana-connecting-to-an-elasticsearch-datasource/
* https://grafana.com/docs/features/datasources/elasticsearch/
* https://qbox.io/blog/how-to-use-grafana-to-pull-data-from-elasticsearch


1. docker pull grafana/grafana
2. docker run --publish-all=true --name grafana grafana/grafana
3. connect with browser to grafane
4. login as admin and pw admin
5. change the password


#### Add elasticsearch as source to grafana

1. click add resource
2. HTTP
  * url: http://172.17.0.2:9200
    * The 172.17.0.2 is the docker net ip address
    * the 9200 is the actual exposed port, even if the public port is set to 32772
  * Access: Server
3. Elasticsearch details
  * Index Name: [pipelineinfo-]YYYY.MM.DD
  * Pattern: Daily


https://discuss.elastic.co/t/grafana-6-1-4-502-error-connecting-to-elasticsearch-7-0-0-datasource/178766/3

### Graphite
* https://hub.docker.com/r/graphiteapp/graphite-statsd/


### prometheus

1. docker pull prom/prometheus

## Trouble shooting

### Troubleshooting grafana

#### Grafana getting 502 when trying to connect to elasticsearch

I had to use  the IP address on the docker container net and the actual port 9200 not the one on the public network.

http://172.17.0.2:9200

## Troubleshooting

### ELK Troubleshooting

#### vm.max_map_count
1. sudo sysctl -w vm.max_map_count=262144
  * for the elk stack to run
  * https://github.com/docker-library/elasticsearch/issues/111
