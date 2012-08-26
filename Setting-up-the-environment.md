These instructions assume a RedHat-like enviornment.  These were tested on CentOS 6.3

## Build enviornment
<pre>
sudo yum groupinstall "Development Tools"
</pre>

## PostgreSQL
<pre>
cd /opt
sudo wget http://yum.postgresql.org/9.2/redhat/rhel-6-x86_64/pgdg-centos92-9.2-5.noarch.rpm
sudo rpm -ivh pgdg-centos92-9.2-5.noarch.rpm
sudo yum install postgresql92-server
</pre>

## Redis
<pre>
sudo yum install tcl
cd /opt
sudo wget http://redis.googlecode.com/files/redis-2.4.16.tar.gz
sudo tar xvf redis-2.4.16.tar.gz
cd redis-2.4.16
sudo make
sudo make test
sudo make install
</pre>

## Node
<pre>
sudo wget http://nodejs.org/dist/v0.8.8/node-v0.8.8.tar.gz
sudo tar xvf node-v0.8.8.tar.gz 
cd node-v0.8.8
sudo ./configure 
sudo make 
sudo make test
sudo make install
</pre>

## Rbuy
<pre>
cd
curl -L https://get.rvm.io | bash -s stable --ruby
source /home/user/.rvm/scripts/rvm
</pre>

## Nginx
<pre>
cd /opt
sudo wget http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm
sudo rpm -ivh nginx-release-centos-6-0.el6.ngx.noarch.rpm 
sudo yum install nginx
</pre>

## EPEL repository
<pre>
cd /opt 
sudo wget http://mirror.itc.virginia.edu/fedora-epel/6/i386/epel-release-6-7.noarch.rpm
sudo yum install epel-release-6-7.noarch.rpm
sudo yum update
</pre>

## Exim
<pre>
cd /opt
sudo yum install exim
sudo service postfix stop
sudo chkconfig postfix off
sudo alternatives --config mta
sudo chkconfig exim on
sudo service exim start
</pre>

## The app
You'll probably want to [install the application](Installing-the-application).