# Cluster Healing

## Failure Recovery
![Faiure Recovery](images/failure_recovery.png)
- When a member fails or becomes unresponsive, recovery can be simple.
    - Restart the problem member(s) on the same host and port.
    - The cluster will recognize a new instance based on the _uid_.
    - The old instance will be removed.
    - The new instance will join.
    - If this solves the issue, then the cluster will return to convrgence.
- Orchestration tools such as Kubernetes do this automatically.

## Failure Recovery II
![Failure Recovery 2](images/failure_recovery_2.png)
- Some failures, such as network partition, require additional steps to recover.
    - First, decide which side of the partition needs to be cleaned up.
    - Shutdown the members that will be cleaned up.
    - Inform the cluster that those members are _Down_.
    - Create new members to replace the old.
- Orchestration tools will **NOT** handle this automatically.
- **Note:** It is critical that old members be _Terminated_ and then _Downed_.

## Downing a member
```shell script
curl -X PUT \
    -H 'Content-Type:multipart/form-data' \
    -F operation=down \
    http://localhost:8558/cluster/members/MyService@127.0.0.1:2551
```
- Akka Management can be used to manually _Down_ a member in your cluster.
- To _Down_ a member you do an HTTP PUT to:
    - `<akka.mamagement.address>/cluster/member/<member address>`.
- An `operation` must be included as form data indicating you want to `down` the node.
- This will initiate the _Downing_ process.

## Improper Downing
![Improper Downing](images/improper_downing.png)
- When _Downing_ an _Unreachable_ member it is critical that the member be terminated first.
- Failure to terminate the member means that it may continue to operate, unaware that it has been removed from the cluster.
- This can lead to dangerous condition known as _Split Brain_ which will be discussed in the next section.