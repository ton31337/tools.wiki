## test_abc.sh
```
#!/bin/bash

for i in `seq 0 2`
do
        sysctl -w net.ipv4.tcp_abc=$i
        sleep 60
        stap bin/abc.stp -o /tmp/abc_$i
        awk 'BEGIN { sum = 0; } { sum += $1 } END { print sum; }' /tmp/abc_$i
done
```
## bin/abc.stp
```
global c = 0;
probe kernel.function("tcp_ack").return
{
        if ($prior_cwnd) {
                printf("%d\n", $prior_cwnd);
                if (c++ > 500)
                        exit();
        }
}
```

## Results
![](http://donatas.net/tcp_abc.png)