### ORA-01017: invalid username/password; logon denied
<table>
<tr>
<td> error code </td> <td> solution</td>
</tr>
<tr>
<td> 200 </td>
<td>

^ Extra blank line above!
```json
json
{
    "id": 10,
    "username": "alanpartridge",
    "email": "alan@alan.com",
    "password_hash": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.CPCWCZsyqqa8./whhfzBZydX7yvahHS",
    "password_salt": "$2a$10$uhUIUmVWVnrBWx9rrDWhS.",
    "created_at": "2015-02-14T20:45:26.433Z",
    "updated_at": "2015-02-14T20:45:26.540Z"
}
```
V Extra blank line below!

</td>
</tr>
<tr>
<td> 400 </td>
<td>

**Markdown** _here_. (Blank lines needed before and after!)

</td>
</tr>
</table>
```
CMPD@rhelpc.gpch.local ~ $ vi $ORACLE_HOME/network/admin/sqlnet.ora
         NAMES.DIRECTORY_PATH= (TNSNAMES, EZCONNECT)
         SQLNET.ALLOWED_LOGON_VERSION_SERVER = 8
CMPD@rhelpc.gpch.local ~ $ lsnrctl reload
CMPD@rhelpc.gpch.local ~ $ sqlplus / as sysdba
SQL> alter user camsdba identified by ucer9701;
```
====ORA-12535: TNS:operation timed out ====
<pre>
[root@rhelpc ~]#  systemctl stop firewalld   #in db server
[root@rhelpc ~]#  systemctl disable firewalld
</pre>
====ORA-27504: IPC error creating OSD context====
<pre>
ORA-00603: ORACLE server session terminated by fatal error
ORA-27504: IPC error creating OSD context
ORA-27300: OS system dependent operation:sendmsg failed with status: 105
ORA-27301: OS failure message: No buffer space available
ORA-27302: failure occurred at: sskgxpsnd2 .
</pre>
<pre>
[root@shlx13199 ~]# ifconfig lo                                                           ###check mtu
[root@shlx13199 ~]# ifconfig lo mtu 16436                                                 ###short change until restart: lower to 16436 (static)
or [root@shlx13199 ~]# vi /etc/sysconfig/network-scripts/ifcfg-lo                         ###permanent change >> add or amend:MTU=16436
   [root@shlx13199 ~]# systemctl restart network.service                                  ###if not exist, may be NetworkManager.service (haven't tried yet)

[root@shlx13199 ~]# total=$(awk '/MemTotal:(.*)/{print $2 }' /proc/meminfo)               ###can add script to do this
[root@shlx13199 ~]# numa_count=$(lscpu | awk '/^NUMA node\(s\)(.*)/{print $3 }')
[root@shlx13199 ~]# min_free_kb=$(expr $total / 250 \* $numa_count) # this is the <VALUE>
[root@shlx13199 ~]# echo "vm.min_free_kbytes=$min_free_kb" > /etc/sysctl.d/99-vm_min_free_kbytes.conf

[root@shlx13199 ~]# sysctl --system                                                       ###reload, not affect existing connection
[root@shlx13199 ~]# sysctl vm.min_free_kbytes                                             ###verify
</pre>
