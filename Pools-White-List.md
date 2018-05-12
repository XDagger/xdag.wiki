## White-list for all pools accept by community.  


| 1 | IP | Owner | Purpose | Frontend/stats |
|:-:|:-:|:-:|:-:|:-|
| 2 | 24.234.35.55:31333 | True | Explorer | - |
| 3 | 45.76.37.252:13654 | Gribbly | Pool | https://eu.xdag.signal2noi.se |
| 4 | 61.164.253.178:13655 | Carfield | Pool | - |
| 5 | 95.216.36.234:16775 | Filipo | Pool | http://xdagpool.org <br> https://www.xdagpool.org/netconn.txt |
| 6 | 109.196.45.218:3355 | AnotherYou | Pool | http://corpopool.com/ |
| 7 | 136.243.55.153:16775 | kbs1 | Block explorer | http://explorer.xdag.io |
| 8 | 136.243.55.153:17775 | kbs1 | Pool | http://xdagpool.com |
| 9 | 139.99.120.77:13655 | Edward | Pool | http://139.99.120.77/stats.txt |
| 10 | 139.99.124.23:13655 | Laywon | Pool | http://139.99.124.23/stats.txt |
| 11 | 139.99.124.100:13655| Edward | Block explorer | http://xdagscan.com/ |
| 12 | 142.44.143.234:888 | RamsesIII | Pool | http://xdag.pool.ga/ |
| 13 | 148.251.189.108:13655 | Laywon | Pool | http://148.251.189.108/stats.txt |
| 14 | 148.251.139.197:16800 | HacktionMan <br> asdSd1n23ffd | Pool | https://xdag.poolaroid.com/ |
| 15 | 172.105.216.53:3356 | Khaak | Pool | - |
| 16 | 175.155.35.5:19999 | ncgege | Pool | http://xdag.xdpool.com/stats.txt |
| 17 | 183.236.166.17:13655 | Water Bro | Pool | http://183.236.166.17:5000/stats.txt |


## How to apply for white-list  
Only use pools listed in the whitelist. Even though it’s very restraining in its current state, using only approved pools is vital for the health of the network. For now, every submission regarding whitelist addition will be audited. This will continue until the network is fully stable. The following requirements have to be fulfilled in order to apply for a pool:

* **No private pools**
* **A public frontend would be appreciated. If you don’t want to add one, please provide at least:**
* **Pool status must be exposed in real time (maximum interval time: one minute) by HTTP**
* **Pool net conn must be exposed in real time (maximum interval time: one minute) by HTTP**
* **Server time zone must be set to UTC time zone**
* **Must use ntpdate to synchronize time**
* **Must use root or unlimited user (max open files limit set to more then 4096) to start pool process**
* **Do not try to change the hardcode of max miners**
* **Server configuration with 8-core CPU, 32G RAM, SSD raid0/raid10 and above**
* **1Gbit/s Internet Speed and above**
* **The contact person of a pool must be added to the Discord poolowner group.**

Regarding whitelist additions, please send your requests to: **pool@xdag.io**. No other ways will be accepted for now.

In your email request, please include this list and fill out everything.

1. **Pool IP:**
1. **Pool Configuration:**
1. **Pool config:**
   1. **NTP config:**
   1. **Timezone config:**
1. **Pool hardware configuration:**
   1. **CPU:**
   1. **RAM:**
   1. **Disk:**
   1. **Internet bandwidth:**
1. **Pool frontend:**
   1. **Stats through HTTP:**
   1. **Net conn through HTTP:**
   1. **Pool frontedn link (optional):**
1. **Pool Owner:**

Maintainer:  [Frozen](https://github.com/xrdavies)