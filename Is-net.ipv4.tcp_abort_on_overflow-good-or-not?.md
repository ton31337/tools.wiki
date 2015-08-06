## What is tcp_abort_on_overflow?
If listening service is too slow to accept new connections, reset them. Default state is FALSE. It means that if overflow occurred due to a burst, connection will recover. Enable this option _only_ if you are really sure that listening daemon cannot be tuned to accept connections faster. Enabling this option can harm clients of your server.

## More details #1
After some analyzing kernel's [source](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L757) I figured out what this [function](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L559) actually do. If it can't create the child socket it just goes to [listen_overflow](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L768). It returns [NULL](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L790) if `tcp_abort_on_overflow` is disabled (default value), else it sets this packet as [ACK](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L770) and returns NULL. 

## More details #2