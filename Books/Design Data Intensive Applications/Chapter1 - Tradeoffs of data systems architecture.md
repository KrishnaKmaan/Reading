# Replication

### Q: Why do we need replication?

1. **Geographical proximity:** Keep data geographically close to users to reduce latency.
2. **Availability:** Ensure the system continues working even if some nodes fail.
3. **Read scalability:** Distribute read queries across multiple machines to handle more read requests.

### Q: What makes replication hard?

- Data is continuously changing over time.
- Changes need to be propagated consistently across replicas.

### Q: Do we still need backups if we have replication?

**Yes.** Replication and backups serve different purposes.

1. Backups store historical snapshots of data that can be restored when needed.
2. Backups can also be used to initialize new replicas, allowing them to catch up with the leader.
3. Backups are often stored in cheaper storage, such as object storage.

### Q: What are the different types of replication?

## Single Leader / Active-Passive / Leader-Based Replication

#### Q: How does it work ?

1. One replica (node) is designated as the **Leader**, while the remaining replicas act as **Followers**.
2. All write requests are directed to a single **Leader**.
3. The Leader applies changes to its local storage and propagates those changes to Followers through a **Replication Log** or **Change Stream**.
4. Replicas apply those changes in the same order as they were written on leader
5. Reads can go to leader or any follower

> Widely used Postgres, MySQL, MogoDB/DynamoDB, Kafka etc

### Q: Sync vs Async
> Relational DB have this config but others are mostly hard coded 
- Sync -> Leader waits for followers to ack and then notify client for success
- Async -> Leader send change stream but does not wait for ack from follower before notifying the client


