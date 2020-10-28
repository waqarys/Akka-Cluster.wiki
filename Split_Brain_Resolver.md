# Split Brain Resolver

## Lightbend Split Brain Resolver
![Lightbend Split Brain Resolver](images/lightbend_split_brain_resolver.png)
- The Lightbend Split Brain Resolver is part of the Lightbend Platform.
- It includes a set of customizable strategies for _terminating_ members in order to avoid Split Brain scenarios.
- _Terminating_ the members allows your orchestration platform to take over and heal the problem.

## Strategy: static-quorum
![Static Quorum](images/static_quorum.png)
- `static-quorum` uses a fixed size _quorum_ of nodes.
- If a problem occurs, all nodes evaluate their situation.
- If they are in communication with a _quorum_ of nodes, they will _down_ any _unreachable_ nodes.
- If a _quorum_ can not be reached they will _terminate_ themselves.
- To avoid Split Brain scenarios, the _quorum_ must be larger than 1/2 the number of nodes.

## Strategy: keep-majority
![Keep Majority](images/keep_majority.png)
- `keep-majority` tracks the size of the cluster and uses a _majority_ to determine the action to take.
- If nodes are in communication with a _majority_ of nodes, they will _down_ any _unreachable_ nodes.
- if a _majority_ cannot be reached, they will _terminate_ themselves.
- The _majority_ is re-calculated whenever nodes are added or removed from the cluster.

## Strategy: keep-oldest
![Keep Oldest](images/keep_oldest.png)
- `keep-oldest` monitors the _oldest_ node in the cluster.
- If nodes are in communication with the _oldest_ node, they will _down_ any _unreachable_ nodes.
- If they cannot reach the _oldest_ node, then they will _terminate_ themselves.
- If the _oldest_ node has crashed the entire cluster will _terminate_(this is configurable).

## Strategy: keep-referee
![Keep Referee](images/keep_referee.png)
- `keep-referee` designates a specific node as the _referee_ (based on it's address).
- If nodes are in communication with the _referee_, they will down any _unreachable_ nodes.
- If they cannot reach the _referee_, they will _terminate_ themselves.
- If the _referee_ has crashed, the entire cluster will terminate.

## Strategy: down-all
![Down All](images/down_all.png)
- `down-all` is a strategy that simply makes the easiest descision possible.
- If any node becomes _unreachable_ then all nodes will _terminate_ themselves.
- This means that the entire cluster will frequently shutdown.
- It relies on having good orchestration tools to restart the cluster when a failure occurs.

## Strategy: lease-majority
![Lease Majority](images/lease_majority.png)
- `lease-majority` is a strategy that is currently reserved for _Kubernetes_ deployments.
- It uses a distributed _lease_ (lock) to make it's decision.
- Each side of a partition will attempt to obtain the _lease_.
- The side that gets the _lease_ remains while the other side _terminates_.
- A delay is added to the _minority_ side of the partition in order to favor keeping the _majority_.

## Edge Cases
![Edge Cases](images/edge_cases.png)
- An Akka Cluster can encounter many different edge cases. Eg:
    - Indirectly connected nodes.
    - Unstable nodes.
    - etc.
- Handled improperly, these edge cases can lead to a _Split Brain_.
- The Lightbend Split Brain Resolver handles these edge cases for you.