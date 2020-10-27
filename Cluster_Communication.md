# Cluster Communication

## Gossip Protocol
![Gossip Protocol](images/gossip_protocol.png)
- Akka Cluster state is communicated using a Gossip Protocol.
- At a regular interval, each member sends their view of the cluster state to a random node.
- This information includes:
    - The status of each member (e.g. Joining, Up)
    - If each member has seen this version of cluster state (true/false).
    
## Gossip Convergence
![Gossip Convergence](images/gossip_convergence.png)
- With a stable cluster, eventually all nodes will see the same state.
- This is called convergence.
- Gossipping continues forever, as states will continue to change.
- **Note**: Each node makes it's own decision about whether it has reached convergence.

## The Leader
![Leader](images/leader.png)
- After convergence, each node will have the same sorted set of nodes.
- The first eligible node in the sorted set becomes the leader and will perform leader duties.
- Leader duties include member state changes such as making a Joining member's state as Up.
- **Note**: The leader may be different after each round of convergence if cluster membership has changed.

## Member Lifecycle: The Happy Path
![Member Lifecycle](images/member_lifecycle.png)
- A node begins in the **Joining** state.
- Once all nodes have seen the new node joining (convergence is reached), the leader sets it to **Up**.
- A node leaving the cluster will move itself to the **Leaving** state.
- Once convergence is reached, the Leader sets it to **Exiting**.
- Once convergence is reached, the leader sets it as **Removed** and must be restarted before it can join.
