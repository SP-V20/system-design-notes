# System Design Notes

Answer order in interviews: **Define → Why needed → Example → Limitation**

# 1. Fundamentals

## Scalability
1. **Definition:** The ability of a system to handle more load by adding resources.
2. **Why needed:** Traffic and data grow, and the system must keep performance steady.
3. **Example:** Vertical = upgrade one server to 64 GB RAM. Horizontal = add 5 more app servers behind a load balancer.
4. **Limitation:** Vertical hits a hardware ceiling and is a single point of failure. Horizontal needs stateless services and adds complexity.
```
Vertical:    [Server] --> [ BIG Server ]

Horizontal:  [S] --> [S][S][S][S]
```

## Latency vs Throughput
1. **Definition:** Latency is the time for one request. Throughput is the number of requests handled per second.
2. **Why needed:** They are the two main performance goals, and improving one can hurt the other.
3. **Example:** Batching DB writes raises throughput but makes each single write slower.
4. **Limitation:** You cannot always optimize both. Always quote p95/p99 latency, not just the average.
```
Latency    = time for ONE request  (ms)
Throughput = requests per second   (RPS)
```

## Availability and Reliability
1. **Definition:** Availability is the percent of time the system is up. Reliability is how correctly it works over time.
2. **Why needed:** Downtime loses money and trust, so you design for failure.
3. **Example:** 99.9% = about 8.7 hours downtime per year. 99.99% = about 52 minutes. Achieved with redundancy and failover.
4. **Limitation:** Each extra "nine" costs much more. Redundancy adds cost and complexity.
```
Primary  <--heartbeat-->  Standby
   X (fails)                 |
                      takes over (failover)
```

## CAP Theorem
1. **Definition:** During a network partition, a distributed system must choose between Consistency and Availability.
2. **Why needed:** It guides database choice and trade-offs in distributed systems.
3. **Example:** CP: HBase, MongoDB (default). AP: Cassandra, DynamoDB.
4. **Limitation:** It is a simplification. Real systems tune consistency per operation (see PACELC: without partition, latency vs consistency).
```
        Consistency
           /\
          /  \
    CP   /    \   CA (not possible
        /______\   with partitions)
 Partition   AP   Availability
 tolerance
```

## Consistency Models
1. **Definition:** Rules for what data a read can return after a write. Strong = latest always. Eventual = replicas converge over time.
2. **Why needed:** Choosing the right level balances correctness against speed and availability.
3. **Example:** Bank balance needs strong consistency. Social media like counts can be eventual.
4. **Limitation:** Strong consistency is slower and less available. Eventual can show stale data to users.
```
Write X=5 --> [Node A] ... [Node B] ... [Node C]
Strong:   everyone sees 5 immediately
Eventual: B and C may show old value briefly
```

## ACID vs BASE
1. **Definition:** ACID = Atomicity, Consistency, Isolation, Durability (SQL). BASE = Basically Available, Soft state, Eventually consistent (NoSQL).
2. **Why needed:** Explains the trade-off between strict correctness and scale.
3. **Example:** Money transfer uses ACID. A product view counter uses BASE.
4. **Limitation:** ACID is hard to scale across nodes. BASE pushes conflict handling to the application.
```
ACID: all-or-nothing transaction
BASE: fast and available, fixes data later
```

## Back-of-Envelope Estimation
1. **Definition:** Quick math to estimate traffic, storage, and bandwidth.
2. **Why needed:** It shows whether you need one server or a distributed system, and guides design choices.
3. **Example:** 10M daily users x 10 requests = 100M/day, about 1,150 RPS average, about 3x for peak. 1 KB x 100M = 100 GB/day.
4. **Limitation:** Only approximate, so state your assumptions clearly.
```
1 day = ~100,000 sec
RPS = requests/day / 100,000
Storage = items x size x retention
```

# 2. Networking and Entry Points

