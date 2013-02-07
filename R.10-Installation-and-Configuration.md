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

### 2. Install PostgreSQL
    `rpm -Uvh http://yum.postgresql.org/9.1/redhat/rhel-6-i386/pgdg-centos91-9.1-4.noarch.rpm`
    `yum install postgresql91 postgresql91-server postgresql91-contrib`
    `mv /etc/init.d/postgresql-9.1 /etc/init.d/postgresql   # rename this to avoid future pain`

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
### 6. Finalize setting up the packages
    `chkconfig httpd on
    chkconfig postgresql on
    chkconfig tomcat6 on`