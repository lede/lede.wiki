###Server Details
* Hostname: apollo01 
* IP Address: 50.56.87.135
* Username: \<firstname\> 
* Initial password: <username>dbpass

###Stack
* CentOS 6.3
* PostgreSQL 9.1
* Redis 2.4
* Node 0.8.8
* Nginx 1.2.3

####Spec
<pre>
[jon@apollo01 ~]$ grep MHz /proc/cpuinfo && free -m && df -h
cpu MHz         : 2200.088
cpu MHz         : 2200.088
cpu MHz         : 2200.088
cpu MHz         : 2200.088
             total       used       free     shared    buffers     cached
Mem:           992        815        176          0         66        631
-/+ buffers/cache:        117        875
Swap:         2047          0       2047
Filesystem            Size  Used Avail Use% Mounted on
/dev/xvda1             38G  1.5G   35G   4% /
tmpfs                 497M     0  497M   0% /dev/shm
</pre>


###Development Databases
Each user has been assigned a dedicated database on apollo01. 

    database: dev_<username> 
    password: <username>dbpass

##Production Database
Database configuration files reside in `/var/lib/pgsql/9.1/data/`

## Hosting
* Provider: Rackspace
* Account
  * username: jhayden211
  * password: RackspaceHangover123!