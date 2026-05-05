### 第一次
~~~txt
t3.medium-1: 172.31.74.86
t3.medium-2: 172.31.20.198
m5.large-1: 172.31.44.110
m5.large-2: 172.31.38.37
c5n.large-1: 172.31.2.60
c5n.large-2: 172.31.13.32


Q1 Data tmp :

t3-t3: 
RTT : min/avg/max/mdev = 0.473/0.528/0.907/0.126 ms
TCP b/w：4880 Mbps

m5-m5:
RTT min/avg/max/mdev = 0.163/0.230/0.782/0.183 ms
TCP b/w: 4960 Mbps

c5n - c5n
rtt min/avg/max/mdev = 0.142/0.188/0.478/0.097 ms
TCP b/w : 4970 Mbps

t3-c5n：
rtt min/avg/max/mdev = 0.284/0.339/0.606/0.090 ms
TCP b/w ： 4940 Mbps

m5-c5n
rtt min/avg/max/mdev = 0.666/0.721/1.148/0.142 ms
TCP b/w：4960 Mbps

m5-t3
rtt min/avg/max/mdev = 0.633/0.705/1.251/0.182 ms
TCP b/w 4900 Mbps


c5-NV1: 172.31.34.55 
c5-NV2: 172.31.41.209 公有 13.220.226.243
c5-Or1: 172.31.21.113 公有 54.218.79.145
Q2 Data tmp

NV-Nv:
RTT： min/avg/max/mdev = 0.166/0.222/0.681/0.152 ms
TCP b/w 4970 Mbps

NV- OR
注意跨区要使用公有 IP
RTT： min/avg/max/mdev = 58.557/58.573/58.612/0.013 ms
TCP b/w: 518 mbps
~~~

### 第二次
第一次出现神秘问题之后 reset 了,主要是记录那个OR-OR的数据
~~~txt
c5-NV1: 172.31.36.11 公有 54.224.27.200
c5-NV2: 172.31.37.142 公有 13.220.216.88
c5-OR1: 172.31.31.108 公有 34.210.55.55
c5-OR2:172.31.20.80 公有 16.147.39.73

OR - OR
RTT: min/avg/max/mdev = 0.104/0.203/0.645/0.149 ms
TCP b/w 9530 Mbps
~~~