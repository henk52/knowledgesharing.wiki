# DevOps Monitoring

## Introduction

### Purpose

### References

* http://www.devopsbookmarks.com/
* https://docs.docker.com/v17.09/engine/userguide/networking/default_network/binding/
* https://devops.com/
* Data
  * https://towardsdatascience.com/what-is-data-observability-40b337971e3e


## Installing and configuring

### Set-up the host

#### debugging
* sudo tcpdump -nn  -i eno1 port 5601

### ELK

1. sudo vi /etc/sysctl.conf
  * vm.max_map_count=262144
2. docker pull sebp/elk:5615
3. docker run --publish-all=true --name elk docker.io/sebp/elk:5615
4. docker ps
  * 5044 - logstash
  * 5601 - kibana
  * 9200 - elasticsearch - REST
  * 9300 - elasticsearch - for nodes communication
5.  docker inspect 8a57a403e858 | grep IPAddress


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

1. docker run --publish-all=true  -e COLLECTD=1 --name graphite graphiteapp/graphite-statsd


### prometheus

1. docker pull prom/prometheus

## Data Observability

### Data Observability pillars
See: https://towardsdatascience.com/what-is-data-observability-40b337971e3e

* Freshness: Freshness seeks to understand how up-to-date your data tables are, as well as the cadence at which your tables are updated. 
  * Freshness is particularly important when it comes to decision making; after all, stale data is basically synonymous with wasted time and money.
* Distribution: Distribution, in other words, a function of your data’s possible values, tells you if your data is within an accepted range. 
  * Data distribution gives you insight into whether or not your tables can be trusted based on what can be expected from your data.
* Volume: Volume refers to the completeness of your data tables and offers insights on the health of your data sources. If 200 million rows suddenly turns into 5 million, you should know.
* Schema: Changes in the organization of your data, in other words, schema, often indicates broken data. Monitoring who makes changes to these tables and when is foundational to understanding the health of your data ecosystem.
* Lineage: When data breaks, the first question is always “where?” Data lineage provides the answer by telling you which upstream sources and downstream ingestors were impacted, as well as which teams are generating the data and who is accessing it. Good lineage also collects information about the data (also referred to as metadata) that speaks to governance, business, and technical guidelines associated with specific data tables, serving as a single source of truth for all consumers.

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
