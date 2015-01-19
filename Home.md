# Welcome to the astore wiki!

## Benchmark (Simple)
### Environment: 
```
HOST: Dell Inc. PowerEdge R420/0VD50G
CPU: 2 x Intel(R) Xeon(R) CPU E5-2420 v2 @ 2.20GHz (12 physical cores)
OS: CentOS Linux release 7.0.1406 (Core)
```

### Prepare
```shell
curl --data @PersonInfo.avsc 'http://127.0.0.1:8080/putschema/personinfo'
```
### Simple GET
Command line:
```shell
ab -c100 -n100000 -k 'http://127.0.0.1:8080/personinfo/get/1'
```

Result:
```
Document Path:          /personinfo/get/1?benchmark_only=true
Document Length:        50 bytes

Concurrency Level:      100
Time taken for tests:   1.276 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      24800000 bytes
HTML transferred:       5000000 bytes
Requests per second:    78363.89 [#/sec] (mean)
Time per request:       1.276 [ms] (mean)
Time per request:       0.013 [ms] (mean, across all concurrent requests)
Transfer rate:          18978.75 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       3
Processing:     1    1   1.1      1      13
Waiting:        0    1   1.1      1      13
Total:          1    1   1.1      1      13

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      1
  75%      1
  80%      1
  90%      1
  95%      1
  98%      1
  99%     11
 100%     13 (longest request)
```
### Simple PUT
Command line:
```shell
ab -c100 -n100000 -k -p PersonInfo.update -T 'application/octet-stream' \
 'http://127.0.0.1:8080/personinfo/update/1'
```
Where, PersonInfo.update:
```
.
{"name":"James Bond","age":60}
```

Result:
```
Document Path:          /personinfo/update/1
Document Length:        2 bytes

Concurrency Level:      100
Time taken for tests:   1.532 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      19900000 bytes
Total body sent:        21900000
HTML transferred:       200000 bytes
Requests per second:    65259.58 [#/sec] (mean)
Time per request:       1.532 [ms] (mean)
Time per request:       0.015 [ms] (mean, across all concurrent requests)
Transfer rate:          12682.28 [Kbytes/sec] received
                        13956.88 kb/s sent
                        26639.17 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       2
Processing:     1    2   1.2      1      15
Waiting:        1    2   1.2      1      15
Total:          1    2   1.2      1      15

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      1
  75%      1
  80%      1
  90%      1
  95%      1
  98%      2
  99%      3
 100%     15 (longest request)
```

### Comparing with simple ping/pong
Command line:
```shell
ab -c100 -n100000 -k 'http://127.0.0.1:8080/ping'
```

Result:
```
Document Path:          /ping
Document Length:        4 bytes

Concurrency Level:      100
Time taken for tests:   0.758 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      20100000 bytes
HTML transferred:       400000 bytes
Requests per second:    131843.15 [#/sec] (mean)
Time per request:       0.758 [ms] (mean)
Time per request:       0.008 [ms] (mean, across all concurrent requests)
Transfer rate:          25879.37 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       2
Processing:     0    1   0.4      1      17
Waiting:        0    1   0.4      1      17
Total:          0    1   0.4      1      17

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      1
  75%      1
  80%      1
  90%      1
  95%      1
  98%      1
  99%      1
 100%     17 (longest request)
```

