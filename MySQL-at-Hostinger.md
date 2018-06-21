At Hostinger we have various MySQL setups starting from the standalone replica-less instances to Percona XtraDB Cluster and even absolutely custom and unique high availability solution which I'm going to detail it in this blog post.




We wanted the service to be as simple as it can, thus we picked MySQL again as the source of all the data.

Ok, now how about high availability? We must survive at least one none failure without any additional configuration or huge amount of time to fallback.

We researched few implementations:
* One master and few slaves for write and read workloads. In this case if master is down we loose write sets and we have downtime;
* Two masters and few slaves for write and read workloads. In this case we need load-balancer to know where to route queries - split read/write inside the proxy (ProxySQL);
  One master in rack R1;
  Second master in rack R2;
  Consumers located in R1 and R2 respectively. If the connection is down between R1 and R2 consumers assume that R1 is the master for R1 and R2 is the master for R2 nodes - Split brain;
* Also it's possible to do that with HAProxy and `backup` option to tell the proxy do not send queries to nodes marked as backup if non-backup is alive, but the same split brain situation still happens;
* ExaZK - the custom stack formed using Zookeeper, ExaBGP. We use 3 nodes for Zookeeper which has quorum and ensures master is the only ONE across the racks. If the connection
is dead between racks, R1 consumers won't be able to connect. This solution is a little bit tricky because you have to run your own network infrastructure to achieve this goal.
We don't need any DNS record changes if master changes, we just use single IP/DNS address for both masters and application doesn't care about any underlaying parts.

We must act ASAP thus it's always better to have simpler infrastructure and respond quickly than trying to figure out what's happened and how to start to debug.
