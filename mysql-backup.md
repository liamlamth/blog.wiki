#### backup
* backup
  <pre>
  mysqldump -u <u>root</u> -p<u>root</u> ^
  --single-transaction --quick --verbose ^ 
  --ignore-table=<u>db_name</u>.<u>tablename1</u> --ignore-table=<u>db_name</u>.<u>tablename2</u> 
  <u>db_name</u> > <u>db_name_backup</u>.sql
  </pre>
  
  single-transaction: ignore the data change after issuing backup command
  quick: directly write to disk instead of storing in memory first
* zip (1.62G -> 133M)

#### restore
* create a database <u>db_name2</u>
* restore
  <pre>
  mysql -u <u>root</u> -p<u>root</u> <u>db_name2</u> < <u>db_name_backup</u>.sql
  </pre>