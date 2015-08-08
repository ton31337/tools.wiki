## Tests
### Test #1 (net.ipv4.tcp_slow_start_after_idle=0 / net.ipv4.tcp_no_metrics_save=0)
### Test #2 (net.ipv4.tcp_slow_start_after_idle=1 / net.ipv4.tcp_no_metrics_save=0)
### Test #3 (net.ipv4.tcp_slow_start_after_idle=0 / net.ipv4.tcp_no_metrics_save=1)
### Test #4 (net.ipv4.tcp_slow_start_after_idle=1 / net.ipv4.tcp_no_metrics_save=1)

## Debug
```
/*
  Show how these tcp-sysctl parameters can boost TCP performance:
    net.ipv4.tcp_slow_start_after_idle
    net.ipv4.tcp_no_metrics_save
  Every time ACK is received, congestion window size is increased acording tcp_abc ip-sysctl parameter.

  @ton31337
*/

%{
#include <linux/tcp.h>
%}

global cwnd;

function get_cwnd:long(sk:long)
%{
        struct tcp_sock *tp = tcp_sk((struct sock *)STAP_ARG_sk);
        if (tp->snd_cwnd)
                THIS->__retvalue = tp->snd_cwnd;
%}

probe kernel.function("tcp_ack").return
{
        cwnd <<< get_cwnd($sk);
        printf("%d\n", get_cwnd($sk));
}

probe timer.s(60)
{
        printf("count: %d, min: %d, max: %d, avg: %d\n",
                @count(cwnd), @min(cwnd), @max(cwnd), @avg(cwnd));
        exit();
}
```