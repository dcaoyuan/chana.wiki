# Welcome to the astore wiki!

## Benchmark (Simple)
### Environment: 
```
HOST: Dell Inc. PowerEdge R420/0VD50G
CPU: 2 x Intel(R) Xeon(R) CPU E5-2420 v2 @ 2.20GHz
OS: CentOS Linux release 7.0.1406 (Core)
```

### Prepare
```shell
#/bin/sh

OPGET=http://localhost:8080/personinfo/get/
OPPUT=http://localhost:8080/personinfo/update/

curl --data @PersonInfo.avsc 'http://localhost:8080/putschema/personinfo'

for((i=1;i<=1000;i++));
do 
    curl --data-binary @PersonInfo.update ${OPPUT}${i}; 
done
```
### Simple GET
Command line:
```shell
ab -c100 -n100000 -k 'http://localhost:8080/personinfo/get/1'
```

Result:
```
Server Software:        spray-can/1.3.2-20140909
Server Hostname:        localhost
Server Port:            8080

Document Path:          /personinfo/get/1
Document Length:        65 bytes

Concurrency Level:      100
Time taken for tests:   2.164 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      27200000 bytes
HTML transferred:       6500000 bytes
Requests per second:    46221.08 [#/sec] (mean)
Time per request:       2.164 [ms] (mean)
Time per request:       0.022 [ms] (mean, across all concurrent requests)
Transfer rate:          12277.47 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       2
Processing:     0    2   1.2      2      14
Waiting:        0    2   1.2      2      14
Total:          0    2   1.2      2      14

Percentage of the requests served within a certain time (ms)
  50%      2
  66%      2
  75%      2
  80%      2
  90%      2
  95%      2
  98%      2
  99%     12
 100%     14 (longest request)
```
### Simple SET
Command line:
```shell
ab -c100 -n100000 -k -p PersonInfo.update -T 'application/octet-stream' 'http://localhost:8080/personinfo/update/1'
```
PersonInfo.update:
```
.
{"name":"Martin Odersky","age":50}
```

Result:
```
Server Software:        spray-can/1.3.2-20140909
Server Hostname:        localhost
Server Port:            8080

Document Path:          /personinfo/update/1
Document Length:        2 bytes

Concurrency Level:      100
Time taken for tests:   2.590 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      20800000 bytes
Total body sent:        22300000
HTML transferred:       200000 bytes
Requests per second:    38616.00 [#/sec] (mean)
Time per request:       2.590 [ms] (mean)
Time per request:       0.026 [ms] (mean, across all concurrent requests)
Transfer rate:          7843.88 [Kbytes/sec] received
                        8409.54 kb/s sent
                        16253.42 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.0      0       2
Processing:     1    3   1.1      2      14
Waiting:        1    3   1.1      2      14
Total:          1    3   1.1      2      14

Percentage of the requests served within a certain time (ms)
  50%      2
  66%      3
  75%      3
  80%      3
  90%      3
  95%      3
  98%      3
  99%     10
 100%     14 (longest request)
```

### Compare with simple ping/pong
Command line:
```shell
ab -c100 -n100000 -k 'http://localhost:8080/ping'
```

Result:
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

