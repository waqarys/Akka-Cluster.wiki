# Split Brain

![Split Brain](images/split_brain.png)
- A _Split Brain_ is a destructive condition of a cluster.
- It occurs when a single cluster separates into two or more distinct clusters.
- Under normal, safe operations, this should not occur.
- However, poor cluster configuration and/or management can result in this condition.

## Crashed/Failed Nodes
![Crashed/Failed Node](images/failed_node.png)
- **Recall:** When a node fails/crashes, _Downing_ will remove the failed member.
- This is safe because the node has already been _Terminated_.

## Causes of Split Brain
![Split Brain Cause](images/split_brain_cause.png)
- Split Brain is caused by improper _Downing_ of members.
- If a member is _Downed_ but not _Terminated_ then it may form it's own independent cluster.

## Network Partitions
![Network Partitions](images/network_partitions.png)
- A Network Partition or temporary interruption creates a possible _Split Brain_ scenario.
- If _Unreachable Nodes_ are _Downed_ but not _Terminated_ it can cause a _Split Brain_.
- Each side of the partition will move back to a healthy state.
- **Each side will form it's own Cluster!**
- Even if network partition resolves, the cluster will never heal.
- **Remember:** Only _Down_ nodes that have been fully _Terminated_.

## Split Brain and Data Consistency
![Split Brain Data Consistency](images/split_brain_data_consistency.png)
- _Cluster Sharding/Singleton_ are used to enforce data consistency.
- They require _single_ actor instances to be running in the cluster.
- In a _Split Brain_ scenario **multiple clusters will form!**
- Each cluster will have it's own copy of the actors.
- This leads to inconsistency, and data corruption.
- **Remember:** Be very careful when _Downing_ unreachable nodes if using Sharding/Singletons.

## Split Brain and Orphaned Clusters
![Split Brain Orphaned  Cluster](images/split_brain_orphaned_cluster.png)
- Split Brain can also cause cluster degradation.
- Most unreachable members are due to unresponsive applications.
- These conditions are often temporary.
- Nodes that are _Downed_ but not _Terminated_ cannot rejoin the cluster.
- These nodes become _Orphaned_.
- **Remember:** If a partition is temporary, the cluster can heal itself.

## Preventing Split Brain
- _Split Brain_ can be a severe problem. But in a properly managed cluster it doesn't have to be.
- Using _Manual Downing_ allows an educated operator to ensure _Split Brain_ never occurs.
- However, manual intervention for every problem can be slow, and expensive.
- Simple situations (such as crashes) are odten handled by an orchestration platform (e.g. Kubernetes)
- The more complicated (and dangerous) situations are handled by the _Lightbend Split Brain Resolver_.

## Before Akka 2.6: Auto-Downing
```
akka.cluster.auto-down-unreachable-after=5 seconds
```
- Prior to Akka 2.6 the most cause of Split Brains was _Auto-Downing_.
- _Auto-Downing_ was enabled using `akka.cluster.auto-downing-unreachable-after` setting.
- It was intended for local testing/debugging, **not for production!** 
- It would _Down_ an unreachable node, **without Terminating it!**
- In many situations this would result in a _Split Brain_.
- _Auto-Downing_ was removed in Akka 2.6 for these reasons. 