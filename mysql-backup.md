#### backup
* backup
  <pre>
  mysqldump -u <u>root</u> -p<u>root</u> <u>db_name</u> > <u>db_name_backup</u>.sql
  
  --ignore-table=db_name.tablename
  </pre>
* zip (1.62G -> 133M)

#### restore
* create a database <u>db_name2</u>
* restore
  <pre>
  mysql -u <u>root</u> -p<u>root</u> <u>db_name2</u> < <u>db_name_backup</u>.sql
  </pre>