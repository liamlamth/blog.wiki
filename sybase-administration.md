* login
  <pre>
  isql -U<u>sa_name</u> -P<u>password</u> -S<u>master_db_name</u> -w999
  </pre>
* shutdown: <code>shutdown <u>sid</u> with nowait</code>
* check session: <code>sp_who</code>
* kill session (check with <code>sp_who</code>): <code>kill <u>spid#</u></code>