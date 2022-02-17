* client server
  <pre>
  [root@clientserver~]# vi /etc/rsyslog.conf
     <i>*.*   @192.168.13.215                         ### udp  </i>
     <i>*.*   @@192.168.13.215                        ### tcp  </i>
  [root@clientserver~]# systemctl restart rsyslog
  [root@clientserver~]# systemctl status rsyslog
  [root@clientserver~]# logger "greeting test from client server"
  </pre>