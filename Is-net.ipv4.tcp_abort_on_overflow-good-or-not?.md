## What is tcp_abort_on_overflow?
If listening service is too slow to accept new connections, reset them. Default state is FALSE. It means that if overflow occurred due to a burst, connection will recover. Enable this option _only_ if you are really sure that listening daemon cannot be tuned to accept connections faster. Enabling this option can harm clients of your server.

## Check if it could help you
After some analyzing kernel's [source](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L757) I figured out what this [function](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L559) actually do. If it can't create the child socket it just goes to [listen_overflow](http://lxr.free-electrons.com/source/net/ipv4/tcp_minisocks.c#L768). 