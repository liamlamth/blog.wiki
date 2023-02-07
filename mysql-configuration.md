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