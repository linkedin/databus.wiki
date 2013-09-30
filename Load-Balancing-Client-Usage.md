# Databus Load Balancing Client: Motivation

It emerged that Databus client application instances desired to partition the Databus change stream for parallel processing and fault tolerance. A feature was added to the client library that allowed client instances to group themselves into a cluster and dynamically assign themselves partitions. Partition reassignment when instances joined /left the cluster was automatic and the load (number of partitions assigned) was uniform across instances. The partitions i were numbers 0..N-1 and the databus client library used them to instantiate connections to the databus stream to consume events whose primary key belonged to partition i.  The partition function used to filter the events was MOD. The filtering  itself was performed at the change stream (Databus relays and bootstrap) that resulted in better network bandwidth utilization.

# Databus Load Balancing Client: Patterns

## Static Client Load Balancing

* Client applications consume partitions of databus stream numbered 0,..N-1 . 
* Filtering at server-side using mod function on primary key (specified in Event Schema) . N is specified by client application.
* The partitions 0 to N-1 are specified statically in configuration - not ideal for environments where client app instances are partition agnostic (no partition specific local state) during processing and app instances are added/removed often.

##  Dynamic Client Load Balancing

* Client application instances join a cluster 
* Partitions dynamically assigned and redistributed uniformly to instances within a cluster 
N  and clusterName specified by client applications .
* Checkpoints written centrally (to zookeeper via Helix) to enable partitions to move across instances seamlessly.

# Databus Load Balancing Client: Explanation

## Implementing a load balanced client

### Step 1: Implement Consumer Callback

`public class MyConsumer extends AbstractDatabusCombinedConsumer
{
 
   ...........
   ...........
}`