## DNS
1. **Definition:** The system that translates domain names into IP addresses.
2. **Why needed:** Humans use names, machines use IPs. DNS can also route users to the nearest region.
3. **Example:** `api.myapp.com` resolves to the IP of the closest data center via Route 53 latency routing.
4. **Limitation:** Caching (TTL) delays changes, so failover is not instant. DNS is also an attack target.
```
Browser -> DNS resolver -> Root -> TLD -> Authoritative
                                        |
                           IP 34.1.2.3 <-
```

## CDN
1. **Definition:** A network of edge servers worldwide that cache and serve content near users.
2. **Why needed:** Cuts latency and offloads traffic from the origin.
3. **Example:** JS, images, and videos served from CloudFront. A user in India is served from a nearby edge.
4. **Limitation:** Cache invalidation is hard, and users may see stale content until the TTL expires.
```
User -> [Edge server] --miss--> [Origin]
            ^ cached copy
```

## Load Balancer
1. **Definition:** Distributes incoming requests across multiple servers.
2. **Why needed:** One server cannot handle all traffic and is a single point of failure.
3. **Example:** AWS ALB uses round robin across 5 Node.js instances and skips those failing health checks.
4. **Limitation:** The LB can itself be a single point of failure, so run redundant LBs. Sticky sessions can cause uneven load.
```
Clients
   |
[ LB ]
 / | \
S1 S2 S3
```
Algorithms: round robin, least connections, IP hash. L4 works on TCP, L7 works on HTTP paths.

## Reverse Proxy
1. **Definition:** A server in front of backends that forwards client requests and returns responses.
2. **Why needed:** Hides internal servers and handles SSL termination, compression, and caching in one place.
3. **Example:** Nginx terminates HTTPS and forwards to app servers on port 3000.
4. **Limitation:** Adds a network hop, and if it fails the whole entry point is down.
```
Client -> [Reverse Proxy] -> App servers
(Forward proxy sits in front of CLIENTS instead)
```

## API Gateway
1. **Definition:** A single entry point for all client requests to microservices.
2. **Why needed:** Centralizes auth, rate limiting, routing, and logging.
3. **Example:** A mobile app calls `/orders`. The gateway validates the JWT and routes to the Orders service.
4. **Limitation:** Can become a bottleneck or a "mini monolith" if too much logic is placed in it.
```
Client -> [API Gateway] -+-> Users svc
                         +-> Orders svc
                         +-> Payments svc
```

## REST, gRPC, GraphQL
1. **Definition:** REST = resource-based HTTP APIs. gRPC = binary RPC over HTTP/2. GraphQL = client asks for exactly the fields it needs.
2. **Why needed:** Different clients and services need different communication styles.
3. **Example:** REST for public APIs, gRPC between internal microservices, GraphQL for a mobile app needing flexible data.
4. **Limitation:** REST can over/under-fetch. gRPC is harder to debug and not browser-native. GraphQL has caching and N+1 query challenges.
```
REST:    GET /users/1
gRPC:    UserService.GetUser(id)  (binary, fast)
GraphQL: { user(id:1){ name } }   (pick fields)
```

## WebSockets, Long Polling, SSE
1. **Definition:** Ways to push real-time data. WebSocket = two-way persistent connection. SSE = server-to-client stream. Long polling = repeated held requests.
2. **Why needed:** Plain HTTP is request/response, so it cannot push updates.
3. **Example:** Chat and live trading use WebSockets. Live score or notifications can use SSE.
4. **Limitation:** Persistent connections use server memory, are harder to load balance, and need reconnect handling.
```
HTTP:       Client --req--> Server --res-->
WebSocket:  Client <=====two-way=====> Server
```

# 3. Databases and Storage

## SQL Database
1. **Definition:** A relational database with tables, fixed schema, and ACID transactions.
2. **Why needed:** For structured, related data that needs strong consistency.
3. **Example:** PostgreSQL for banking, where a transfer fully succeeds or fully rolls back.
4. **Limitation:** Hard to scale writes horizontally, since writes usually go to one primary.
```
[Users]--<[Orders]--<[Order_Items]
  (tables linked by foreign keys, joined in queries)
```

