What is FTP? Is it still alive?!

Unfortunately, yes. In general FTP protocol isn’t so cool and scalable as HTTP(S) and I think it will die soon. Linux Kernel already [killed](https://www.kernel.org/shutting-down-ftp-services.html) it. We still provide FTP access for our clients and one huge and heavy example is [files.000webhost.com](https://files.000webhost.com/).

At the start, we used separate standalone servers for different clients.

![FTP-standalone](http://donatas.net/standalone_ftp.png)

In the middle of 2017, we prepared a separate box with FTP reverse proxy (ProFTPD) to proxy all FTP requests to those standalone servers (PureFTPD). Why PureFTPD? Because it supports scanning files on upload, custom authentication handler which can be implemented easily in any programming language. The separate authentication process is running as an [ambassador](https://docs.microsoft.com/en-us/azure/architecture/patterns/ambassador) to offload authentication from PureFTPD. Hence, [Skirmantas](https://www.linkedin.com/in/skirmantasj/) wrote a custom authentication handler which caches responses in [Redis](https://redis.io/) to speed up authentication process and increase high availability.

![FTP-Prody](http://donatas.net/ftp_proxy.png)

In our case, the reverse proxy is a single box which has few IPv4 and IPv6 addresses. DNS layer load balances those IP addresses for the client to avoid hitting null routed IP address. Load balance isn't done using round-robin, we rely on [SRANDMEMBER](https://redis.io/commands/srandmember) Redis function. We use it already for our IP address randomization, thus it was very easy to adopt this approach for this case.

Like anything designed on a few table napkins, just before Black Friday, we started hitting the reverse proxy limits: segfaults, max connections, resource limits, timeouts. Raised - helped a bit, but not so long. We reduced timeouts to [OpenLDAP](https://www.openldap.org/) and Redis instances to avoid staling requests and to avoid saturation of the whole service, tried using different branches for ProFTPD, experimented with other limits and timeout options. So, I concluded that it's enough to spend time on fixing the problems around and to look and scale our FTP infrastructure a bit smarter.
What if we just add more than one proxy in front to absorb clients traffic? With HTTP(S) or other stateless protocols, it's trivial, you can load balance requests using DNS round-robin or the more sophisticated method using anycast.

![FTP-Multi-Proxy](http://donatas.net/ftp_multi_proxy.png)

Since we started [Awex](https://www.hostinger.com/blog/engineering/awex-ipv6/) we rely on PowerDNS. Hence, I modified our custom [pipe backend](https://github.com/ton31337/pdns_razor) for [PowerDNS](https://www.powerdns.com/) to fit scaling needs.

The first idea was just to use [consistent hashing](https://en.wikipedia.org/wiki/Consistent_hashing) with [client’s IP](https://tools.ietf.org/html/draft-vandergaast-edns-client-ip-01). But there will be problems with clients under carrier-grade NATs where outgoing IP addresses are changing over time.

The second idea came to use consistent hashing with client’s subnet. For IPv4 use first 24-bits and for IPv6 first 48-bits. This allows us to keep consistent DNS answers to the same client. More information about implementation see [here](http://blog.donatas.net/blog/2017/12/13/ftp-at-scale/).

So, we launched few more boxes with few additional IPv4/IPv6 addresses as with the first box and got another problem. How should DNS servers answer to the client while using different IP addresses for the same node? How to distinguish them? Rescue to the problem is groups. We created separate groups with separate IP address pools and we do group consistent hashing to return random IP address from the appropriate group, which is selected by aforementioned client's subnet. We do consistent hashing by client's subnet to select the group and return IP addresses from the selected group.

![FTP-Group-Consistent-Hashing](http://donatas.net/group_consistent_hashing.png)

Some more advantages to our infrastructure:
* Simplified upgrades - we just remove the group from DNS or re-route those IP pools over another available FTP node;
* Solved single outgoing IP address from the reverse proxy problem. Backends have limits like `MaxClientsPerIP`;
* Horizontal scaling, which means we no longer need to buy monster nodes (vertical scaling). We can spin up more nodes on demand.

#### Conclusion

It's almost impossible to replace FTP protocol with something else in shared hosting environments, because people used, use and will use what they know and like most. Thus it's crucial to adapt to the community and provide the best service around the globe.