## White-list for all pools accept by the community.  


| 1 | IP | Owner | Purpose | Frontend/stats | Pool CFG |
|:-:|:-|:-:|:-:|:-| :-|
|2|192.99.147.126:16775|Kbs1|Pool|http://ca1.xdag.org||
|3|136.243.55.153:16775|Kbs1|Explorer|http://explorer.xdag.io|
|4|136.243.55.153:17775|Kbs1|Pool|http://xdagpool.com|
|5|192.99.147.126:17775|Kbs1|Pool|http://ca2.xdag.org||
|6|195.201.168.17:17775|Kbs1|Pool|https://xdagpool.com/|
|7|195.201.168.17:16775|Kbs1|Explorer|https://explorer.xdag.io/|
|8|142.44.143.234:888|RamsesIII|Pool|http://xdag.pool.ga/|
|9|139.99.124.100:13655 |Edward|Explorer|http://xdagscan.com/|
|10|139.99.120.77:13655|Edward|Pool|http://139.99.120.77/stats.txt|
|11|95.216.36.234:16775|Sofar|Pool|http://xdag.org|
|12|175.155.35.5:19999|ncgege|Pool|http://xdag.xdpool.com/stats.txt|
|13|124.161.87.210:13655|ncgege|Pool|http://stats2.xdpool.com/stats/stats.txt|
|14|83.219.150.219:16775|devalex|Pool|http://xd.frostypool.com/stats.txt|2100:1600:2100:1:0:0:0|
|15|139.99.124.162:16775|devalex|Pool|http://xdag.coolmine.top/|
|16|151.80.36.21:13655|Wiki|Pool|http://67.229.161.178:8889/stats.txt|
|17|
|18|
|19|
|20|
|21|
|22|
|23|
|24|
|25|
|26|
|27|103.206.123.139:1654|Franck2018|Pool|||
|28|92.223.67.30:13655|WaterBro|Pool|92.223.67.30/stats.txt||
|29|139.99.124.23:13655|Laywon|Pool|http://139.99.124.23/stats.txt|8192:8192:512:0.00:10.00:5.00:1.00|
|30|88.99.213.241:16775|AnotherMe|Pool|http://88.99.213.241/stats.txt|20000:1:0:0:4096:1|
|31|5.189.132.84:16775|Nobody|Pool|http://bmwpool.com/|20000:8192:8192:1:4:8:1|
|32|217.182.192.140:13655|amwsffgu|Pool|http://xdagpooler.org/|20000:8192:8192:1:0:0:2|
|33|144.217.73.135:13655|Water Bro|Pool|http://139.99.120.77/stats.txt|
|34|109.196.45.218:3355|AnotherYou|Pool |http://corpopool.com/|
|35|172.105.216.53:3356|Khaak|Pool|http://172.105.216.53/|4096:1.00:6.00:8.00:1024:2.00|
|36|144.202.120.160:13655|Gavin|Explorer|http://explorer.xdag.kim/|4096:1:1:1:250:1|
|37|54.39.28.77:13654|James-Lu|Pool|http://xdagcn.com|
|38|61.164.253.178:13655|Carfield|Pool|http://xdag.in:8080/|
|39|148.251.189.108:13655|Laywon|Pool|http://148.251.189.108/stats.txt|4096:0.00:0.00:0.00:10240:0.00|
|40|47.104.147.94:13655|Cbeat|Pool|http://47.104.147.94/stats.txt|4096:1:1:1:250:1|
|41|119.28.37.154:16775|w e|Pool|http://119.28.37.154/status|8192:2000:1000:2.00:0.00:0.00:1.00|
|42|52.71.124.24:18888|BravoJason|Pool|http://52.71.124.24/stats.txt|20000:400:400:0.5:1:1:1|
|43|188.214.130.18:16775|Foodtrust|Pool|http://xdagme.com/|
|44|124.160.119.90:13655|Huopool|Pool|http://xdag.huopool.com|8192:2000:450:1:1:1:1|
|45|47.100.202.206:56600|Hellotony|Pool|http://47.100.202.206/|30000:1:1:1:5000:1|


***

### POOL OWNERS' AGREEMENT

Due to the recent events the following recommendations and decisions have been made by the community and developer team.  

Only use pools listed in the whitelist. Even though it’s very restraining in its current state, using only approved pools is vital for the health of the network. For now, every submission regarding whitelist addition will be audited, and only one pool will be added to whitelist per week. This will continue until the network is fully stable. The following requirements have to be fulfilled in order to apply for a pool:  

