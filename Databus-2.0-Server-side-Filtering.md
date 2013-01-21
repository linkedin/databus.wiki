h1. Introduction
This wiki captures the server side filtering design.

h2. Consumer Use Cases
1. For services, that use range based partitioning, the Key space is divided into 'n' chunks partitions. Each consumer is configured with the startId and count they will be interested to listen
1. For services that use mod based partitioning, there will be predefined set of instances (Number of Buckets). Each such instance will have the bucket number that it is interested in. The Key space will be divided into these buckets (by mod operation).

h1. Design Alternatives
Two server side filtering approaches are discussed below:

** Using PartitionId for filtering
In this approach, the Relay Producer will apply the partition function (hash/range based) to calculate the partitionId for each events and store them as part of the DbusEvent header. For Range partitioning, Consumers will request for different chunks of this partitionId space. The filtering will happen in the Relay side on the partitionId field. As partitionId becomes the first-class citizen, a separate column will be added to Bootstrap log and tab tables to allow Bootstrap Server to implement similar partitioning schemes. For Mod-based partitioning, Consumers specify the number of buckets and bucketIds they are interested in. The mod operation is performed on each event's partitionId in the required WindowSCNs and events falling on requested buckets streamed.

*** Pros
1. PartitonId is generated once. Multiple streaming calls from consumers will reuse the computation that was already done by the Producer. In case of String keys, the benefit will be seen to a higher degree.
1. Monitoring fields to track non-consumed partitions can be added easily with this approach.

*** Cons
1. Rigid: There could be multiple services (consumers) listening to the same source but might be employing different partitioning schemes and ranges. For example : If App1 uses Mod-based partitioning while App2 uses Range based partitioning and they both listen to a single table, the PartitionId scheme will not work for this case.
1. Requires over-partition to avoid re-partitioning.

** Filtering Based on Primary Keys
In this approach,
1. For Range Partition, Consumers specify the ranges of primary keys (KeyMin and KeyMax) that they are interested in. Filtering is done directly on the primary Keys on the relay and bootstrap Server.
1. For Mod Based Partition, Consumers specify the number of buckets and bucketIds they are interested in. The mod operation is performed on each event's primary Key in the required WindowSCNs and events falling on requested buckets streamed.

*** Pros
1. Flexible: Different Services will be able to apply their own partitioning scheme/ranges. There is no one global partitioning scheme used per source here.

*** Cons:
1. Partitioning work is repeated for each consumer. Numeric Keys will have lesser overhead when compared to String keys here.
1. Monitoring missed partitions is tricky here as we need to correlate the number of events seen by the relay and that all of consumers and also make sure no two consumers are listening to duplicate ranges/buckets.

* Design

The final design is based on Filtering based on Keys because of its flexibility with minor variations described below:

** Request Parameters specific to Partitioning
The following parameters will be added to consumer requests to Relay and Bootstrap Server:

*** FilterType
* range : Range Based Partitioning
* mod   : Mod Based Parttioning

*** RangeSize
This will be set when Filter type is range

*** PartitionIds
This will be set when Filter type is range. This will be the list of  Partitions that the client requires to be streamed. The format can be of 3 types
1. List : Example : \[1, 5, 10\]. In this case, the client requests non-contiguous partitions 1, 5 and 10 to be streamed.
1. Range : Example : \[1-10\]. In this case, the client requests all the partitions in the range 1-10.
1. Combo : Example \[1, 2, 5-10\]

*** NumBuckets
This parameter is used when filterType = mod. This specifies the total number of buckets for partitioning.

*** BucketIds
This will be set when Filter type is mod. This will be the list of bucketIds that the client requires to be streamed. The format can be of 3 types
1. List : Example : \[1, 5, 10\]. In this case, the client requests non-contiguous bucketIds 1, 5 and 10 to be streamed.
1. Range : Example : \[1-10\]. In this case, the client requests all the bucketIds in the range 1-10.
1. Combo : Example \[1, 2, 5-10\]

Since the partitioning is on the primary key, we can leverage on the partially implemented KeyMin/KeyMax filtering implementation. The reason why it is called partial is because filtering on the Bootstrap Serving Side still needs to be implemented.

** Range Based Partitioning
1. The Consumer specifies the following parameters in its request to relay/BootstrapServer.
1+. FilterType = range
1+. Interval Size = 1 M ( for example
1+. PartitionIds for the ranges it is interested in. For example, if the consumer is interested in ranges \[0-1M\], \[2-3M\] and \[3-4M\], then the consumer will pass the partitionIds (0,2,3) to the relay/BootstrapServer as part of its request.
1. The Stream Handler in Relay will be converting the requested partitions to ranges and filter events to be streamed based on those ranges.

The reason why client is communicating partitionIds instead of ranges to relay is one of optimization (future use) and uniform interface. This design enables us to filter based on primary keys and precomputed partitionIds in the DbusEvent seamlessly. For example, we could precompute partitions for certain sources in the relay and store them in the Databus events. If the partitioning Function (filter type and interval range) of the consumer matches that used by relay, then filtering can be done directly on the partitionId of the DbusEvents. For others, filtering can be done on the primary Key. Allowing consumers to specify partitionIds instead of ranges for filtering makes it easy to use the same interface to do filtering based on the actual partitionId field of DbusEvents (future use case).

** Mod Based Partitioning
1. The Consumer specifies the following parameters in its request to relay/BootstrapServer.
1+. FilterType = mod
1+. Number of buckets and
1+. BucketIds
** The Stream Handler in Relay and Bootstrap Server will be applying the mod operations on the primary Key and streaming the events falling in requested buckets.

* Configuration Parameters

There will be per source configurations for Server Side Filtering. The following are the parameters:

| Property name | Type | Description | Validation | Default value | Example |
| serversidefilter.filter(source).type | String (RANGE, MOD, NONE) | The filter type for this source | Must be one of the enum values mentioned \\ | NONE | RANGE |
| serversidefilter.filter(source).range.size | Long | The Size of each range. Applicable only for Range Partitioning | Must be positive \\ | 0 | 5000000 |
| serversidefilter.filter(source).range.partitions | String | The list of partitionIds to filte.Applicable only for Range Partitioning | Within a range "a-b" , a must be less than or equal to 0. Also, Both a and b must not be negative The ranges used here follow the pattern \[a-b) \\ | NONE | \[1,3-6\] (With the size set to 5M, the ranges 5M to(10M - 1) and 15M to (30M - 1) will be filtered) |
| serversidefilter.filter(source).mod.numBuckets | Long | The number of buckets. Applicable only for MOD partitioning | Must be positive | NONE | 2 |
| serversidefilter.filter(source).mod.buckets | String | The list of bucketIds to filter. Applicable only for MOD partitioning | For bucket range "a-b", both a and b must be less than numBuckets, "a" must be less than or equal to "b". Also, Both a and b must not be negative.The ranges used here follow the pattern \[a-b) | NONE | \[0\] (With numBuckets set to 2, all the even number keys will be filtered) |