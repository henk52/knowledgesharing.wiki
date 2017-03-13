# Cloud Services

## Introduction

## References

* https://www.youtube.com/watch?v=2yko4TbC8cI
* ZeroTOProTraining.com - Hasan Mir. What is NoSQL database? Youtube; HandsonERP.
* Fow12: GOTO 2012 - Introduction to NoSQL - Martin Fowler. https://www.youtube.com/watch?v=qI_g07C_Q5I
* _NoSQL Distilled_ A brief guide to the emerging world of polyglot persistence. Martin Fowler, ThoughtWorks.

## Definitions
* ACID: Atomic, Consistent, Isolated, Durable (RDBMS)
* ADC: Application Delivery Controller. https://www.oreilly.com/learning/developer-defined-application-delivery?imm_mid=0ee8c5&cmp=em-webops-na-na-newsltr_20170310
* BASE: (Contrived acronym(Fow))
* CAP Theorem: Consistency, Availability, PartitionTolerance - Pick any 2(Fow)
  * Partition; Do you want consistency or availability?(it can be a spectrum/sliding choice).
  * It is actually more a Consistency vs Response time.
* SOA: Service Oriented Architecture
* Microservice: 
* RDBMS: Tables
* OLAP: Cubes
* NoSQL: Collections (Originally a hashtag for a single meeting).
* Impedance Mismatch problem: Cohesive data(on screen) splattered accross multiple tables.


### Tools
* Kubernetes 
* NGINX
## View list
Micro services
* https://www.youtube.com/watch?v=gEeHZwjwehs from Monolith to mServ
* https://www.youtube.com/watch?v=kb-m2fasdDY Saling uber
* https://www.youtube.com/watch?v=pTf5mqOrwvY bld high perf team
* Real World Microservices https://www.youtube.com/watch?v=1aaw7iYS_VM&t=301s
* A Microservices Reference Architecture - https://www.youtube.com/watch?v=KHqMPRA6jVI
* The State of the Art in Microservices by Adrian Cockcroft - https://www.youtube.com/watch?v=pwpxq9-uw_0

Docker
* Faster, Cheaper and Safer: Secure Microservice Architectures using Docker - https://www.youtube.com/watch?v=zDuTIZBh5_Q
* 

Kafka
* kafka event bus
* Waht is Apachae Kafka - https://www.youtube.com/watch?v=mAgmwHHR6xY
* Developing Real-Time Data Pipelines with Apache Kafka - https://www.youtube.com/watch?v=GRPLRONVDWY

# Data Storage
### NoSQL

* Scalability
* Performance
* High availability
* Less functionality than RDBMS, More performance.


* Encapsulate the DB


Characteristics(Fow)
* non-relational
* open-source
* cluster-friendly: able to run on big clusters.
* 21st Century Web
* Schema-less

Data model/Type of NoSQL storage
* Key Values Store.
  * Memcached
  * Coherence
  * Redis
  * Project Voldemort
  * riak
* Tabular:
  * BigTable
  * Hbase
  * Accumulo
  * Dynamo?
* Document Oriented(complex data) - usually done in json, but could be done in XML.
  * MongoDB
  * Couch DB
  * Cloudant
  * RAVEN DB
* Column.family
  * Cassandra
  * Apache HBASE
* Graph (Tend to be ACID)
  * Neo4J

What is Missing:
* No 'Joins' support
* No cpmplex transactions support
* No constraints support

What is available:
* Query Language(Other than SQL)
* Fast performance
* Horizontal Scalability

When to use:
* The ability to store and retrieve great quantities of data is important.
* Storing relationships between the elements is not important
* Dealing with growing lists of elements: twitter posts, internet server logs, blogs
* The data is not structured or the structure is changing with time.
* Prototypes or fast applications need to be developed.
* Constraints and validations logic is not required to be implemented in database.


When not to use:
* Complex transactions need to be handled
* Joins must be handled by databases.
Validations must be handled by databases.

Fowlers quick select:
* User sessions: Redis
* Financial data: RDBMS
* Shopping cart: Riak
* Recomendations: Neo4J
* Product catalog: MongoDB
* Reporting: RDBMS
* Analytics: Cassandra
* User activity logs: Cassandra

### Design concepts
Keep your transactions within a single agragate(Fow).



# message bus

* Kafka
  * https://www.youtube.com/watch?v=b8Cj5-LieH0
  * https://www.youtube.com/watch?v=Q5wOegcVa8E
  * https://kafka.apache.org/
  * https://www.youtube.com/watch?v=1Og9n9FJteM sample prg

# cynefin model

To watch
* https://www.youtube.com/watch?v=1aaw7iYS_VM&t=301s
* https://www.youtube.com/watch?v=yPvef9R3k-M
* https://www.youtube.com/watch?v=57UK46qfBLY
* https://www.youtube.com/watch?v=pwpxq9-uw_0