## NoSQL Database
1. **Definition:** A non-relational database (key-value, document, column, graph) with flexible schema.
2. **Why needed:** Massive scale, high write throughput, and changing data shapes.
3. **Example:** DynamoDB for shopping carts by user ID, MongoDB for product catalogs.
4. **Limitation:** Weaker joins and often eventual consistency, so complex queries and transactions are harder.
```
Key-Value : user:1 -> {...}
Document  : { _id, name, tags[] }
Column    : Cassandra wide rows
Graph     : (A)-[friend]->(B)
```

## Indexing
1. **Definition:** A data structure (usually B-tree) that speeds up lookups on a column.
2. **Why needed:** Without an index the DB scans every row (full table scan).
3. **Example:** Index on `users(email)` makes login lookups take milliseconds instead of seconds.
4. **Limitation:** Slows down writes and uses extra storage. Too many indexes hurt performance.
```
Query email='a@x.com'
   |
[B-tree index] -> row pointer -> row
(vs scanning all rows)
```

## Replication
1. **Definition:** Keeping copies of the same data on multiple database nodes.
2. **Why needed:** High availability, fault tolerance, and read scaling.
3. **Example:** One primary takes writes, two read replicas serve reads. If the primary fails, a replica is promoted.
4. **Limitation:** Replication lag means replicas may return stale data, and failover adds complexity.
```
Writes -> [Primary] --sync--> [Replica 1] <- Reads
                     \------> [Replica 2] <- Reads
```

## Sharding (Partitioning)
1. **Definition:** Splitting a large dataset across multiple nodes by a shard key.
2. **Why needed:** One node cannot hold all data or handle all writes.
3. **Example:** Users split across 4 shards by `user_id % 4` or by consistent hashing.
4. **Limitation:** Cross-shard queries and joins are hard. A bad shard key causes hot spots. Resharding is painful.
```
Router
 / | | \
S0 S1 S2 S3   (each holds part of the data)
```

## Consistent Hashing
1. **Definition:** Maps keys and nodes onto a ring so adding or removing a node only moves a small share of keys.
2. **Why needed:** With `hash % N`, changing N remaps almost every key.
3. **Example:** Distributed cache cluster adds a node and only about 1/N of keys move. Virtual nodes balance the load.
4. **Limitation:** Uneven distribution without virtual nodes, and more complex to implement.
```
      NodeA
   .-'     '-.
 key1       NodeB
   '-.     .-'
      NodeC
key goes to the next node clockwise
```

## Denormalization
1. **Definition:** Deliberately duplicating data to avoid expensive joins.
2. **Why needed:** Speeds up reads in read-heavy systems.
3. **Example:** Store `author_name` inside each post document instead of joining the users table.
4. **Limitation:** Duplicate data can become inconsistent, and writes are more complex.
```
Normalized:   Post -> join -> User
Denormalized: Post { ..., author_name }
```

## Object Storage (S3)
1. **Definition:** Storage for large unstructured files accessed by key over HTTP.
2. **Why needed:** Databases are costly for big files, while object storage is cheap, durable, and nearly unlimited.
3. **Example:** Users upload photos to S3, and the DB stores only the URL.
4. **Limitation:** Higher latency than disk/DB and no in-place edits (replace the whole object).
```
App -> upload -> [S3 bucket]
DB: { user_id, photo_url }
```

## Search Index (Elasticsearch)
1. **Definition:** A store built on an inverted index for fast full-text search.
2. **Why needed:** SQL `LIKE '%word%'` is slow and has no relevance ranking.
3. **Example:** Product search with typo tolerance and ranking, fed from the main DB.
4. **Limitation:** Not a primary database. It is eventually consistent with the source and needs reindexing.
```
Doc1: "red shoes"   word  -> docs
Doc2: "red shirt"   red   -> 1,2
                    shoes -> 1
```

