# Message transport

## Introduction

### Purpose

### References

* [RabbitMQ](https://www.rabbitmq.com/)
* [Official RabbitMQ docker images](https://hub.docker.com/_/rabbitmq/)

### Vocabulary

* AMQP: Advanced Message Queuing Protocol is the protocol used by RabbitMQ for messaging.

### Overview

## RabbitMQ

* https://www.rabbitmq.com/devtools.html
* [Joh19a - Part 1: RabbitMQ for beginners - What is RabbitMQ?](https://www.cloudamqp.com/blog/part1-rabbitmq-for-beginners-what-is-rabbitmq.html)

### RabbitMQ overview

The RabbitMQ supports one-way messages, if you need to reply then you need to create another exchange or another queue.

### RabbitMQ vocabulary

* Binding - connects an exchange with a queue using 'binding key'
* Binding key - A key that the exchange looks at to decide how to route the message to queues(Joh19a).
  * Think of the routing key like an address for the message(Joh19a).
* Broker - TODO fill out.
* Channel - A virtual connection inside a connection(Joh19a).
  * When publishing or consuming messages from a queue - it's all done over a channel(Joh19a).
* Connection - A TCP connection between your application and the RabbitMQ broker(Joh19a).
* Consumer - receieves messages from a queue.
* default (nameless) exchange -
  * compares routing key with the queue name
  * indirectly allows sending directly to queues
* direct, exchange type - The message is routed to the queues whose binding key exactly matches the routing key of the message(Joh19a).
* Exchange - is responsible for routing the messages to different queues with the help of bindings and routing keys(Joh19a).
  * Exchange compares routing key with binding key
* Fanout, exchange type - routes messages to all of the queues bound to the exchange(Joh19a).
* headers, exchange type - use the message header attributes for routing(Joh19a). TODO elaborate
* Message - Information that is sent from the producer to a consumer through RabbitMQ(Joh19a).
* Producer - emits messages to an exchange.
* Queue - Buffer that stores messages.
* Routing key - 
* topic, exchange type - does a wildcard match between the routing key and the routing pattern specified in the binding(Joh19a).

### Installing RabbitMQ via Docker

* 

* docker run -d  --name rabbitmq -p 5672:5672 -p 15672:15672 --restart=always rabbitmq:3-management
* docker run -d --hostname my-rabbit --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management

### Using RabbitMQ from PERL

* http://search.cpan.org/~markellis/Net-AMQP-RabbitMQ-2.30000/RabbitMQ.pm
* https://github.com/rabbitmq/rabbitmq-tutorials/tree/master/perl
* https://github.com/cooldaemon/AnyEvent-RabbitMQ

#### Semi official perl exampls

* Examples: https://github.com/oylenshpeegul/RabbitMQ-Tutorial-Perl

* get http://search.cpan.org/~mstemle/Net-AMQP-RabbitMQ-0.310000/RabbitMQ.pm
* Install  Math::Int64
  * Fedora: package {'perl-Math-Int64': ensure => present }
  * Ubuntu: package {'libmath-int64-perl': ensure => present }
* perl Makefile.PL
* make
* make test
* sudo make install

### testing AnyEvent-RabbitMQ for perl

1. cd
2. mkdir source
3. cd source
4. git clone [AnyEvent-RabbitMQ](https://github.com/cooldaemon/AnyEvent-RabbitMQ.git)
5. cd AnyEvent-RabbitMQ/
6. perl Makefile.PL
7. make && make test
8. sudo make install

```perl
package {'perl-Module-Build': ensure => present }
package {'perl-Module-Install': ensure => present }
package {'perl-Module-Install-AuthorTests': ensure => present }

# Required by: perl Makefile.PL
package {'perl-Test-Exception': ensure => present }
package {'perl-List-MoreUtils': ensure => present }
package {'perl-namespace-clean': ensure => present }
package {'perl-File-ShareDir': ensure => present }
package {'perl-Readonly': ensure => present }

# Required during install
package {'perl-Class-Accessor': ensure => present }
package {'perl-Class-Data-Inheritable': ensure => present }
```
