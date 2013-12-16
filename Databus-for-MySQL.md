1. Introduction
 A frequently question asked on the databus open source mailing list is about the possibility of running databus for MySQL. Such a feature is useful for audience who want to 
* Use MySQL for Desktop development, but use Oracle for production
* Use MySQL as a primary database

 In what follows, we describe the details of building a MySQL adapter for Databus. It uses an open-source library called "OpenReplicator" which is available [here](https://code.google.com/p/open-replicator/). It provides a high performance MySQL binlog replicator API and parser written in Java which provides the ability to parse, filter and broadcast the binlog events in a real time manner.

2. How to build and run the example for starting Databus for MySQL ?

The code will shortly be available on github. It may be built with the following commands
* gradle -Dopen_source=true assemble
* cd build/databus2-relay-example-pkg/distributions
* tar -zxvf databus2-example-relay-pkg.tar.gz
* ./bin/create_person.sh. The script assumes that MySQL is started on port 33066. Please change it appropriately for your setup. It creates a database called 'or_test', a table called 'person' within it and inserts 9 sample rows in that table.
* ./bin/start-example-relay.sh or_person -Y ./conf/sources-or-person.json. This script starts a Databus relay and susbscribes for change-capture for table 'or_test.person'
* Test if the relay has successfully been started. A quick way is to issue a curl command to the relay's http port. i.e., with a command like curl http://localhost:11115/sources ( 11115 is the configured http port for the relay as specified in conf/relay_or_person.properties )
* Check if the relay has received events from the database with the following command. curl http://localhost:11115/containerStats/inbound/events/total?pretty | grep numDataEvents. This should be equal to 9.

### Architecture

### Features 
1. Real-time change-capture from MySQL
2. Binlog file rotation on MySQL
3. Tested for single / multiple tables (also referred to as sources)

### Future Work
Test Composite keys
MySQL Schema Generation automation Completion
Support for global TXID
Support for MySQL 5.6