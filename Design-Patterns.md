The use of design patterns enables application architects to design applications for their intended resiliency and scale requirements. In addition, design patterns can play a critical role in accelerating delivery cycles for software.

For the past few years the trend has been Cloud First –  this is now changing. Cloud First has evolved from migration of applications to becoming Cloud Native.  

Cloud Native provides organizations with the capability to rapidly develop and deploy software that adapts to changing operational conditions automatically. The skilled use of patterns in application architecture is necessary to accomplish speed, resiliency, and scale for applications.  
* Speed – Narrowly focused services are at the core of design patterns, which are the building blocks of applications and critical to rapid application deployment   
* Resiliency – The ability for a system to gracefully handle and recover from failures   
* Scale – A system with scalability is one that can handle increases in load without impact of performance 

**Integration of Design Patterns and Agile Development**

In the early phases of the lifecycle, project teams can incorporate thinking from a pattern perspective for better downstream outcomes and each Agile phase should consider the use of architectural patterns. The piece of the puzzle many teams miss is that it’s not only important to think about pattern choices in the beginning, but also to carry them through the entire Agile methodology in every phase. Incorporating patterns in the requirements phase leads to better scalability (GateKeeper and Static Content Hosting), including pattern choices in code (Indexed Tables, Materialized view and Priority Queue), and pattern alignment with rapid deployment via automation. 



# Essential Principles and Patterns for Cloud Native Architecture

## Scalability
* **Patterns**: Decomposition, Partitioning, Stateless, Elasticity, Caching, CDN, Queue Worker, Pipes and Filters, Encapsulation, Materialized View, Eventual Consistency
* Understand customer SLA for performance.
* Measure and profile performance with load benchmarks.
* Partition and decompose workloads into discrete units.
* Partition around data, network, and compute limits.
* Design for horizontal scalability (scaling out/in vs. up/down).
* Ensure applications and services are stateless.
* Avoid client affinity and server-side session state.
* Minimize coordination and shared state.
* Queue I/O and CPU intensive requests as background tasks.
* Distribute background tasks across multiple workers.
* Cache items that don’t change much.
* Use CDN for caching static data.
* Reduce chatty interactions between components.
* Build golden component images using Docker.
* Leverage PAAS auto-scaling features with golden images.
* Consider compression and binary format for DTO transfer.
* Optimize SQL indexes and queries.
* Consider document/graph DB or de-normalizing data model.
* Avoid locking database resources.
* Prefer optimistic concurrency and eventual consistency.
* Minimize time that connections and resources are in use.
* Minimize number of connections required.


## Resiliency
* **Patterns**: Redundancy, Load Balancing, Retry, Circuit Breaker, Replication, Healthchecks, Telemetry
* Understand customer SLA for availability.
* Analyze system to identify failures, impact, and recovery.
* Use redundant components to minimize single point of failure.
* Use load balancing to distribute requests.
* Handle transient failures with limited retries and back-off.
* Handle persistent failures with circuit breaker that falls back to reasonable action while dependency is unavailable.
* Use multiple availability zones.
* Monitor health of dependencies and endpoints.
* Checkpoint long-running transactions.
* Design for failure and self-healing.
* Understand replication methods for data sources.
* Automate persistent data backup.
* Document failover/failback processes and test them.
* Throttle excessively active clients. Block bad actors (DDoS).
* Perform fault injection testing to verify system resiliency.


## Security
* **Patterns**: Defense in Depth, Least Privilege, Trace-ability, Federated Identity, Gatekeeper, Compartmentalize
* Apply defense in depth; secure all resources — not just edges.
* Secure weakest link.
* Trust reluctantly and verify.
* Fail securely.
* Pay attention to data privacy and residency requirements.
* Protect data at rest (storage encryption) and in transit (SSL).
* Mitigate DDoS using cloud platform’s network layer.
* Enforce ACL’s at network, application, and data layers.
* Conduct vulnerability analysis and penetration tests.
* Manage keys carefully and secure with hardware tokens.
* Use SSO, multi-factor authentication, and federated identity.
* Use anti-virus and anti-malware for network and host nodes.
* Simplify BCDR through PaaS centric, automated backup and recovery.
* Integrate diagnostics of network, application, and data layers to have monitor system and correlate enterprise intrusions.
* Prefer connectivity from cloud to on-prem resources using dedicated, private WAN links vs. VPN tunnels over public links.


## Application Design
* **Patterns**: High Cohesion, Loose Coupling, Single Responsibility, Open/Closed, Interface Segregation, Dependency Inversion, DDD, CQRS, REST, Messaging
* Design with the organization goals and end-user in mind.
* Design for evolution and change.
* Prefer loosely-coupled components whose communication is asynchronous that can evolve, heal, and scale smarter.
* Separate infrastructure logic from domain logic.
* Prefer RESTful Web API’s for external communication.
* Prefer asynchronous messaging for internal communication.


## Management and Monitoring
* **Patterns**: Telemetry, Automation, DevOps, Source Control, Agile
* Design for IT Ops (Deploy, Monitor, Investigate, Secure)
* Document system release process and use change control.
* Automate system build and deployment processes.
* Implement logging and alerting in all system components.
* Instrument components to monitor availability, performance, and health.
* Standardize log formats and metrics.
* Inventory, inspect, and audit cloud assets.
* Use distributed tracing (asynchronous, Correlation ID).
* Version and control configuration like other system artifacts.
* Use Agile project methodology for iterative development and release.

## References
* https://aws.amazon.com/architecture/
* https://docs.microsoft.com/en-us/azure/architecture/