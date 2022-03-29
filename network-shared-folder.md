<pre>
[root@server_being_mounted ~ ] yum install nfs-utils
[root@server_being_mounted ~ ] systemctl status rpcbind                          ### if not started, then start and enable
[root@server_being_mounted ~ ] systemctl enable --now nfs-server
[root@server_being_mounted ~ ] vi /etc/exports
    <i>/destfolder 192.168.1.100(rw,sync)</i>                                    ### 192.168.1.100 is the server_to_mount
[root@server_being_mounted ~ ] exportfs -ra
[root@server_being_mounted ~ ] exportfs -v

[root@server_to_mount ~ ] mount -t nfs 192.168.1.101:/destfoler /sourcefolder    ### 192.168.1.101 is the server_being_mounted
</pre>