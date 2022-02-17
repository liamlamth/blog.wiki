* client server
  <pre>
  [root@clientserver~]# vi /etc/rsyslog.conf
     <u>*.*   @192.168.13.215                         ### udp  </u>
     <u>*.*   @@192.168.13.215                        ### tcp  </u>
  [root@clientserver~]# systemctl restart rsyslog
  [root@clientserver~]# systemctl status rsyslog
  [root@clientserver~]# logger "greeting test from client server"
  </pre>