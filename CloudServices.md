# Cloud Services

## Introduction

## References

* https://www.youtube.com/watch?v=2yko4TbC8cI
* ZeroTOProTraining.com - Hasan Mir. What is NoSQL database? Youtube; HandsonERP.

## Definitions
* SOA: Service Oriented Architecture
* Microservice: 
* RDBMS: Tables
* OLAP: Cubes
* NoSQL: Collections


### NoSQL

* Scalability
* Performance
* High availability
* Less functionality than RDBMS, More performance.

Type of NoSQL storage
* Key Values Store.
** Examples:
*** Memcahced
*** Coherence
*** Redis
* Tabular.
** Examples:
*** BitTable
*** Hbase
*** Accumulo
* Document Oriented.
** Examples of implementation
*** MongoDB
*** Couch DB
*** Cloudant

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