* From: https://www.youtube.com/watch?v=yPf5MfOZPY0
Microservices:
* Very,very small
* Team size of one to develop/maintain
* Loosely coupled (including flow)
* Multiple versions acceptable(encouraged?)
* self-monitoring of each service
* Publish interesing "stuff" (w/o explicit requirements)
* "application" seems to be a poor conceptualization.

## Challenges:
### Inexperience

### Challenge 1: Deconstructing databases.
* Microserices view:
  * event bus replaces operational database.
  * DB per MicroService (if persistence needed)
  * Poly-glot (various NoSQL, SQL)
  * Few(10%) writable; even fewer transactional.

* Rapids: every event
* Rivers: Themed events
* Ponds: State/History

Need High-Performance event bus (like kafka)
250k msgs/sec (Both reads and writes counts as a msg)
OMQ

* Always publish to the river
* Always listen to the river.

* Event publishing
* Solution collecting
Redis

### Challenge 2: Synchronous or Asynchronous

Chad Fowler vs. Fred George
* Chad: Use Synchronous as default
  * Alorith typically described serially
  * programmer understanding -> productivity
* Fred: Use Asynchronous as default
  * Robustness should be primary goal
  * Supports bette de-coupling (which gives easier testing)
  * Teach the programmers!

30:37
Post need, select Solution.

34:58 - Service Taxonomy

### Challenge 3: MicroServices or Clojure
Microservices like OO
* Conceptualization(job)
  * Every service has one job
  * If two jobs, make two services
* Communication
  * Minimize messages (whether RESTful or Events)
* Encapsulate
  * Service has its own persistence
  * If sharing persistence, just one logical service

Clojure Loves Shared data

### Challenge 4: Choosing architectures and frameworks (we candidates, no established ones)

PIGATO - an high-perforamce microservices framework based on RabbitMQ

### Challenge 5: No Design patterns book yet.

### Challenge 6: Corequisite technology, processes, and organization

### Challenge 7: What is a microservice

