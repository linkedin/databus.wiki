## Introduction
OpenReplicator is an open-source library from google that provides a high performance MySQL binlog replicator API and parser written in Java. It provides the ability to parse, filter and broadcast the binlog events in a real time manner from databases like MySQL. A frequently question asked on the databus open source mailing list is about the possibility of running databus for MySQL. Such a feature is useful for audience who want to 

* Use MySQL for Desktop development
* Use MySQL as a primary database, but want change capture via Databus.

## How to build ?
The code will shortly be available on github. It may be built with the following commands
gradle -Dopen_source=true assemble

## How to run the example for starting Databus for MySQL ?

* Database Setup
1. Set up mysql running on port 33066 with user or_test and password or_test
2. mysql -uroot -e "CREATE DATABASE IF NOT EXISTS or_test"
3. mysql -uroot -e "CREATE USER 'or_test'@'localhost' IDENTIFIED BY 'or_test';"
4. mysql -uroot -e "GRANT ALL ON or_test.* TO 'or_test'@'localhost';"
5. mysql -uroot -e "GRANT ALL ON *.* TO 'or_test'@'localhost';"
6. mysql -uroot -e "GRANT ALL ON *.* TO 'or_test'@'127.0.0.1';"
7. mysql -uor_test -por_test -Dor_test < create_person.sql
8. mysql -uor_test -por_test -Dor_test < insert_person_test_data_1.sql

The sample schema for person table looks like this :
CREATE TABLE IF NOT EXISTS person
(
  id bigint primary key PRIMARY KEY AUTO_INCREMENT,
  first_name varchar(120) not null,
  last_name varchar(120) not null,
  birth_date date,
  deleted varchar(5) default 'false' not null
)

Contents of insert_person_test_data_1.sql:
INSERT INTO person(first_name, last_name, birth_date)
       VALUES('john', 'doe', '1980-01-01');

* Build the example package using the commands
1. gradle -Dopen_source=true assemble
2. cd build/databus2-example-relay-pkg/distributions
3. tar -zxvf databus2-example-relay-pkg.tar.gz
4. ./bin/start-example-relay.sh or_person -Y ./conf/sources-or-person.json

* Test if the relay has successfully been started. A quick way is to issue a curl command to the relay's http port
curl http://localhost:11115/sources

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