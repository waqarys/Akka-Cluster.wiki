# Cluster Management
## Akka Management
- A running cluster requires monitoring, and occasional maintenance.
- _Akka HTTP Cluster Management_ provides your application with a set of HTTP endpoints to manage the cluster.
- It can be used to:
    - Remove members from the cluster.
    - View the status and health of the cluster and it's members.
    - View information about the cluster sharding distribution.
    
## Configuring Akka Management
```groovy
akka{
  management{
    http{
      hostname="127.0.0.1"
      port=8558
      route-providers-read-only=false
    }
  }
}
``` 
- To use Akka Management we must configure the host and port it will listen on.
- Akka Management will run on a separate port from Akka/Akka HTTP.
    - This can be useful for enforcing security policies.
- For security purposes, routes default to read-only (GET).
    - Use `route-provider-read-only = false` to enable write requests(POST/PUT etc).
- It can also be configured for Authentication, and SSL if you need additional security.

## Starting Akka Management
```scala
AkkaManagement(system).start()
```
- In addition to configuring Akka Management, we must also start the HTTP server.
- This can be done sometime after the Actor System has been created, usually during the application boot process.

## Akka Cluster HTTP Endpoints
- Running Akka Cluster HTTP Management will provide a series of HTTP endpoints, including:
    - **GET - /cluster/members/**
        - Exposes the status of the cluster, including membership, unreachable nodes etc.
    - **PUT - /cluster/members/{address}**
        - Initiates a change to the cluster membership (e.g. leave or down).
    - **GET - /cluster/shards/{name}**
        - Exposes the shard information for the shard region with the given name.
    - etc.
    
## Additional Features
- In addition to the HTTP endpoints for managing the cluster, Akka Management includes other features.
- **Akka Discovery**
    - Provides methods for locating and discovering services, supported by technologies such as Kubernetes, Marathon, DNS etc.
- **Akka Cluster Bootstrap**
    - Provides automated seed node discovery using Akka Discovery.
- **Health Check Endpoints**
    - Provides facilities for readiness and liveliness checks, useful when integrating with orchestration platforms.
    
