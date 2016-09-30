# Cloud Services

## Introduction

## References

* https://www.youtube.com/watch?v=2yko4TbC8cI
* ZeroTOProTraining.com - Hasan Mir. What is NoSQL database? Youtube; HandsonERP.

## Definitions
* ACID: Atomic, Consistent, Isolated, Durable (RDBMS)
* BASE: (Contrived acronym(Fow))
* SOA: Service Oriented Architecture
* Microservice: 
* RDBMS: Tables
* OLAP: Cubes
* NoSQL: Collections (Originally a hashtag for a single meeting).
* Impedance Mismatch problem: Cohesive data(on screen) splattered accross multiple tables.


### NoSQL

* Scalability
* Performance
* High availability
* Less functionality than RDBMS, More performance.

Characteristics(Fow)
* non-relational
* open-source
* cluster-friendly: able to run on big clusters.
* 21st Century Web
* Schema-less

Data model/Type of NoSQL storage
* Key Values Store.
** Memcached
** Coherence
** Redis
** Project Voldemort
** riak
* Tabular:
*** BigTable
*** Hbase
*** Accumulo
*** Dynamo?
* Document Oriented(complex data) - usually done in json, but could be done in XML.
*** MongoDB
*** Couch DB
*** Cloudant
*** RAVEN DB
* Column.family
** Cassandra
** Apache HBASE
* Graph (Tend to be ACID)
** Neo4J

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

### Design concepts
Keep your transactions within a single agragate(Fow).