This page describes the steps of installation and configuration of ANDS Online Services R.10 on Centos 6.3 x86_64.
# 1. Initial System configuration

### 1. Update YUM repositories 
Run following commands with root access:
    `yum update`

### 2. Disable SELINUX
Make sure that SELinux is disabled:
    `grep ^SELINUX= /etc/selinux/config` 
otherwise edit the config file and disable it:
    `vi /etc/selinux/config`
set `SELINUX=disabled` and restart the machine `shutdown -r now`

### 3. Install EPEL/REMI RPM
    `rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`
    `rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm`
    `yum update`
Now edit the `/etc/yum.repos.d/remi.repo` file and under the `[remi]` block set `enabled=1`.

### 4. Install JPackages
     `yum install perl`
     `rpm -Uvh http://mirrors.dotsrc.org/jpackage/6.0/generic/free/RPMS/jpackage-utils-5.0.0-7.jpp6.noarch.rpm`
     `wget -P  /etc/yum.repos.d/ http://www.jpackage.org/jpackage50.repo`
     `yum update`

# 2. Installing additional software dependencies
### 1. Apache Web Server (httpd), PHP and modules
Please note that PHP5.4 and above is not compatible with ANDS Online Services R.10.
    `yum install  httpd php-5.3.3-14\* php-pgsql-5.3.3-14\* php-mbstring-5.3.3-14\* php-xml-5.3.3-14\* php-devel-5.3.3-14\* php-pdo-5.3.3-14\* php-mysql-5.3.3-14\*`

### 2. Install PostgreSQL/MYSql
    `rpm -Uvh http://yum.postgresql.org/9.1/redhat/rhel-6-i386/pgdg-centos91-9.1-4.noarch.rpm`
    `yum install postgresql91 postgresql91-server postgresql91-contrib`
    `mv /etc/init.d/postgresql-9.1 /etc/init.d/postgresql   # rename this to avoid future pain`
    `yum install mysql mysql-server mysql-devel `

### 3. Install Java/Tomcat6
    `rpm -Uvh http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.2-2.el6.rf.x86_64.rpm`
    `yum install  tomcat6 java-1.7.0-openjdk ant ant-contrib`
    `wget -P /usr/share/tomcat6/lib/  http://jdbc.postgresql.org/download/postgresql-9.1-902.jdbc4.jar`

### 4. Install SOLR
    `cd /usr/local/`
    `wget http://apache.mirror.uber.com.au/lucene/solr/4.1.0/solr-4.1.0.tgz`
    `tar  xzf ./solr-4.1.0.tgz`
    `mv solr-4.1.0 solr41`
SOLR 4.1 is now installed in `/usr/local/solr41/`

### 5. Gearman (background task daemon)
### 6. Install Git client
     `yum install git-core`
### 7. Finalize setting up the packages
    `chkconfig httpd on
    chkconfig postgresql on
    chkconfig tomcat6 on
    chkconfig mysqld on`
# 3. Configuring the ANDS Services
###1. Configuring your firewall (iptables)

Firewall should allow public access to the following ports `80, 8080`

Example (*note:* test these rules thoroughly in your own environment before applying them)

    iptables -F INPUT
    iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    iptables -A INPUT -p icmp -j ACCEPT
    iptables -A INPUT -i lo -j ACCEPT
    iptables -I INPUT 3 -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
    iptables -I INPUT 3 -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT
    iptables -I INPUT 3 -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
    iptables -A INPUT -j REJECT --reject-with icmp-host-prohibited
    iptables -A FORWARD -j REJECT --reject-with icmp-host-prohibited
    service iptables save


*Note (Nectar Users):* Nectar also has a VM-level firewall that is configured when you launch the virtual machine. You should ensure that the applicable ports are accessible at this level too. This is configured on the Nectar Dashboard. 

### 2. Get the latest version of the ANDS Online Services:
    `cd /var/www/html/`
    `git clone -b develop  git://github.com/au-research/ANDS-Online-Services.git`
    `cp -R ANDS-Online-Services/registry/src/ ./cosi`

### 3. Setting up the database
    `service postgresql initdb en_AU.UTF-8
     service postgresql start`

     `su postgres -
      psql`

Following commands are executed from the postgres shell:

     CREATE USER webuser;
     CREATE USER dba;
     CREATE DATABASE dbs_cosi ENCODING = 'UTF8' LC_COLLATE = 'en_AU.UTF-8' LC_CTYPE = 'en_AU.UTF-8';
     ALTER DATABASE dbs_cosi OWNER TO dba;
     GRANT CONNECT, TEMPORARY ON DATABASE dbs_cosi TO webuser;
     GRANT ALL ON DATABASE dbs_cosi TO dba;

     CREATE DATABASE dbs_orca ENCODING = 'UTF8' LC_COLLATE = 'en_AU.UTF-8' LC_CTYPE = 'en_AU.UTF-8';
     ALTER DATABASE dbs_orca OWNER TO dba;
     GRANT CONNECT, TEMPORARY ON DATABASE dbs_orca TO webuser;
     GRANT ALL ON DATABASE dbs_orca TO dba;
     \q
Now import the DB files:

     psql -d dbs_cosi -f /var/www/html/ANDS-Online-Services/registry/db/release8/dbs_cosi_full.sql
     psql -d dbs_cosi -f /var/www/html/ANDS-Online-Services/registry/db/release8.1_to_8.2_incremental/dbs_cosi_r8.1_to_r8.2.sql
     psql -d dbs_cosi -f /var/www/html/ANDS-Online-Services/registry/db/release8.2_to_9_incremental/dbs_cosi_r8.2_to_r9.sql

     exit
