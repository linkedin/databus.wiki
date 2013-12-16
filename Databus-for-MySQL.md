## Introduction
 A frequently question asked on the databus open source mailing list is about the possibility of running databus for MySQL. Such a feature is useful for audience who want to 
* Use MySQL for Desktop development, but use Oracle for production
* Use MySQL as a primary database

 In what follows, we describe the details of building a MySQL adapter for Databus. It uses an open-source library called "OpenReplicator" which is available [here](https://code.google.com/p/open-replicator/). It provides a high performance MySQL binlog replicator API and parser written in Java which provides the ability to parse, filter and broadcast the binlog events in a real time manner.

## How to build?

The code will shortly be available on github. It may be built with the following commands
* gradle -Dopen_source=true assemble
* cd build/databus2-relay-example-pkg/distributions
* tar -zxvf databus2-example-relay-pkg.tar.gz
* ./bin/create_person.sh. The script assumes that MySQL is started on port 33066. Please change it appropriately for your setup. It creates a database called 'or_test', a table called 'person' within it and inserts 9 sample rows in that table.
* ./bin/start-example-relay.sh or_person -Y ./conf/sources-or-person.json. This script starts a Databus relay and susbscribes for change-capture for table 'or_test.person'
* Test if the relay has successfully been started. A quick way is to issue a curl command to the relay's http port as specified in conf/relay_or_person.properties.
`curl -s http://localhost:11115/sources
[{"name":"com.linkedin.events.example.or_test.Person","id":40}]
`
* Insert an event into the table with a command like "update person set first_name='Balaji' where id=1;"
* Check if the relay has received the event from the database with the following command. 
`curl -s http://localhost:11115/containerStats/inbound/events/total?pretty | grep -m1 numDataEvents
  "numDataEvents" : 1,
`.

## Architecture



## Features
* Real-time change-capture from MySQL
* Binlog file rotation on MySQL
* Tested for single / multiple tables
* Tested for MySQL-5.5.8

## Future Work
* Automatic AVRO schema file generation for a given MySQL table
* Support for replication in a clustered MySQL environment with mastership transfers
* Support for global TXID in MySQL-5.6
* Composite keys
