At Hostinger we have various MySQL setups starting from the standalone replica-less instances to Percona XtraDB Cluster and even absolutely custom and unique high availability solution which I'm going to detail it in this blog post.

We do not have elephant-sized databases for internal services like API, billing, clients thus the need when looking for a right solution is quite ordinary. Almost every decision ends up with a high availability as a top priority instead of scalability. Still, scaling vertically is good enough for our cases while we do not exceed a 500Gb size of the database. One and the top requirement is an ability to access the master node because we have almost equal-distant workloads for reading and writing.

Our current setup for storing all the data about the clients, servers and so forth is using Percona XtraDB Cluster formed of three nodes without any geo-replication. All nodes are running in the same datacenter. We have plans to migrate this cluster to geo-replicated cluster across three locations: the Singapore, the United States and the Netherlands. This would allow us to warrant high availability if one of the locations is unreachable.

Since Percona XtraDB Cluster uses fully synchronous replication we know that there will be higher latencies for writes, but 99% of the time it works every time is better than 40%. In addition, reads will be faster because of the local replica in every location.




* One of our best friends is BGP and BGP protocol is aged enough to buy its own beer, hence we use it a lot.
* 