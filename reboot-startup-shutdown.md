### reboot rac
* do the entire step below on each node, service can keep alived
* in case the server failed to startup somehow, a standby worker who can quickly get to server coud do the manual work
<pre>
[root@myserver ~]# systemctl disable lighthouse                        #if your server has self-destruction machanism to prevent physical burglary
[root@myserver ~]# systemctl stop crond                                #if your server has many jobs to access db; auto-startup service
[root@myserver ~]# crsctl stop crs
[root@myserver ~]# reboot now                                          #my server takes 5~10 mins to reboot
[root@myserver ~]# crsctl stat res -t                                  #my server takes 1~2 mins to startup, check in another node
[root@myserver ~]# systemctl enable lighthouse
</pre>

possible missing customized serivce, check before issue (ps -ef | grep)
<pre>
[root@myserver ~]# nohup /operation/bin/stat_trigger_log.ksh MYDB &    #db stat collector
[root@myserver ~]# su -l case_importer                                 #external importer
[case_importer@myserver ~]# start.sh
</pre>
123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890