# Akka Cluster

- Akka Cluster provides a way to distribute Akka Actors across a cluster of nodes.
- This distribution allows us to overcome many limitations of traditional systems.
- With an Akka Cluster we can:
    - Distribute large tasks across a cluster of machines.
    - Reduce the traffic to an overloaded database
    - Share critical data across nodes without additional infrastructure.
    - And more!
    
## Problem: Dealing with Large Workloads.
![Workload](images/workload.png)
- Some requests are naturally larger or more complicated than others.
- The performance of large tasks is limited by available hardware.
- If we want to improve the performance we need to more CPUs, more memory etc. (Vertical scaling)
- However, physical machines have limits and we will eventually reach them.

## Solution: Akka Cluster Aware Routers
![Routers](images/routers.png)
- Cluster Aware Routers allow work to be distributed across cluster.
- A large task can be broken into smaller tasks.
- Each task can then be routed to an instance of our application on another machine.
- We aren't limited the size of a single machine. We can add more machines to improve the performance. (Horizontal Scalability)

## Problem: The Database is a Bottleneck
![Database](images/database.png)
- Many applications leverage the database heavily.
- Multiple calls are made to the database for each incoming request.
- Locks and Transactions ensure consistency, but create contention.
- As the application scales up, the contention becomes worse, and eventually the database simply can't keep up.

## Solution: Akka Cluster Sharding
![Sharding](images/sharding.png)
- Akka Cluster Sharding distributes Actors across the cluster.
- Each Actor maintains state for a specific database identifier.
- The Actor's in memory state acts as a cache, eliminating the need for a database reads.
- The Actor Model guarantees that the state and database are always consistent.

## Problem: Shared State/Data
![Shared State](images/shared_state.png)
- Sometimes there is an information that is critical to our system.
- This information is needed in a variety of places, all the time.
- Often, this is kept in a database table and then accessed as needed.
    - In this case we return to the problem of database bottleneck.
- Or it may be kept in a cache service like Memcached or Redis.
    - This may simply move the bottleneck to another service.
    - It also creates an additional infrastructure burden.
    
## Solution: Akka Distributed Data
![Distributed Data](images/distributed_data.png)
- Akka Distributed Data provides local, replicated, in-memory data storage.
- Because it is local, and in-memory, access is very fast.
- It is asynchronously replicated to other nodes, ensuring all nodes have access to the data.
- Replication is low latency, ensuring fast updates across the cluster.
- No additional infrastructure is required.

## High Scalability
![Scalability](images/scalability.png)
- Features like Cluster Aware Routers, Cluster Sharding, and Distributed Data make Akka Cluster very powerful.
- Many traditional systems are limited by the size of a single physical machine.
- Akka Cluster allows us to take advantage of hardware available on many machines.
- It also provides ways to reduce or eliminate bottlenecks in the system.
- This allows Akka Clusters to be uniquely scalable.