1. **No private pools**  
1. **A public frontend would be appreciated. If you don’t want to add one, please provide at least:**  
   1. **Pool `state` must be exposed in real time (maximum interval time: one minute) by HTTP.**  
   1. **Pool `stats` must be exposed in real time (maximum interval time: one minute) by HTTP.**  
   1. **Pool `net conn` must be exposed in real time (maximum interval time: one minute) by HTTP.**  
1. **Server time zone must be set to UTC time zone.**  
1. **Must use ntpdate to synchronize time.**  
1. **Must use root or unlimited user (max open files limit set to more then 4096) to start pool process.**  
1. **Do not try to change the hardcode of max miners.**  
1. **Server configuration with 8-core CPU, 32G RAM, SSD raid0/raid10 and above.**  
1. **1Gbit/s Internet Speed and above.**  
1. **Do not block other pools to synchronize.**  
1. **The contact person of a pool must be added to the Discord poolowner group.**  

Regarding whitelist additions, please send your requests to: pool@xdag.io. No other ways will be accepted for now.

In your email request, please include this list and fill out everything.

1. Pool node IP and port:  
1. Pool configuration:  
   1. Pool config:  
   1. NTP config:  
   1. Timezone config:  
3. Pool hardware configuration:  
   1. CPU:  
   1. RAM:  
   1. Disk:  
   1. Internet bandwidth:  
4. Pool frontend:  
   1. `state` through HTTP:  
   1. `stats` through HTTP:  
   1. `net conn` through HTTP:  
   1. Pool frontend link (optional):  
5. Pool owner: (Discord username is better for communication.)  

You will receive an invitation to join Discord from pool@xdag.io.  

***

**Example of a properly filled out request** (XDAG v0.2.3):

1. Pool node IP and port: 52.69.99.30:13655
2. Pool configuration:
   1. Pool config: 52.69.99.30:13654:8192:1024:1024:1:10:5:1
   1. NTP config: sudo ntpd -s pool.ntp.org
   1. Timezone config:  
   $timedatectl  
   Local time: Tue 2018-06-05 18:00:05 UTC  
   Universal time: Tue 2018-06-05 18:00:05 UTC  
   RTC time: Sun 2018-05-27 14:02:59  
   Time zone: Etc/UTC (UTC, +0000)  
   Network time on: yes  
   NTP synchronized: yes  
   RTC in local TZ: no  
3. Pool hardware configuration:  
   1. CPU: Intel(R) Xeon(R) Platinum 8175M CPU @ 2.50GHz 16 Cores
   1. RAM: 64GB 
   1. Disk: 100GB + 300GB + 100GB SSD
   1. Internet bandwidth: 10Gbps
4. Pool frontend:  
   1. state through HTTP: http://pool.xdag.us/state.txt
   1. stats through HTTP: http://pool.xdag.us/stats.txt
   1. net conn through HTTP: http://pool.xdag.us/netconn.txt
   1. Pool frontend link (optional): http://pool.xdag.us/index.html
5. Pool owner: Frozen (Discord: frozen#0085)

***

### Tips:  
* Please use UTC time and sync time on pool server with the nearest source from http://www.pool.ntp.org/  
`ntpupdate -s servername`  

* Please use `cat /proc/cpuinfo` to get CPU info.  

* Please use `cat /proc/meminfo` to get RAM info.  

* Please modify `/etc/security/limits.conf` to set open file limit.  
  Example:  
`* soft nofile 65536`  
`* hard nofile 65536`  

* Please use `ulimit -a` to get max open file info.  

* Please use `timedatectl` get to timezone info.  

* `state` is xdag command, export this information at least once per minute.  
`echo -e "state\nexit\n" | ./xdag -i > state.txt`  

* `stats` is xdag command, export this information at least once per minute.  
`echo -e "stats\nexit\n" | ./xdag -i > stats.txt`  

* `net conn` is xdag command, export this information at least once per minute.  
`echo -e "net conn\nexit\n" | ./xdag -i > netconn.txt`  

* The public HTTP access links should be like below and updated at least once per minute:   
http://pool.xdag.us/state.txt  
http://pool.xdag.us/stats.txt  
http://pool.xdag.us/netconn.txt  

* Please set your firewall or iptable correctly for other pools to connect.  

---
Maintainer:  [Frozen](https://github.com/xrdavies)