## Bloom Filter
1. **Definition:** A space-efficient probabilistic structure that tells if an item is "definitely not" or "maybe" in a set.
2. **Why needed:** Avoids expensive lookups for items that do not exist.
3. **Example:** Check a Bloom filter before querying the DB or cache, and skip the lookup if the answer is "no".
4. **Limitation:** False positives are possible (never false negatives), and items cannot be removed in a basic version.
```
item -> hash1, hash2, hash3 -> check bits
all 1 = maybe present | any 0 = not present
```

# 4. Caching

## Caching Strategies
1. **Definition:** Keeping frequently used data in fast memory (Redis, Memcached) to avoid slow lookups.
2. **Why needed:** Reduces latency and database load.
3. **Example:** Cache-aside: check Redis, on a miss read the DB and store in Redis with a 5 min TTL.
4. **Limitation:** Stale or inconsistent data, and limited memory.
```
App -> [Cache] --hit--> return
         | miss
         v
       [ DB ] -> fill cache
```
- **Cache-aside:** app manages cache
- **Write-through:** write cache + DB together, consistent but slower
- **Write-back:** write cache first, DB later, fast but risk of data loss

## Cache Eviction Policies
1. **Definition:** Rules for what to remove when the cache is full.
2. **Why needed:** Memory is limited, so you must discard something.
3. **Example:** LRU removes the least recently used item. LFU removes the least frequently used. TTL expires after a set time.
4. **Limitation:** A poor policy evicts useful data and lowers the hit rate.
```
Cache full -> evict LRU item -> insert new
```

## Cache Problems (Stampede, Penetration, Avalanche)
1. **Definition:** Stampede = many requests hit DB when a hot key expires. Penetration = requests for non-existent keys bypass cache. Avalanche = many keys expire at once.
2. **Why needed:** Knowing them shows you can keep a cache safe at scale.
3. **Example:** Fixes: locking or request coalescing, cache null results or Bloom filter, add random jitter to TTLs.
4. **Limitation:** Each fix adds complexity, so choose by the actual risk.
```
Hot key expires -> 1000 requests -> DB overload!
Fix: only 1 request rebuilds, others wait
```

# 5. Async and Messaging

## Message Queue
1. **Definition:** A system where producers send messages and consumers process them asynchronously.
2. **Why needed:** Decouples services, absorbs traffic spikes, and enables retries.
3. **Example:** Order service sends an event to SQS, and the Email service processes it later.
4. **Limitation:** Possible duplicates (need idempotent consumers), ordering issues, and harder debugging.
```
Producer -> [ Queue ] -> Consumer
                      -> Consumer
```

## Pub/Sub
1. **Definition:** Publishers send messages to a topic and every subscriber receives a copy.
2. **Why needed:** One event can trigger many independent actions.
3. **Example:** "OrderPlaced" is consumed by Inventory, Email, and Analytics services.
4. **Limitation:** Hard to trace who reacts to what, and slow subscribers need buffering.
```
Publisher -> [Topic] -> Subscriber A
                     -> Subscriber B
                     -> Subscriber C
```

## Kafka
1. **Definition:** A distributed, append-only log that stores events in partitions and lets consumers read at their own pace.
2. **Why needed:** High-throughput event streaming with replay and ordering within a partition.
3. **Example:** Clickstream events are written to Kafka, and analytics and fraud services consume them independently.
4. **Limitation:** Operationally complex, ordering is only per partition, and it is overkill for simple queues.
```
Producer -> [P0][P1][P2]  (topic partitions)
Consumer group: each partition read by one consumer
```

## Event-Driven Architecture
1. **Definition:** Services communicate by publishing and reacting to events instead of direct calls.
2. **Why needed:** Loose coupling and easier scaling and extension.
3. **Example:** Payment service emits "PaymentSuccess" and Shipping reacts to it.
4. **Limitation:** Eventual consistency, harder debugging, and event schema versioning.
```
[Svc A] --event--> [Broker] --> [Svc B]
                            --> [Svc C]
```

