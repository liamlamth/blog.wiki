<pre>
nohup isql -U<u>sa_name</u> -P<u>password</u> -S<u>master_db_name</u> -w9999 -o <u>/tmp/clone.log</u> << EOF &
use master
go
load database <u>target_db_name</u> from "compress::/backup/<u>target_db_name.dump1</u>"
stripe on "compress::/backup/<u>target_db_name.dump2</u>"
stripe on "compress::/backup/<u>target_db_name.dump3</u>"
stripe on "compress::/backup/<u>target_db_name.dump4</u>"
stripe on "compress::/backup/<u>target_db_name.dump5</u>"
go
online database <u>target_db_name</u>
go
EOF
</pre>