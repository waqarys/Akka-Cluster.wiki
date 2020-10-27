#Cluster Failure

## Member Lifecycle: With Failures
![Member Lifecycle Failure](images/member_lifecycle_failure.png)
- Unfortunately no network is safe from failures.
- When a member is disconnected from the cluster for some reason, it is marked as **Unreachable**.
- If the member recovers, then it will be marked **Reachable** again.
- If the issue is permanent, then the member must be marked as **Down**.
- A **Downed** member is permanently removed from the cluster. It cannot rejoin.

## Detecting Failures I
![Detecting Failrues I](images/detect_failure_1.png)
- To detect failures, each member in a cluster is monitored by upto 5 other members.
- Heartbeats are sent between members to verify communication.
- Each member has a configurable _Failure Detector_.
- It uses a history of heartbeats to determine the likelihood that a member is down.
- A single failed heartbeat does not mean a member is **Unreachable**.

## Detecting Failures II
![Detecting Failrues II](images/detect_failure_2.png)
- If one member determines another to be **Unreachable**, that information will be gossiped to the cluster.
- The member will remain **Unreachable** until all monitoring nodes detect it as **Reachable** again.
- Members will continue to try and reach the node until it is **Downed**.

## Reasons for Unreachable Nodes
- Most **Unreachable** members are due to:
    - Fatal application errors(crashes).
    - Resource exhaustion:
        - CPU and/or thread exhaustion.
        - Memory leaks.
        - Incorrect JVM sizing.
        - Lenghty garbage collection pauses.
        - Etc.
- A network partition or failure can also result in **Unreachable** members.
- The root cause of an **Unreachable** member should always be determined before attempting to adjust the _Failure Detector_ settings.

## Unreachable Nodes
![Unreachable Nodes](images/unreachable_nodes.png)
- When a node is considered **Unreachable**:
    - Running applications will continue to operate, but ...
    - Convergence is not possible, therefore ...
    - No leader actions are possible, therefore ...
    - **New nodes cannot fully join the cluster.**
- The **Unreachable** member(s) must become **Reachable** again or be marked as **Down** before new members can be added.

## Member State: WeaklyUp
![WeaklyUp](images/weakly_up.png)
- If a member is **Unreachable**, new members cannot fully join the cluster.
- Instead, **Joining** members are promoted to **WeaklyUp**.
- **WeaklyUp** members can be used by applications, but should not be used where consistency is important.
    - **WeaklyUp** members _cannot_ host _Cluster Shards_ or _Cluster Singletons_.
- When _convergence_ is reached, they will be prompted to **Up**.

