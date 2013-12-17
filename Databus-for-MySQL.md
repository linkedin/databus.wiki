## Introduction
 A frequently question asked on the databus open source mailing list is about the possibility of running databus for MySQL. Such a feature is useful for audience who want to use MySQL for Desktop development, but use Oracle for production or use MySQL as a primary database and use databus as an asynchronous change-capture mechanism.

 In what follows, we describe the details of building such a MySQL adapter for Databus. It uses an open-source library called "OpenReplicator" which provides the ability to parse, filter and broadcast binlog events in a real time manner. The library, written in Java, is available [here](https://code.google.com/p/open-replicator/). 

## How to build?
The code will shortly be available on github. It may be built with the following commands
* gradle -Dopen_source=true assemble
* cd build/databus2-relay-example-pkg/distributions
* tar -zxvf databus2-example-relay-pkg.tar.gz
* ./bin/create_person.sh. The script assumes that MySQL is started on port 33066. Please change it appropriately for your setup. It creates a database called 'or_test', a table called 'person' within it and inserts 9 sample rows in that table.
* ./bin/start-example-relay.sh or_person -Y ./conf/sources-or-person.json. This script starts a Databus relay and subscribes for change-capture for table 'or_test.person'
* Test if the relay has successfully been started. A quick way is to issue a curl command to the relay's http port as specified in conf/relay_or_person.properties(11115). The logical source id specified for the table 'Person' in conf/sources-or-person.json is 40.
`curl -s http://localhost:11115/sources
[{"name":"com.linkedin.events.example.or_test.Person","id":40}]
`
* Insert an event into the table with a command like "update person set first_name='Balaji' where id=1;"
* Check if the relay has received the event from the database with the following command. 
`curl -s http://localhost:11115/containerStats/inbound/events/total?pretty | grep -m1 numDataEvents
  "numDataEvents" : 1,
`.

## Logical Timeline
 The current version is a prototype implementation of a MySQL adapter for Databus. It has been designed for a single-node MySQL setup, and has been tested in single database ( with multiple tables ) scenario. It has not been deployed in our production clusters yet. Further, we describe the limitations in the current design and would like to note that the design/implementation may change significantly going forward. Hence, subsequent versions may not be backward-compatible.

  SCN (System Change Number) is used as a timeline for ordering events from various transactions occuring at the database. Please refer to Section 3.2 in our paper titled "All Aboard the Databus" available [here](http://www.socc2012.org/s18-das.pdf?attredirects=0). In the current implementation, SCN is represented as a long (64 bits). Of the 64 bits, the higher order 32 bits are used to represent the binlog file number and the remaining lower order 32 bits are used to represent the binlogoffset. Therefore, an event starting in binary log file mysql-bin.000001 at binlogoffset 4, is represented as (1 << 32) | 4 = 4294967300

### Advantages of this approach:
* Simple to understand and easy to implement
* Works with Vanilla MySQL-5.5.8
* Works well for non-clustered environments

### Drawbacks of this approach:
* Not resilient to DBA commands like 'reset master'.
  Why? The command 'reset master' resets the binlog file/sequence number generation to initial values of mysql-bin.000001 and binlogoffset=4. This puts the databus services in an inconsistent state where they are unable to differentiate the new incoming events from events they have seen in the past. A simple workaround is to just use 'purge logs'

* Does not work in clustered-setups with databus replication enabled on SLAVES
  Why? MySql replication does not guarantee that binlog file numbers and sequences match on the slave nodes with corresponding masters in the cluster. In such a case, if Databus is connected to a slave storage node, the binlog co-ordinates of a transaction may be different than that on the master. A databus client switching from a databus relay connected to such a master node to a slave relay that is connected to the corresponding slave node will get no/inconsistent data.

* Does not work in clustered-setups with mastership transfers
  Why? A mastership transfer for a database from node n1 to node n2, breaks consistency on the databus client side. This is because, the client may have consumed from node n1 till scn1. It would look for transactions greater than scn1 on the new node n2. Due to the nature of mysql replication, the newly committed transaction for the database can actually be smaller numerically than scn1. This will cause the new transaction to be missed thereby affecting consistency.
 
## Features
* Real-time change-capture from MySQL
* Binlog file rotation on MySQL
* Tested for single / multiple tables
* Tested for MySQL-5.5.8

## Future Work
* Automatic AVRO schema file generation for a given MySQL table
* Support for consistent change-capture in a clustered MySQL environment with mastership transfers
* Support for global TXID in MySQL-5.6
* Multi-tenancy optimizations (w.r.t number of fetches of binlog files from master and server-side filtering)
* Composite keys