# Cluster Formation

## Akka Address
![Address](images/akka_address.png)
- Each actor has an address.
- Addresses can be local or remote.
- Remote addresses allow actors to communicate over the network.
- The Actor address takes the form:
    `akka://<ActorSystem>@<HostName>:<Port>/<ActorPath>`
    
## Akka Remote Transports
```groovy
akka{
  remote{
    artery{
      enabled=on
      transport=tcp
      canonical.hostname="127.0.0.1" //The IP address of the actor system
      canonical.port=2551 //The network port of the actor system
    }
  }
}
```
- To use remote address, the Actor System must be configured with a remote transport protocol.
- Here we see Akka configured using the _Artery_ backend.
- There are different transports available:
    - `aeron-udp` - High throughput, low latency.
    - `tcp` - Good throughput and latency, but less than aeron-udp.
    - `tls-tcp` - For when encryption is required.
    
## Akka Cluster
![Akka Cluster](images/akka_cluster.png)
- Akka Cluster leverages the remote capabilities of Akka.
- It automates and simplifies the complexity involved with remote addresses.
- It links multiple Actor Systems together into a single cluster of Actor Systems.
- All member Actor Systems must have the same name.
- **Best Practice**: Use Akka Cluster when you want actors to communicate across the network. 

## Akka Cluster Configuration
```groovy
akka{
  actor{
    provider="cluster"
  }
}
```
- In order to enable Akka Cluster we must set Akka's Actor Provider to use the Cluster.
- This allows the Actor System to manage actors on other nodes.
- We must also provide the same remote configuration we saw previously(`akka.remote.artery...`).

## Akka Cluster Member
![Akka Cluster](images/cluster_member.png)
- Each instance of the Actor System that connects to the cluster is called a member, or node.
- Each cluster member can be addressed with a combination of `hostname` and `port`.
- A `uid` is also included as a _unique identifier_ for each incarnation of the `hostname` and `port`.
- Everytime the Actor System at the `hostname` and `port` is restarted, a new `uid` will be generated.
- A given `hostname`, `port`, `uid` combination can only join the cluster once.

## Joining a Cluster
![Akka Cluster](images/joining_cluster.png)
- Joining an Akka Cluster requires an initial set of contact points, known as _seed nodes_.
- _Seed nodes_ don't need to be special in any way. Any member of a cluster can potentially act as a seed node.
- When the node has fully joined and been accepted into the cluster, the _seed nodes_ are no longer used.

## Configuring Seed Nodes
```groovy
akka{
  cluster{
    seed-nodes = [
        "akka://ClusterSystem@127.0.0.1:2551",
        "akka://ClusterSystem@127.0.0.1:2552",
        "akka://ClusterSystem@127.0.0.1:2553",
    ]
  }
}
```
- Akka has built in support for statically configured seed nodes.
- A set of addresses is provided through configuration.
- Other techniques such as Akka Cluster Bootstrap leverage available infrastructure to dynamically assign seed nodes.

## Forming a Cluster
![Cluster Fomation](images/cluster_formation.png)
- The first node in the seed list is required during cluster formation.
- When the _first_ seed node tries to join:
    - If the cluster has not formed:
        - It will _form a cluster of one node_.
    - If the cluster has already formed:
        - It will _join the existing cluster_.
- All other nodes require an existing cluster to join.
- Once the cluster has formed, the first node is not important. 

## Restarting Seed Nodes
![Restarting Seed Nodes](images/restart_seed_nodes.png)
- Seed Nodes represent _initial contact points_ for the cluster.
- If all seed nodes were restarted _at the same time_, there would be no way to contact any remaining nodes.
- The remaining nodes would need to be restarted to recover.
- **Good Practice**: Ensure that one or more seed nodes remain running at all times.
- **Best Practice**: Avoid static seed node configuration. Use Akka Cluster Bootstrap instead.
