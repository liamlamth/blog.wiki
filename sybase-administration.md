* login
  <pre>
  isql -U<u>sa_name</u> -P<u>password</u> -S<u>master_db_name</u>
  use master
  go
  </pre>
* shutdown: <code>shutdown <u>sid</u> with nowait</code>
* check session: <code>sp_who</code>
* kill session: <code>kill <u>spid#</u></code>