<details>
  <summary>ORA-01017: invalid username/password; logon denied</summary>

<pre>
[oracle@myserver ~]# vi $ORACLE_HOME/network/admin/sqlnet.ora
<i>NAMES.DIRECTORY_PATH= (TNSNAMES, EZCONNECT)</i>
<i>SQLNET.ALLOWED_LOGON_VERSION_SERVER = 8</i>

[oracle@myserver ~]# lsnrctl reload
[oracle@myserver ~]# sqlplus / as sysdba
SQL> alter user <u>USERNAME</u> identified by <u>PASSWORD</u>;
</pre>
</details>

<details>
<summary>ORA-12535: TNS:operation timed out</summary>

<pre>
[root@myserver ~]# systemctl stop firewalld                                                               ###in db server
[root@myserver ~]# systemctl disable firewalld
</pre>
</details>

<details>
  <summary>ORA-27504: IPC error creating OSD context</summary>

<pre>
ORA-00603: ORACLE server session terminated by fatal error
ORA-27504: IPC error creating OSD context
ORA-27300: OS system dependent operation:sendmsg failed with status: 105
ORA-27301: OS failure message: No buffer space available
ORA-27302: failure occurred at: sskgxpsnd2
</pre>
<pre>
[root@myserver ~]# ifconfig lo                                                                            ###check mtu
[root@myserver ~]# ifconfig lo mtu 16436                                                                  ###short change until restart: lower to 16436 (static)
or [root@myserver ~]# vi /etc/sysconfig/network-scripts/ifcfg-lo                                          ###permanent change
   <i>MTU=16436</i>
   [root@myserver ~]# systemctl restart network.service                                                   ###if not exist, may be NetworkManager.service

[root@myserver ~]# total=$(awk '/MemTotal:(.*)/{print $2 }' /proc/meminfo)
[root@myserver ~]# numa_count=$(lscpu | awk '/^NUMA node\(s\)(.*)/{print $3 }')
[root@myserver ~]# min_free_kb=$(expr $total / 250 \* $numa_count) # this is the <VALUE>
[root@myserver ~]# echo "vm.min_free_kbytes=$min_free_kb" > /etc/sysctl.d/99-vm_min_free_kbytes.conf

[root@myserver ~]# sysctl --system                                                                        ###reload, not affect existing connection
[root@myserver ~]# sysctl vm.min_free_kbytes                                                              ###verify
</pre>
</details>