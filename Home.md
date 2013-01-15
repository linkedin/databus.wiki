# Overview
Databus is a low latency change capture system which has become an integral part of LinkedIn's data processing pipeline. Databus addresses a fundamental requirement to reliably capture, flow and processes primary data changes.  Databus provides the following features :
1. Isolation between sources and consumers
1. Guaranteed in order and at least once delivery with high availability
1. Consumption from an arbitrary time point in the change stream including full bootstrap capability of the entire data.
1. Partitioned consumption 
1. Source consistency preservation

# Architecture 
The main components in the above architecture are as follows:

## Databus Relays
1. Read changed rows from the Databus sources in the source database and serialize them as Databus data change events in an in-memory buffer
1. Listen for requests from Databus Clients (including Bootstrap Producers) and transport new Databus data change events

## Databus Clients
1. Check for new data change events on relays and execute business-logic specific callbacks
1. If they fall too far behind from the relays, run a catchup query to a bootstrap server
1. New Databus Clients run a bootstrap query to a bootstrap server and then switch to a relay for recent data change events
1. Single clients can process an entire Databus stream or they be part of a cluster where each consumer processes only a portion of the stream

## Databus Bootstrap Producers
1. A special kind of Databus Clients
1. Check for new data change events on relays
1. Store those events in an MySQL database for client bootstrapping and catchup

### Databus Bootstrap Servers
1. Listen for requests from Databus Clients and returns long look-back data change events for bootstrapping and catchup

A more detailed documentation with architecture diagram and description is available [here](https://iwww.corp.linkedin.com/wiki/cf/display/ENGS/Databus+2.0+Architecture)