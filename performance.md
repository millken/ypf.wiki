***
with gzip(3)
```
[root@cloud wrk]# wrk -t 12 -c 200 -d 30s "http://swoole.test.lo/?a=1&b=2&c=111134"
Running 30s test @ http://swoole.test.lo/?a=1&b=2&c=111134
  12 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    41.98ms   29.47ms 189.22ms   67.30%
    Req/Sec   402.32     71.79   777.00     75.36%
  144269 requests in 30.02s, 30.82MB read
Requests/sec:   4805.76
Transfer/sec:      1.03MB
[root@cloud wrk]# date
Tue Mar 29 17:19:28 CST 2016
```

without gzip
```
[root@cloud wrk]# wrk -t 12 -c 200 -d 30s "http://swoole.test.lo/?a=1&b=2&c=111134"
Running 30s test @ http://swoole.test.lo/?a=1&b=2&c=111134
  12 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    40.31ms   27.51ms 192.77ms   67.77%
    Req/Sec   415.75     75.95     0.94k    75.47%
  149095 requests in 30.03s, 30.14MB read
Requests/sec:   4964.67
Transfer/sec:      1.00MB
[root@cloud wrk]# date
Tue Mar 29 17:17:23 CST 2016
```
with header,gzip(3)
```
[root@cloud wrk]# wrk -t 12 -c 200 -d 30s "http://swoole.test.lo/?a=1&b=2&c=111134"
Running 30s test @ http://swoole.test.lo/?a=1&b=2&c=111134
  12 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   155.59ms  127.10ms   1.83s    96.16%
    Req/Sec   107.93     66.21   630.00     83.02%
  37868 requests in 30.05s, 7.80MB read
  Socket errors: connect 0, read 0, write 0, timeout 45
Requests/sec:   1259.97
Transfer/sec:    265.78KB
[root@cloud wrk]# date
Tue Mar 29 17:26:28 CST 2016