### rac
#### reboot database instance
* do the entire step below on each node with no service down time
<pre>
[root@myserver ~]# srvctl stop instance -db <u>DB_NAME</u> -instance <u>INST_NAME</u> -stopoption immediate
[root@myserver ~]# srvctl start instance -db <u>DB_NAME</u> -instance <u>INST_NAME</u>
</pre>
#### reboot server and cluster
* inform users/superiors in business hour  
even idrac is installed. in case the server failed to startup somehow, a standby worker who can quickly get to server could do the manual work.
* do the entire step below on each node with no service down time
<pre>
[root@myserver ~]# systemctl disable lighthouse                                   #if your server has self-destruction machanism to prevent physical burglary
[root@myserver ~]# systemctl stop crond                                           #if your server has many jobs to access db; auto-startup service
[root@myserver ~]# crsctl stop crs
[root@myserver ~]# reboot now                                                     #my server takes 5~10 mins to reboot
[root@myserver ~]# crsctl stat res -t                                             #my server takes 1~2 mins to startup, check in another node
[root@myserver ~]# systemctl enable lighthouse
</pre>

possible missing customized serivce, check before issued (ps -ef | grep)
<pre>
[oracle@myserver ~]# /u01/ords/start.sh                                           #if apex/api is used
[root@myserver ~]# nohup /operation/bin/pl_process_stat_trigger_log.ksh MYDB &    #always-on sql update
[case_importer@myserver ~]# start.sh                                              #always-on job in other user
</pre>

#### reboot database instance
