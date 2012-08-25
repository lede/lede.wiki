###Server Details
    Hosting Service: Rackspace
    Hostname: apollo01 
    IP address: 50.56.87.135
    User Name: <firstname> 
    Initial password: <username>dbpass
<pre>
specs:
  [jon@apollo01 ~]$ grep MHz /proc/cpuinfo && free -m
  cpu MHz         : 2200.088 
  cpu MHz         : 2200.088
  cpu MHz         : 2200.088
  cpu MHz         : 2200.088
               total       used       free     shared    buffers     cached
  Mem:           992        762        229          0         64        581
  -/+ buffers/cache:        117        875
  Swap:         2047          0       2047
  [jon@apollo01 ~]$ grep MHz /proc/cpuinfo && free -m && df -h
  cpu MHz         : 2200.088
  cpu MHz         : 2200.088
  cpu MHz         : 2200.088 
  cpu MHz         : 2200.088
               total       used       free     shared    buffers     cached
  Mem:           992        762        229          0         64        581
  -/+ buffers/cache:        117        875
  Swap:         2047          0       2047
  Filesystem            Size  Used Avail Use% Mounted on
  /dev/xvda1             38G  1.4G   35G   4% /
  tmpfs                 497M     0  497M   0% /dev/shm
</pre>


###Development Databases
Each user has been assigned a dedicated database on apollo01. 

    database: dev_<username> 
    password: <username>dbpass

##Production Database