## CQRS and Event Sourcing
1. **Definition:** CQRS separates write (command) and read (query) models. Event sourcing stores every change as an event instead of the current state.
2. **Why needed:** Scale reads and writes independently, and keep a full audit history.
3. **Example:** Writes go to an event store, and a read-optimized view is built from the events.
4. **Limitation:** More moving parts, eventual consistency between models, and a steeper learning curve.
```
Command -> [Write model] -> events -> [Read model] <- Query
```

## Idempotency
1. **Definition:** Doing the same operation many times gives the same result as doing it once.
2. **Why needed:** Retries and duplicate messages are normal in distributed systems.
3. **Example:** Payment API takes an idempotency key, so a retried request does not charge twice.
4. **Limitation:** Needs storage of keys and extra logic.
```
Req(key=abc) -> processed
Req(key=abc) -> returns the same result, no new charge
```

# 6. Reliability Patterns

## Rate Limiter
1. **Definition:** Limits how many requests a client can make in a time window.
2. **Why needed:** Protects from abuse, DDoS, and overload, and ensures fair use.
3. **Example:** 100 requests/min per user with a token bucket stored in Redis.
4. **Limitation:** Keeping counts consistent across servers is hard, and strict limits can block legitimate bursts.
```
Request -> [Limiter] -> allowed -> Service
                    -> 429 Too Many Requests
```
Algorithms: token bucket, leaky bucket, fixed window, sliding window.

## Circuit Breaker
1. **Definition:** Stops calling a failing service for a while so failures do not cascade.
2. **Why needed:** Prevents one slow or down service from taking down everything.
3. **Example:** After 5 failures in 10 seconds the circuit opens and returns a fallback, then retries after 30 seconds.
4. **Limitation:** Needs careful thresholds and good fallbacks, and wrong tuning causes false trips.
```
CLOSED --many failures--> OPEN --timeout--> HALF-OPEN
   ^                                           |
   +------------- success ---------------------+
```

## Retry with Exponential Backoff
1. **Definition:** Retry failed calls with increasing delays plus random jitter.
2. **Why needed:** Handles temporary failures without hammering a struggling service.
3. **Example:** Wait 1s, 2s, 4s, 8s (plus jitter), then give up.
4. **Limitation:** Can still amplify load, so combine with a circuit breaker and idempotency.
```
try -> fail -> wait 1s -> try -> fail -> wait 2s -> try
```

## Service Discovery
1. **Definition:** A registry where services register themselves so others can find them dynamically.
2. **Why needed:** In microservices, instance IPs change constantly due to scaling and restarts.
3. **Example:** Services register in Consul or Kubernetes DNS, and clients look up "orders-service".
4. **Limitation:** The registry must be highly available, and stale entries can route to dead instances.
```
[Svc] -> register -> [Registry]
[Client] -> lookup -> [Registry] -> call Svc
```

## Heartbeat and Health Checks
1. **Definition:** Periodic signals showing a node is alive.
2. **Why needed:** Detect failures quickly and remove bad nodes from rotation.
3. **Example:** LB pings `/health` every 10s and removes instances that fail 3 times.
4. **Limitation:** Network delays cause false positives, and a shallow check may miss deeper problems.
```
Node --"I'm alive"--> Monitor (every few seconds)
no signal = mark as down
```

## Leader Election and Quorum
1. **Definition:** Leader election picks one node to coordinate. Quorum means a majority must agree before an action is valid.
2. **Why needed:** Avoids conflicts and split-brain in distributed systems.
3. **Example:** Raft or ZooKeeper elects a leader. With 5 nodes, 3 must agree to commit.
4. **Limitation:** Slower writes, and if the majority is lost the system cannot make progress.
```
[N1] [N2] [N3] [N4] [N5]
 vote -> N2 becomes LEADER (needs 3 of 5)
```

