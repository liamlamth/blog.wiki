<pre>
[root@myserver ~]# vi /etc/rc.d/rc.local
   touch /var/lock/subsys/local
   
   sleep 60
   mount -t nfs  192.168.1.100:/dest/path/folder /local/path/folder/
</pre>