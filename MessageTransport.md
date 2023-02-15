# Message transport

## Introduction

### Purpose


### References

* [RabbitMQ](https://www.rabbitmq.com/)
* [Official RabbitMQ docker images](https://hub.docker.com/_/rabbitmq/)

### Overview

## RabbitMQ

* https://www.rabbitmq.com/devtools.html

### Installing RabbitMQ via Docker

* 

* sudo docker run -d  --name rabbitmq -p 5672:5672 -p 15672:15672 --restart=always rabbitmq:3-management
  * docker run -d --hostname my-rabbit --name some-rabbit -p 8080:15672 rabbitmq:3-management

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