Taxonomy may be useful(before it's to late)
* Synchroniciti degree
  * primary API access to services
* Ratio of number of services and average size
  * Zones for clarity
* DB / service ratio
  * Expose potential DB hindrances to rapid deployment



# Real World Microservices #
* https://www.youtube.com/watch?v=1aaw7iYS_VM&t=303s

* Values and pricipals / complexities
* Autonomy / Communication
  * The people responisble for the external interfaces needs to be very good at communication.
* Speed of change / Execution
  * You need to pay for automation of testing and deployment to keep up with the flux of releases.
* scale / Ressilience
  * Providing consistencies.
* Composabilities / Maintenance
* Tech diversity / Operational overhead

## Spliting from monolith ##

### Brown field ###
15min
Possibly boundary indicators:
* Domain bounded context(e.g. language change)
* Rate of change
* Team structure (Conways law)
* What hurts most
  * E.g. put service in from of pain point legacy services.

### Green field ####
20min
(neo4j)

* Evolutionary
  * One service at a time(not 20 in a bang).
* Back to basic principle
  * Single responsibility
  * Loose coupling
  * High cohesion
  * SOLID principles

# Architecture

* http://microservices.io/patterns/microservices.html

# In practice

### Microservices at Netflix Scale
* https://www.youtube.com/watch?v=57UK46qfBLY - GOTO 2016 • Microservices at Netflix Scale: Principles, Tradeoffs & Lessons Learned • R. Meshenberg

* It took 7 years to go completely into the Cloud.
#### First principles
* Buy vs build
  * Use or contribute to OSS technologies first.
  * Only build what you have to.
* Services should be stateless*
  * Must not rely on sticky sessions
  * Prove by Chaos testing
  * (*Except the persistence/Caching layers)
* Scale out vs. scale up
  * if you keep scaling up, you'll hit a limit.
  * Horizontal scaling gives you a longer runway.
* Redundancy and isolation for resiliency
  * Make more than one of anything
  * Isolate the blast radius for any given failure.
* Automate destructive testing
  * Simian Army
  * Started with Chaos Monkey


#### Stateless services
Time: 11:00
* Register into service discovery
* Implement externally callable host check
  * Be able to verify it is operational.
* Be able to get information on how to connect to other services.
* Verify stateless: Caos monkey
  * Randomly kill services

Time: 13:34 Data
* Data - from RDBMS to Cassandra
  * Multi-regional replication
* Billing - 15:40

#### Benefit from microservices
16:35

* Our priorities
  * 1. Innovation
    * Tight coupling doesn't work
    * Loose coupling: Each team work independently. End to end ownership
      * Develop, test, Deploy, Support
      * Architect -> Design -> Develop -> Review -> Test -> Deploy -> Run -> Support -> Architect...
    * Separation of concerns: 19:23
      * UI: Feature A > Feature B > Feature C
      * Personalization: Feature D > A/B test E
      * Mid-tier: A/B Test F > Feature H
      * Infrastructure: Availabililty > Scalability > Security
  * 2. Reliability
  * 3. Efficiency

#### Cost of microservices
20:00

* Microserives is an Org change
* Evolving the organization
* Central infrastructure investment
* Migration doesn't happen overnight(Roman horse riding(two horses, one rider))
  * Living in the hybrid world
  * Supporting 2 tech stacks
  * Double the maintenane
  * Multi-master data replication

#### Microservice lessons learned
23:16
* IPC is crucial for loose coupling
  * Common language between the services
  * Establishes the contract of interaction
* Caching to protect DBs: 24:56 (Most heavily hit DBs)
  1 Read from cache
  2 on cache miss call service
  3 service calls DB and responds
  4 service updates the cache
#### Operational visibility matters (Telemetry) - 26:21
* Of you can't see it, you can't improve it.
* Will your telemetry scale
  * Observe -> orient -> Decide -> Act -> Observe...
  * 20 mil metrics per sec at netflix
    * Some of this data will be fed into automated error correction tools

* You don't have the luxury of an arcitectural diagrams because things change all the time, you must have run-time dicern:
  * who calls who
  * how
  * where are the errors
  * where is traffic flowing
  * is there  congestion into the system

#### Reliability matters
* Cascading failures affect the whole uptime
* Curcuite breaker
  * Detect the problem
  * Is it 
    * If not fatal, go to fall backs: 
      * Hystrix
      * FIT: Failure Injection Test framework
        * latency
        * others
  * Mothly randomly select on region, and fail it. As a user, you will not see a thing (Chaos Kong)

#### A word on containers
* Containers change the level of encapsulation from VM to process
* Containers can help deliver great developer experience
* To run containers in production at scale... 37:35
  * Titus UI/API
  * Fenzo
  * Cassandra
  * Zookeeper
  * Docker
  * mesos

#### Microservices resources
* netflix.github.com

#### Summary
* Microservices at scale require organizational change and centralized infrastructure investment.
* Be aware of your situation and what works for you. 41:33

* Zuul: Front end proxy
* Deployment: Asgaard, spinaker
* Visual : Flux and Flow


# Cloud service components

## Application Delivery Controllers (ADC)
* https://www.oreilly.com/learning/developer-defined-application-delivery?imm_mid=0ee8c5&cmp=em-webops-na-na-newsltr_20170310

## Monitoring
Probably ties into ADC.

failures and errors will be detected, mitigated, and resolved before they bring down any part of the microservice ecosystem.

Monitoring a production-ready microservice has four components (https://www.oreilly.com/learning/monitoring-a-production-ready-microservice?imm_mid=0ee8c5&cmp=em-webops-na-na-newsltr_20170310)
# The first is proper logging of all relevant and important information,
#* which allows developers to understand the state of the microservice at any time in the present or in the past.
# The second is the use of well-designed dashboards that accurately reflect the health of the microservice,
#* and are organized in such a way that anyone at the company could view the dashboard and understand the health and status of the microservice without difficulty. 
# The third component is actionable and effective alerting on all key metrics,
#* a practice that makes it easy for developers to mitigate and resolve problems with the microservice before they cause outages.
# The final component is the implementation and practice of running a sustainable on-call rotation responsible for the monitoring of the microservice.

* the behavior of a microservice is the sum of its behavior across all of its instantiations
* identifying which properties of a microservice are necessary and sufficient for describing its behavior, and then determining what changes in those properties tell us about the overall status and health of the microservice. 

* Host and infrastructure metrics are those that pertain to the status of the infrastructure and the servers on which the microservice is running,
* while microservice metrics are metrics that are unique to the individual microservice.

* the CPU utilized by the microservice on each host,
* the RAM utilized by the microservice on each host, 
* the available threads, 
* the microservice’s open file descriptors (FD),
* and the number of database connections that the microservice has to any databases it uses.

developers should be able to know how much CPU their microservice is using on one particular host and how much CPU their microservice is using across all hosts it runs on.

Microservice key metrics:

* Language-specific metrics
* Availability
* SLA
* Latency
* Endpoint success
* Endpoint responses
* Endpoint response times
* Clients
* Errors and exceptions
* Dependencies

 we also must monitor the availability of the service, the service-level agreement (SLA) of the service, latency (of both the service as a whole and its API endpoints), success of API endpoints, responses and average response times of API endpoints, the services (clients) from which API requests originate (along with which endpoints they send requests to), errors and exceptions (both handled and unhandled), and the health and status of dependencies.

Importantly, all key metrics should be monitored everywhere that the application is deployed. This means that every stage of the deployment pipeline should be monitored. Staging must be closely monitored in order to catch any problems before a new candidate for production (a new build) is deployed to servers running production traffic. 

* Logging needs to be such that developers can determine from the logs exactly what went wrong and where things fell apart.
