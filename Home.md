# Welcome to the astore wiki!

## Benchmark
```
Dell Inc. PowerEdge R420/0VD50G, 2 x Intel(R) Xeon(R) CPU E5-2420 v2 @ 2.20GHz
```

### spray-can

```
Server Software:        spray-can/1.3.2-20140909
Server Hostname:        localhost
Server Port:            8080

Document Path:          /ping
Document Length:        4 bytes

Concurrency Level:      100
Time taken for tests:   1.131 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      21000000 bytes
HTML transferred:       400000 bytes
Requests per second:    88426.63 [#/sec] (mean)
Time per request:       1.131 [ms] (mean)
Time per request:       0.011 [ms] (mean, across all concurrent requests)
Transfer rate:          18134.37 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       3
Processing:     0    1   1.0      1      35
Waiting:        0    1   1.0      1      35
Total:          0    1   1.0      1      35

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      1
  75%      1
  80%      1
  90%      1
  95%      2
  98%      2
  99%      2
 100%     35 (longest request)
```

### Simple GET
```
Server Software:        spray-can/1.3.2-20140909
Server Hostname:        localhost
Server Port:            8080

Document Path:          /personinfo/get/1
Document Length:        65 bytes

Concurrency Level:      100
Time taken for tests:   2.242 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      27200000 bytes
HTML transferred:       6500000 bytes
Requests per second:    44610.16 [#/sec] (mean)
Time per request:       2.242 [ms] (mean)
Time per request:       0.022 [ms] (mean, across all concurrent requests)
Transfer rate:          11849.57 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       3
Processing:     1    2   0.5      2       8
Waiting:        1    2   0.5      2       8
Total:          1    2   0.5      2       8

Percentage of the requests served within a certain time (ms)
  50%      2
  66%      2
  75%      2
  80%      2
  90%      2
  95%      2
  98%      2
  99%      7
 100%      8 (longest request)
```