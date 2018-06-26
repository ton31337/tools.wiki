At [Hostinger](https://www.hostinger.com/) we have various MySQL setups starting from the standalone replica-less instances to [Percona XtraDB Cluster](https://www.percona.com/software/mysql-database/percona-xtradb-cluster) (later just PXC), [ProxySQL](http://www.proxysql.com/) routing-based and even absolutely custom and unique high availability solution which I'm going to detail it in this blog post.

We do not have elephant-sized databases for internal services like API, billing, clients thus the need when looking for a right solution is quite ordinary. Almost every decision ends up with a high availability as a top priority instead of scalability. Still, scaling vertically is good enough for our cases while we do not exceed a 500Gb size of the database. One and the top requirement is an ability to access the master node because we have almost equal-distant workloads for reading and writing.

Our current setup for storing all the data about the clients, servers and so forth is using PXC formed of three nodes without any geo-replication. All nodes are running in the same datacenter. We have plans to migrate this cluster to geo-replicated cluster across three locations: the Singapore, the United States and the Netherlands. This would allow us to warrant high availability if one of the locations is unreachable.

Since PXC uses fully synchronous replication we know that there will be higher latencies for writes, but 99% of the time it works every time is better than 40%. In addition, reads will be faster because of the local replica in every location.

We did some research on [MySQL Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html), but it requires instances to be closer to each other and is more sensitive to latencies.
>Group Replication is designed to be deployed in a cluster environment where server instances are very close to each other, and is impacted by both network latency as well as network bandwidth.

PXC was used previously, thus we know how to deal with it in critical circumstances and make it more highly available.

In [000webhost.com](https://www.000webhost.com/) project and hAPI (Hostinger API) we use our aforementioned unique solution which selects the master node using Layer3 protocol.

One of our best friends is BGP and BGP protocol is aged enough to buy its own beer, hence we use it a lot. This implementation also uses BGP as the underlying protocol and helps to point to the real master node. To run BGP protocol we use the ExaBGP service and announce VIP address as anycast from both master nodes.

You should be asking: but how are you sure MySQL queries go to the one and the same instance instead of hitting both? We use [Zookeeper's ephemeral nodes](https://zookeeper.apache.org/doc/current/zookeeperOver.html) to acquire the lock as mutually exclusive. Zookeeper acts like a circuit breaker between BGP speakers and the MySQL clients. If the lock is acquired we announce the VIP from the master node and applications send the queries toward this path. If the lock is released, another node can take it over and announce the VIP so the application will send the queries without any efforts.
![](http://donatas.net/exazk-new.png)

The second question comes: what conditions should be met to stop announcing VIP? This can be implemented differently depending on use case, but we release the lock if MySQL process is down using systemd's `Requires` in the unit file of ExaBGP:
>Besides, with or without specifying After=, this unit will be stopped if one of the other units is explicitly stopped.

With [systemd](https://www.freedesktop.org/wiki/Software/systemd/) we can create a nice dependency tree which would ensure all dependencies are met. Stopping MySQL service or even killing or rebooting the node, systemd will stop the ExaBGP process so withdrawing VIP announcement. The final result is new master selected.

We battle test those master failovers during our [Gaming days](https://www.hostinger.com/blog/new-network-infrastructure), nothing critical was noticed _yet_.

If you think good architecture is expensive, try bad architecture ;-)
