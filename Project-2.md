*This assignment description is incomplete. Changes will be made, so proceed with caution!*

Due - Monday, April 17 - 5:00pm

The goal of this project is to implement a replicated, fault tolerant data storage system for your messaging application.  There are two main requirements of your implementation:

1. **Fault Tolerance** - In a system with N data storage servers, you will tolerate the failure of up to N-1 nodes.  As long as one data storage server is available, a client request will succeed.
2. **Read-My-Writes Consistency** - A front end will not receive data older than it has seen before if fresher data is available.  If, for example, a client posts a message and then performs a read, the response the client receives must include the most recent messages unless all data storage servers storing the newest data have failed.

You have three design/implementation options:

## Strong Consistency

You may implement strong consistency using a passive replication scheme. Your data store will be replaced by a primary server that receives all requests and synchronously replicates data to one or more secondary servers. Only after all secondaries have received the update will the primary reply to the front end, at which point the front end may reply to the client.

You will implement a mechanism for determining whether/when the primary replica has failed.  Sending heartbeat messages among the replicas at a regular interval is the recommended approach.  If the primary replica fails, you must do all of the following:

1. Elect a new primary from the remaining secondary replicas.  For full credit, you must implement a distributed election algorithm such as the bully algorithm.
2. Resolve any inconsistencies.  If the primary was in the process of a write operation when it failed, you must either ensure that the new data is replicated on all secondaries or remove the update from the secondaries that had received it.
3. Inform the front ends of the IP address of the new replica.  

### Other Details

Your implementation must allow new front ends and data storage servers to be added at any time.  New front end and back end servers will be configured with the IP address of the current primary, but this is the only pre-configured information you may assume.  You must implement a procedure for both front ends and back ends to contact the primary so that the primary may replicate this membership information to the secondaries.  You may assume that the primary will not fail during this start-up procedure (or, if it does, an administrator will restart the process on the new node).

## Eventual Consistency

You may implement eventual consistency using a lazy replication scheme.  In the lazy replication scheme, front ends may contact any back end data server, at any time, for any type of request.  For a write, a back end may respond to the front end before the data has been replicated at all other back ends.  Along with the response, the back end will provide its most recent vector timestamp.  The front end will use this to ensure that it receives the freshest data possible when performing a read. 

In the background, data servers will propagate updates to all other data servers.  When a front end sends a read request to a back-end, it will provide the most recent timestamp it has seen.  A back end will not respond until its timestamp is equal to or greater than the timestamp provided, unless the only back end server containing the data with such a timestamp has failed.

Timestamps will also be used by the back ends to provide partial ordering of the data.  Data returned by the back end will be ordered by vector timestamp, which means that writes that were initially handled by the same back end will be in chronological order.

Your implementation must allow new front ends and data storage servers to be added at any time.  A new node will be configured with the IP address of one of the back-end data servers.  You will implement a procedure for propagating information about new nodes to all other nodes in the system.

You may implement your own procedure for determining which back end is contacted by a given front end for a given request, but your approach must meet two requirements: (1) as long as one back end is available any front-end should be able to successfully complete a request and (2) load must be balanced among the back ends.

## Design Your Own

You may design your own approach provided you meet the following requirements:

1. You schedule an in-person meeting to discuss your design with the professor.  During this meeting, you will be informed of maximum possible grade you may receive given the level of difficulty of your approach.
2. You provide a (short) written description of your approach.
3. Your approach incorporates one or more of the algorithms discussed in class (e.g., paxos, causal ordering using vector clocks, mutual exclusion, or election).

### Submission Instructions
1. All code and instructions for running must be submitted to your github project2 repository.
2. All students must sign up for a demonstration.  A sign-up sheet will be made available closer to the deadline.  During your demonstration, you will be asked to do the following:
  - Run at least two instances of your web server on two different machines.
  - Run at least two instances of your data server on two different machines.
  - Provide an overview of your code design.
  - Show specific elements of your code and be prepared to answer questions about any portion of your code.
  - Demonstrate test cases that show your code works correctly. 
    * Replication happens correctly and strong or eventual consistency is provided.
    * Your system recovers when any component fails.
    * New components (front ends or back ends) can be added dynamically.
