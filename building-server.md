#### iDrac update
* reference to server support page (e.g. R740XD support)
* firmware
* bios

#### history
<pre>
[root@myserver ~] vi /etc/profile
  <i>HISTSIZE=6000
  HISTTIMEFORMAT="%F %T> "</i>
</pre>

#### bonding setup
<details>
<summary>balance-rr</summary>
* all adapters should go to the same switch
<pre>
[root@myserver ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.option "mode=balance-rr,miimon=100"
[root@myserver ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.100/24</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.dns-search '<u>my.local</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.method manual
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname eno1 master bond0
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname eno2 master bond0
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port3 ifname eno3 master bond0
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port4 ifname eno4 master bond0

[root@myserver ~] nmcli connection up bond0
[root@myserver ~] nmcli con up bond0-port1
[root@myserver ~] nmcli con up bond0-port2
[root@myserver ~] nmcli con up bond0-port3
[root@myserver ~] nmcli con up bond0-port4
[root@myserver ~] nmcli connection
</pre>
</details>
<details>
<summary>active-backup</summary>
* all adapters should go to the same switch
<pre>
[root@myserver ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.option "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=eno1,primary_reselect=better"
[root@myserver ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.100/24</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.dns-search '<u>my.local</u>'
[root@myserver ~] nmcli connection modify bond0 ipv4.method manual
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname eno1 master bond0
[root@myserver ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname eno3 master bond0

[root@myserver ~] nmcli connection up bond0
[root@myserver ~] nmcli con up bond0-port1
[root@myserver ~] nmcli con up bond0-port2
[root@myserver ~] nmcli connection
</pre>
</details>

<pre>
[root@myserver ~] vi /etc/hostname
</pre>
#### repository setup
* auto update from repo server
<pre>
[root@myserver ~] vi /etc/yum.repos.d/<u>mynew.repo</u>
    <i>[rhel-8-for-x86_64-baseos-rpms]
    name = Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
    baseurl = <u>http://192.168.1.50/rhel8/rhel-8-for-x86_64-baseos-rpms/</u>
    enabled = 1
    gpgcheck = 1
    gpgkey = <u>file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release</u>
    metadata_expire = 86400
    enabled_metadata = 1

    [rhel-8-for-x86_64-appstream-rpms]
    name = Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
    baseurl = <u>http://192.168.1.50/rhel8/rhel-8-for-x86_64-appstream-rpms/</u>
    enabled = 1
    gpgcheck = 1
    gpgkey = <u>file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release</u>
    metadata_expire = 86400
    enabled_metadata = 1

    [epel]
    name = Extra Packages for Enterprise Linux $releasever - $basearch
    baseurl = <u>http://192.168.1.50/epel8/epel/</u>
    enabled = 1
    gpgcheck = 1
    gpgkey = <u>http://192.168.1.50/epel8/RPM-GPG-KEY-EPEL-8</u>
    metadata_expire = 86400
    enabled_metadata = 1

    [zabbix52]
    name = Zabbix Packages for Enterprise Linux $releasever - $basearch
    baseurl = <u>http://192.168.1.50/zabbix52/zabbix52/</u>
    enabled = 1
    gpgcheck = 1
    gpgkey = <u>http://192.168.1.50/zabbix52/zabbix-official-repo.key</u>
    metadata_expire = 86400
    enabled_metadata = 1</i>
[root@myserver ~] yum update
[root@myserver ~] dnf install dnf-automatic
[root@myserver ~] vi /etc/dnf/automatic.conf
    <i>upgrade_type = security
    random_sleep = 30
    apply_updates = yes
    emit_via = motd</i>
[root@myserver ~] systemctl start dnf-automatic
[root@myserver ~] systemctl start dnf-automatic.timer
[root@myserver ~] systemctl enable dnf-automatic.timer
</pre>

#### clock sync
<pre>
[root@myserver ~] vi /etc/chrony.conf
    <i>server <u>192.168.0.11</u> iburst
    server <u>192.168.0.12</u> iburst</i>
[root@myserver ~] systemctl restart chronyd
</pre>

#### smtp server
<pre>
[root@myserver ~] yum install postfix
[root@myserver ~] vi /etc/postfix/main.cf
    <i>relayhost = <u>clocksync.myserver.local</u></i>
[root@myserver ~] systemctl restart postfix
[root@myserver ~] systemctl restart chronyd
[root@myserver ~] systemctl enable postfix
</pre>

#### zabbix server
<pre>
[root@myserver ~] yum install zabbix-agent zabbix-get zabbix-sender
[root@myserver ~] vi /etc/zabbix/zabbix_agentd.conf
    <i>Server=192.168.1.51
    ServerActive=192.168.1.51
    Hostname=myserver.local</i>
[root@myserver ~] systemctl start zabbix-agent
[root@myserver ~] systemctl enable zabbix-agent
[root@myserver ~] systemctl stop firewalld
[root@myserver ~] systemctl disable firewalld
</pre>

#### xwindows setup
* putty >> enable x11 forwarding: checked
* putty >> xdisplay location: 0.0
* pc used to remote server >> C:\Program Files (x86)\Xming\X0.hosts:  add second line 
  <pre>192.168.1.100                                                                                     ### 192.168.1.100 = server</pre>
<pre>
[root@myserver ~] xhost +192.168.1.10                                                                 ### 192.168.1.10 = PC used to remote server
[root@myserver ~] export DISPLAY=192.168.1.10:0.0;
</pre>

#### oracle
<pre>
[root@myserver ~] yum install pre-installation
[root@myserver ~] passwd oracle
[root@myserver ~] vi /etc/selinux/config  
    <i>SELINUX=permissive</i>
* disable transparent huge pages and reboot
[root@myserver ~] mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1  
[root@myserver ~] mkdir -p /u02/oradata  
[root@myserver ~] chown -R oracle:oinstall /u01 /u02  
[root@myserver ~] chmod -R 775 /u01 /u02  
* unzip installation file to $ORACLE_HOME
[root@myserver ~] export CV_ASSUME_DISTID=OEL7.8                                                       ### avoid error: java.lang.nullpointerexception
[root@myserver ~] ./runInstaller                                                                       ### privilege setting: choose "dba" for all role
[root@myserver ~] netca                                                                                ### (optional) when listener is not installed
</pre>

#### credential prompt
* os
  <pre>
  [oracle@myserver ~] vi ~/.bash_profile
    <i>export PATH=$PATH:$HOME/.local/bin:$HOME/bin:/usr/local/bin
    ORACLE_SID=TWCDB; export ORACLE_SID
    ORACLE_PDB_SID=PTWPD;
    ORAENV_ASK=NO; export ORAENV_ASK

    . oraenv

    PATH=$PATH:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch export PATH
    PS1='${ORACLE_PDB_SID}@${HOSTNAME%} ${PWD} $ '</i>
  </pre>
* sqlplus
  <details>
  <summary>do not customize prompt, when there is connection issue (e.g. listener not working), the display output will be abnormal and lead to misjudgment (e.g. sqlplus seems to be hanging)</summary>
  <pre>
  [oracle@myserver ~] vi $ORACLE_HOME/sqlplus/admin/glogin.sql
    <i>define _editor=vi

    set serveroutput on size 1000000

    set trimspool on
    set long 5000
    set linesize 237
    set pagesize 9999

    column global_name new_value gname
    set termout off
    select lower(user) || '@' || replace(lower(global_name),'.gpch.local') global_name from global_name;
    set sqlprompt '&gname> '
    set termout on</i>
  </pre>
  </details>