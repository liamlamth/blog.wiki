* configuration file: 
  <pre>
  /etc/my.cnf
  /etc/my.cnf.d/
  </pre>
* move bin folder
  <pre>
  /etc/my.cnf.d/client.cnf > [client] > socket
  /etc/my.cnf.d/mysql-server.cnf > [mysqld] > datadir
  /etc/my.cnf.d/mysql-server.cnf > [mysqld] > socket
  </pre>  
  * if moving mysql to a individual lvm, consider to build lvm to original location: <code>/var/lib/mysql</lib>, no modification is needed in config file
  * use <code>systemctl start/stop mysqld</code>, do not use <code>mysql shutdown</code>,  
    otherwise misconfiguration may easily lead to process hang issue, such as <code>systemctl start/stop mysqld</code>, <code>yum remove mysql-server mysql</code>