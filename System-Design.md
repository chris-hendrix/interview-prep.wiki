# Resources

* [Hello Interview](https://www.hellointerview.com/learn/system-design/in-a-hurry/how-to-prepare)  
* [System Design School](https://systemdesignschool.io/problems)

# Delivery Framework
## **1 Requirements (~5 minutes)**

* **Functional:** Choose 3 “User should be able to…”  
* **Nonfunctional:**  
  * CAP  
  * Scalability: bursts of traffic  
  * Latency: e.g., low-latency search  
  * Durability: how bad is data loss?  
  * Fault tolerance: redundancy, failover  
  * Security: encryption, DDOS, auth  
* **Capacity estimation:** Only necessary if you need to shard  
  * ~100k seconds per day  
  * 100B per text field

## **2. Core Entities (~2 minutes)**

* Define the objects of the system

## **3. API or System Interface (~5 minutes)**

* Define routes if using REST  
* Websockets if needed  
* List dataflows (optional): This will map to your high-level design

## **4. High-Level Design (~10-15 minutes)**

* If remote, use [https://excalidraw.com/](https://excalidraw.com/)  
* Satisfy the API only (keep it simple)

## **5. Deep Dives (~10 minutes)**

# Core Concepts

## **Scaling**

* Horizontal scaling is not always the solution  
* **Work distribution:** Balance requests between machines  
* **Data distribution:** One service, one DB (avoid fan-out)

## **Consistency**

* Define consistency service by service and layer by layer  
* Social networks do not require strong consistency, but payments do

## **Locking**

* **Race condition:** Multiple clients accessing the same resource  
* **Small locks:** Lock as little data as possible  
* **Short locks:** Limit the time  
* **Optimistic concurrency:**   
  * Assumption: No conflicts most of the time  
  * Check version, handle conflict if write is done on an outdated version

## **Indexing**

* Mostly on DBs  
* **Elasticsearch for secondary indexes:** Search by text, geospatial, vectors

## **Communication Protocols**

* **HTTPS:** Request-response  
* **Long polling:** Request is kept open until new data is sent; compromise between HTTPS and Websockets  
* **Websockets:** Used for real-time events; challenging for load balancers and firewalls  
* **Server-Sent Events:** Similar to long polling but only server-to-client

## **Security**

* Consider auth, data encryption, rate limiting (to prevent data scraping)

## **Monitoring**

* **Infrastructure-level:** CPU, memory, disk, network usage (e.g., Datadog)  
* **Service-level:** Latency, error rates, throughput  
* **Application-level:** Active sessions/connections (e.g., Google Analytics)

# Key Technologies

## **Core Database**

* **Relational (Postgres, MySQL):**  
  * Joins, indexes (B-tree or hash)  
  * Transactions (e.g., create a user and post simultaneously)  
* **NoSQL (DynamoDB, MongoDB):**  
  * Benefits: Flexible, scalable, big-data, real-time  
  * Types: Key-value, column-family, graph  
  * Indexes (B-tree or hash), scales horizontally (consistent hashing, sharding)

## **Blob Storage (S3)**

* Store videos in blob storage; store metadata in a database  
* Durable, scalable, cheap, secure, supports direct-to-client, chunking

## **Search-Optimized Database (Elasticsearch)**

* **Inverted index:** `{word1: [book1, book2, book3]}`  
* Tokenizing (convert word to number), stemming (reduce word to root form)  
* Fuzzy search

## **API Gateway**

* Sits between client and microservices; be sure to include in diagrams

## **Load Balancer (NGINX)**

* Required for multiple nodes handling the same requests  
* Redundant to draw in interviews

## **Queue (SQS)**

* Uses: Buffer request spikes, distribute heavy work across a system  
* Retries, dead letter queues (for debugging), scaling with partitions, backpressure (slow incoming)

## **Streams (Kafka)**

* Uses:  
  1. Real-time data  
  2. Event sourcing (e.g., transaction timelines for banks)  
  3. Multiple consumers  
* Can be partitioned and replicated

## **Distributed Lock**

* Locks across services (e.g., ticket in a user’s cart)  
* Stored in Redis nodes (e.g., Redlock)  
* Consider: Granularity, expiration, deadlocks

## **Distributed Cache (Redis, Memcached)**

* Example: Cache results of heavy background jobs/queries; update as needed  
* **Eviction:** LRU, FIFO, LFU  
* **Write strategies:**  
  * Write-through: Write to both cache and DB simultaneously  
  * Write-around: Write to DB only  
  * Write-back: Write to cache first, then to DB

## **CDN (Cloudflare)**

* Caches content on servers close to users, such as HTML, API responses, and static media

# Deep Dives

## **Redis**

* **Fast:** 100k writes/second  
* **Uses:** Cache, distributed lock (Redlock), leaderboard (sorted set), events (like Kafka)  
* **Hot-key issue:** Redis cluster with one popular item

## **Elasticsearch**

* **Setup:** Create column-to-type mapping, POST or PUT each item  
* **Concurrency control:** Use `_version` to manage simultaneous updates  
* **Query:** Custom query language with sorting (sorts by `_score` by default)  
* **Architecture:** Multiple nodes (master, data, search, ingest)  
* **Uses:** Read-heavy workloads

## **Kafka**

* **Event flow:**  
  * Event enters Kafka cluster  
  * Kafka cluster has multiple **brokers** (servers), each with 1TB and 10k messages/second  
  * Brokers contain multiple **topics**  
  * Topics are divided into **partitions** (queues of events)  
  * Events are consumed (subscribed to topic)  
* **Message queue:**  
  * Consumers pull messages when ready  
  * Examples: Sync processing, ordered processing, decoupling producer/consumer  
  * Similar to SQS  
* **Stream:**  
  * Consumers continuously consume events  
  * Examples: Continuous real-time data processing, pub/sub systems  
* **Hot partitions:** Handle with random no-key, salting, compound keys, or slow producers

## **Cassandra (Wide-Column DB)**

* **Data retrieval:** `cell = data[keyspaceId][tableId][rowId][columnId]`  
* **Partitioning:** Nodes created on a ring; new node added, nearby data migrates  
* **CAP tuning:** Balance between consistency and availability (quorum)  
* **Coordinator node:** Routes requests to correct nodes  
* **Gossip:** Enables fault tolerance (temporary storage in another node)  
* **Example:** Discord messages with 10-day `bucket_id`, shard by channel and bucket, sort by time descending  
* **When to use:** High availability, high writes, sparse data, durability  
* **When NOT to use:** Strong consistency, joins, ad hoc aggregations

## **DynamoDB (Key-Value, AWS)**

* **Data retrieval:** `cell = data[tableId][itemId][attribute]`  
* **Partitions:** Partition key (consistent hash) + sort key (B-tree)  
* **Secondary indexes:**  
  * GSI: Separate table, different partitioning, async updates  
  * LSI: Local table, same partition, sync updates  
* **CAP tuning:** Eventual consistency (default), strong consistency (transaction-based)  
* **Security:** Data encrypted by default  
* **Capacity:** One shard supports 4MB RPS, 1MB WPS (can be **expensive**)  
* **When to use:** Most cases  
* **When NOT to use:** Cost (reads + writes + storage), joins, vendor lock-in

# Template
![Template](https://systemdesignschool.io/concepts/design-template/design-diagram.png)

