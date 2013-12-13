# Introduction
OpenReplicator is an open-source library from google that provides a high performance MySQL binlog replicator API and parser written in Java. It unfolds the possibilities that you can parse, filter and broadcast the binlog events in a real time manner from databases like MySQL. A frequently question asked on the databus open source mailing list is about the possibility of running databus for MySQL. Such a feature is useful for audience who want to 

* Use MySQL for Desktop development
* Use MySQL as a primary database, but want change capture via Databus.

# How to build ?
The code will shortly be available on github. It may be built with the following commands
gradle -Dopen_source=true assemble

# How to run the example for starting Databus for MySQL ?
cd integration-test/testcases/open_replicator/script
./setup_mysql.sh
./create_person.sh
mysql --protocol=tcp --port=33066 -uor_test -por_test 
grant all on *.* to 'or_test'@'127.0.0.1' identified by 'or_test';
grant all on *.* to 'or_test'@'localhost' identified by 'or_test';

From Eclipse, invoke main() on PersonRelayServer.java with the following options : -Y ../../databus2-example/databus2-example-relay-pkg/conf/sources-or-person.json -p ../../databus2-example/databus2-example-relay-pkg/conf/or_relay_person.properties
From command-line package: ./bin/start-example-relay.sh or-person -Y ./conf/sources-or-person.json

# Features 
Real-time change-capture from MySQL
Binlog file rotation on MySQL
Tested for single source (table), but code-complete for multiple sources (but not tested)
Events available via Databus dTail command-line client
Monitoring

#Future Work
Test Composite keys
MySQL Schema Gen Completion
Support for global TXID
Support for MySQL 5.6