I used a VPN to proxy into different parts of the world to report latency from different servers using the `ping` command on a Linux machine. The server is located in NYC, USA.

## Results

### Southern California, USA

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=44 time=93.1 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=44 time=86.6 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=44 time=91.4 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=44 time=90.0 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=44 time=91.3 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=44 time=85.2 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=44 time=87.1 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=44 time=87.6 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=44 time=87.1 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=44 time=85.2 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9010ms
rtt min/avg/max/mdev = 85.159/88.453/93.147/2.654 ms
```

### Vancouver, BC, Canada

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=52 time=116 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=52 time=112 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=52 time=115 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=52 time=115 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=52 time=112 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=52 time=113 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=52 time=116 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=52 time=114 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=52 time=113 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=52 time=113 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9012ms
rtt min/avg/max/mdev = 112.358/113.905/115.667/1.322 ms
```

### India

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=45 time=434 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=45 time=432 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=45 time=431 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=45 time=432 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=45 time=433 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=45 time=432 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=45 time=431 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=45 time=432 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=45 time=433 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=45 time=433 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 8999ms
rtt min/avg/max/mdev = 430.968/432.295/434.402/0.977 ms
```

### France

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=53 time=243 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=53 time=243 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=53 time=246 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=53 time=243 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=53 time=242 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=53 time=242 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=53 time=240 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=53 time=239 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=53 time=241 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=53 time=245 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9012ms
rtt min/avg/max/mdev = 239.419/242.413/245.867/1.841 ms
```

### Stockholm, Sweden

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=49 time=271 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=49 time=269 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=49 time=268 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=49 time=270 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=49 time=270 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=49 time=264 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=49 time=272 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=49 time=266 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=49 time=267 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=49 time=272 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9010ms
rtt min/avg/max/mdev = 263.847/269.042/272.287/2.575 ms
```

### Mexico

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=53 time=105 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=53 time=102 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=53 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=53 time=104 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=53 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=53 time=99.6 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=53 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=53 time=104 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=53 time=105 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=53 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=11 ttl=53 time=101 ms
^C
--- 157.230.6.40 ping statistics ---
11 packets transmitted, 11 received, 0% packet loss, time 10012ms
rtt min/avg/max/mdev = 99.642/102.964/105.164/1.523 ms
```

### Argentina

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=52 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=52 time=101 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=52 time=101 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=52 time=102 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=52 time=103 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=52 time=102 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=52 time=102 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=52 time=102 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=52 time=101 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=52 time=103 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9003ms
rtt min/avg/max/mdev = 100.874/102.064/103.140/0.725 ms
```

### Sydney, Australia

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=45 time=416 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=45 time=410 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=45 time=411 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=45 time=412 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=45 time=413 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=45 time=415 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=45 time=413 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=45 time=412 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=45 time=411 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=45 time=418 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9011ms
rtt min/avg/max/mdev = 410.213/412.979/417.879/2.410 ms
```

### Taiwan

```
➜  socket-io-ping-test ping 157.230.6.40
PING 157.230.6.40 (157.230.6.40) 56(84) bytes of data.
64 bytes from 157.230.6.40: icmp_seq=1 ttl=49 time=259 ms
64 bytes from 157.230.6.40: icmp_seq=2 ttl=49 time=257 ms
64 bytes from 157.230.6.40: icmp_seq=3 ttl=49 time=261 ms
64 bytes from 157.230.6.40: icmp_seq=4 ttl=49 time=260 ms
64 bytes from 157.230.6.40: icmp_seq=5 ttl=49 time=258 ms
64 bytes from 157.230.6.40: icmp_seq=6 ttl=49 time=261 ms
64 bytes from 157.230.6.40: icmp_seq=7 ttl=49 time=258 ms
64 bytes from 157.230.6.40: icmp_seq=8 ttl=49 time=257 ms
64 bytes from 157.230.6.40: icmp_seq=9 ttl=49 time=258 ms
64 bytes from 157.230.6.40: icmp_seq=10 ttl=49 time=257 ms
^C
--- 157.230.6.40 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9009ms
rtt min/avg/max/mdev = 256.880/258.612/261.115/1.477 ms
```