## Saga Pattern
1. **Definition:** A way to handle a transaction across services as a sequence of local transactions with compensating actions.
2. **Why needed:** Distributed ACID transactions across microservices are impractical.
3. **Example:** Order -> Payment -> Inventory. If Inventory fails, Payment is refunded.
4. **Limitation:** Complex to design and debug, and the system is temporarily inconsistent.
```
Order -> Pay -> Reserve stock -> Ship
          ^ refund if later step fails
```

## Gossip Protocol
1. **Definition:** Nodes periodically share state with random peers so information spreads like a rumor.
2. **Why needed:** Decentralized way to spread membership and failure info without a central server.
3. **Example:** Cassandra nodes gossip to learn which nodes are up.
4. **Limitation:** Information is only eventually consistent and takes time to spread.
```
A -> B -> D
A -> C -> E   (state spreads in rounds)
```

# 7. Architecture and Operations

## Monolith vs Microservices
1. **Definition:** A monolith is one deployable app. Microservices are small independent services.
2. **Why needed:** Microservices allow independent scaling, deployment, and team ownership.
3. **Example:** Start with a monolith, and split Payments out when it needs separate scaling.
4. **Limitation:** Microservices add network failures, distributed data, and operational overhead.
```
Monolith:      [ UI | Orders | Pay | Users ]
Microservices: [Orders] [Pay] [Users]  (over network)
```

## Authentication and Authorization (JWT, OAuth)
1. **Definition:** Authentication = who you are. Authorization = what you can do. JWT is a signed token. OAuth lets apps get limited access without sharing passwords.
2. **Why needed:** Secure access across stateless services.
3. **Example:** User logs in, gets a JWT, and sends it with each request. The gateway verifies the signature.
4. **Limitation:** JWTs are hard to revoke before expiry, so use short lifetimes plus refresh tokens.
```
Login -> Auth server -> JWT
Request + JWT -> Gateway -> verify -> Service
```

## Observability (Logs, Metrics, Traces)
1. **Definition:** The ability to understand system behavior using logs, metrics, and distributed traces.
2. **Why needed:** In distributed systems you cannot debug by looking at one server.
3. **Example:** Prometheus + Grafana for metrics, ELK for logs, Jaeger with a trace ID to follow a request across services.
4. **Limitation:** Costly at scale (storage and noise), and needs good alerts to avoid alert fatigue.
```
Logs    = what happened
Metrics = how much / how often
Traces  = path of one request
```

## Deployment Strategies (Blue-Green, Canary)
1. **Definition:** Safe ways to release a new version. Blue-green swaps between two full environments. Canary sends a small percent of traffic to the new version first.
2. **Why needed:** Reduce downtime and the risk of bad releases, and allow quick rollback.
3. **Example:** Route 5% of users to v2, watch errors, then move to 100%.
4. **Limitation:** Blue-green doubles infrastructure cost. Canary needs good monitoring and handling of mixed versions.
```
Canary:  95% -> v1
          5% -> v2

Blue-green: LB switches Blue <-> Green
```

## Containers and Kubernetes
1. **Definition:** Containers package an app with its dependencies. Kubernetes orchestrates many containers across machines.
2. **Why needed:** Consistent environments, easy scaling, and self-healing.
3. **Example:** Docker image of a Node service runs as 5 pods, and Kubernetes restarts crashed pods and autoscales on CPU.
4. **Limitation:** Steep learning curve and operational overhead for small systems.
```
[Docker image] -> [Pod][Pod][Pod] on Kubernetes nodes
```

# 8. Interview Framework

## Steps to Answer Any Design Question
1. **Definition:** A repeatable structure for system design interviews.
2. **Why needed:** Keeps you organized and shows clear thinking.
3. **Example:** Design a URL shortener using the steps below.
4. **Limitation:** Do not follow it mechanically. Adapt to what the interviewer cares about.
```
1. Clarify requirements (functional / non-functional)
2. Estimate scale (users, RPS, storage)
3. Define APIs and data model
4. Draw high-level design
5. Deep dive (DB, cache, queue, scaling)
6. Discuss bottlenecks and trade-offs
```
