Since we started with two data centers in the United Kingdom and the United States there was everything like a mess. No automation, no version control for routers configurations, single uplink per datacentre, stretched VLANs between racks, the static routes with ECMP, which means a gap if one of the anycast nodes fails and so on.

As we wrote in the previous post we started using automation for network and the first deployment was in Singapore and Netherlands. A few weeks ago we installed redundant uplinks using different peers and locations in the Netherlands eliminating the single point of failure.

We keep an eye on defined uptime as SLO which is 99.9%, thus we always try to climb over this SLO to have more time on testing edge cases like "what happens if we reboot one of the spine routers?" or periodic servers upgrades (depends on available SLO). Basically, we do this during our "Gaming Day". Frankly speaking, "gaming" is not literal. We named it so because it's just like a game: you move, wait for a response from the system, then it's your turn again to do something and so on and so forth the whole day (sometimes few days or even whole week). Hence, we always have up-to-date and safe systems and ready to serve even better quality for our clients.

To avoid spending our available SLO budget redundant connections and uplinks ensure high availability during routers upgrades or (un)planned datacenter maintenances.

Every server which is serving anycast must be connected with ToR (top-of-rack) switch using BGP protocol. We still have locations where we use mixed iBGP/eBGP sessions for internal peerings. It's totally a mess operating such a zoo-ish environment. But it's not so bad while there is a space for improvements.

Before launching anycast in Netherlands and Singapore I refactored connections for all datacenters:
* Removed static routes;
* Rebootstrapped anycast nodes with installed ExaBGP which is responsible for announcements;
* Unified routing configurations across the datacenters.

As I mentioned before we used mixed types of peerings, both have their own pros/cons, but the standardization and simplicity are the keys to automation.

Hence, configuration snippet for the servers just looks like:

```
router bgp <leaf-private-as>
  neighbor SERVERS peer-group
  neighbor SERVERS remote-as 65030
  neighbor SERVERS local-as 65534 no-prepend replace-as
  neighbor 2a02:4780:8::fefe peer-group SERVERS
```

`leaf-private-as` is unique AS number per rack to identify routes and force using eBGP connections avoiding additional route reflectors in the middle. `remote-as` we use the same for all servers in all datacenters and `local-as` keep the same as well to have ONE configuration that matters. From the server point of view, it's enough to define prefixes to announce and that's it, everything else is done automatically.

We expand anycast usage as much as possible for new services. At first, we launched 000webhost.com reverse proxies with anycast network, later launched DNS services, API services, even Redis slaves are using anycast address to _discover_ master node. We are planning to use anycast even for MySQL setups. 

Last week we migrated our [file manager](files.hostinger.com) to anycast network as well. We deployed two instances per datacentre and had a problem where should we store sessions for every location. Centralised memcached/Redis would be to slow for intercontinental connections. Spin up decentralized and dedicated sessions store per datacentre? How about keeping single and unified `/etc/php.ini` for every deployment? Not a problem, anycast to the rescue again. And we have a single role per deployment.

![](http://donatas.net/redis-anycast.png)

This is the DNS traffic switch to anycast for any1.hostinger.com and any2.hostinger.com.
![](http://donatas.net/dns-anycast.png)

To add more glue we use IPv6 everywhere internally(!) and almost everywhere externally. We even switched API calls and other critical parts through IPv6 instead of IPv4. Our new _private_ network (10.0/16) just became the IPv6 network. Operating both protocols literally means having high availability because if IPv4 is down, it's likely possible that traffic will flow through the IPv6 path and vice versa. Even different upstream along the path could be picked for the destination.

We have in our roadmap to provide a unique IPv6 address for every website or client. How cool is that? It would solve many issues. For instance, with IPv4, if IP is null-routed, many clients are affected if they point to the same IP. With IPv6 this is different, we can give unique IPv6 per website or client and avoid this kind of problem.

#### Conclusion

We improved our network infrastructure in the last few months a lot and clients will gain performance for sure. There are a lot of work to do more, but we gained a pace and moving forward. In the near future, we will upgrade the network in the United States datacenter.

What performance gain is this change for?
We are moving to fully redundant network to make sure as less interrupts as possible while upgrading or unpredictable failures.

Anycast which we deployed in two new locations will speedup DNS responses for the clients. 000webhost.com and Hostinger (partially) clients are now using anycast with three locations: the United States, Netherlands, and Singapore.
