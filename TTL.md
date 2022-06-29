The TTL is determined by the remote host. The ping you see in the shell is the echo response. The initial TTL is set by the OS. Linux uses 64, Windows 128 and Routers 255. Every Hop reduces the TTL by at least 1.

For example: If you ping an Linux Host and there are 12 Hops between, than the TTL is 64-12 = 52.

...credit Pyloor stack overflow

Example:
**Lets ping ipif.org: **    ..A Simple Public IP Address API.  https://www.ipify.org/

** ❯ ping ipify.org -c 4**

PING ipify.org (64.185.233.11): 56 data bytes
64 bytes from 64.185.233.11: icmp_seq=0 ttl=53 time=61.898 ms
64 bytes from 64.185.233.11: icmp_seq=1 ttl=53 time=61.143 ms
64 bytes from 64.185.233.11: icmp_seq=2 ttl=53 time=63.142 ms
64 bytes from 64.185.233.11: icmp_seq=3 ttl=53 time=62.603 ms

here we can see that ttl is 53, what can we infer the number of hopes?
yes its is 11

we can prove by tracing the route: use traceroute(linux) or tracert(windows):

** ❯ traceroute ipify.org**

traceroute to ipify.org (64.185.233.11), 64 hops max, 52 byte packets
 1  192.168.3.1 (192.168.3.1)  18.486 ms  7.194 ms  5.070 ms
 2  xxx.xxx.xxx.xxx.inf.spectrum.com (xxx.xxx.xxx.xxx)  31.538 ms  13.746 ms  41.037 ms
 3  lag-61.kplehikp01h.netops.charter.com (xxx.xxx.xxx.xxx)  127.569 ms  164.540 ms  40.296 ms
 4  lag-24.milnhixd01r.netops.charter.com (xxx.xxx.xxx.xxx)  308.782 ms  35.601 ms  24.275 ms
 5  lag-31.lsancarc01r.netops.charter.com (xxx.xxx.xxx.xxx)  61.427 ms  98.471 ms  78.682 ms
 6  lag-36.lsancarc0yw-bcr00.netops.charter.com (66.109.6.92)  110.667 ms  77.040 ms
    lag-16.lsancarc0yw-bcr00.netops.charter.com (66.109.6.102)  109.486 ms
 7  lag-21.tustca4200w-bcr00.netops.charter.com (107.14.19.36)  109.598 ms  155.886 ms  118.145 ms
 8  ae-11.edge1.tustin1.level3.net (4.68.111.101)  78.170 ms  202.986 ms  87.786 ms
 9  * * *
10  4.30.194.194 (4.30.194.194)  130.599 ms  89.737 ms  99.064 ms
11  100-42-215-135.static.webnx.com (100.42.215.135)  162.592 ms  65.422 ms  76.706 ms
12  64-185-233-11.static.webnx.com (64.185.233.11)  70.952 ms  106.992 ms  72.043 ms
 ~

it proves there are 11 hops. the 1st is your workstation and the 12th one is the server for ipify.org