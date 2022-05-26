### AWR report
<pre>
sql> @$ORACLE_HOME/rdbms/admin/awrrpt
</pre>

### dba_hist_snapshot
<pre>
select sql_id, module, executions_total, executions_delta, elapsed_time_total, elapsed_time_delta, elapsed_time_total/executions_total elapsed_time_per_exec 
from dba_hist_sqlstat 
where sql_id = '4mv17tgyqvyjf' order by 7
</pre>

### tkprof
* enable tracing
<pre>
<b><i><u>method 1: assign to session</u></i></b>
sql> select * from v$session
sql> execute dbms_monitor.session_trace_enable(<u>7</u> ,<u>4634</u>);                                    ###sid, serial#
     <b><u>or</u></b> exec dbms_system.set_sql_trace_in_session(<u>789</u>, <u>20859</u>, true);
sql> select s.inst_id,s.sid, s.serial#, s.username, s.status, s.osuser,s.machine,s.program
,'ls ' || p.tracefile traceLOC
--,s.sql_id,m.sql_text, prev_sql_id, m2.sql_text
from   gv$session s
left join gv$process p on s.paddr = p.addr
where s.sid = <u>?</u>
order by s.inst_id, s.sid, s.osuser, p.tracefile;
</pre>
<pre>
<b><i><u>method 2: specified section</u></i></b>
sql> alter session set tracefile_identifier = "<u>specialmark</u>";
sql> alter session set sql_trace=true;
--sql statements to be traced
sql> alter session set sql_trace=false;
</pre>

* generate tkprof file

<pre>
tkprof <u>trace-file</u> <u>/path/output/</u> explain=<u>user</u>/<u>password</u>@<u>sid</u> sys=no table=sys.plan_table
</pre>
<pre>
<b><i><u>actions which slow down performance</u></i></b>

call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        6      0.18       0.19          0          0          0           0
Execute      6      0.33       0.33          0          0          0           0
Fetch        6    589.97     590.28          0     115825          0           0
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total       18    590.49     590.80          0     115825          0           0
</pre>
<pre>
<b><i><u>objects which slow down performance</u></i></b>

         0          0          0        NESTED LOOPS  (cr=0 pr=0 pw=0 time=12 us starts=1 cost=7672 size=347 card=1)
         0          0          0         HASH JOIN  (cr=0 pr=0 pw=0 time=11 us starts=1 cost=7584 size=1672 card=44)
     20422      20422      20422          NESTED LOOPS  (cr=8740 pr=0 pw=0 time=45664 us starts=1 cost=885 size=156429 card=7449)
     20422      20422      20422           NESTED LOOPS  (cr=113 pr=0 pw=0 time=8152 us starts=1 cost=885 size=156429 card=7538)
         1          1          1            SORT UNIQUE (cr=1 pr=0 pw=0 time=35 us starts=1 cost=2 size=10 card=1)
         1          1          1             INDEX RANGE SCAN MY_T1_IDX_1 (cr=1 pr=0 pw=0 time=13 us starts=1 cost=2 size=10 card=1)(object id 100610)
     20422      20422      20422            INDEX RANGE SCAN MY_T2 (cr=112 pr=0 pw=0 time=5165 us starts=1 cost=34 size=0 card=7538)(object id 169308)
     20422      20422      20422           TABLE ACCESS BY INDEX ROWID MY_T1 (cr=8627 pr=0 pw=0 time=25149 us starts=20422 cost=882 size=163889 card=14899)
   1542040    1557614    1587083          TABLE ACCESS FULL MY_T3 (cr=3125793 pr=0 pw=0 time=119924598 us starts=1 cost=6699 size=2601901 card=153053)
         0          0          0         TABLE ACCESS BY INDEX ROWID MY_T4 (cr=0 pr=0 pw=0 time=0 us starts=0 cost=2 size=309 card=1)
         0          0          0          INDEX UNIQUE SCAN MY_T4 (cr=0 pr=0 pw=0 time=0 us starts=0 cost=1 size=0 card=1)(object id 100109)
         0          0          0       INDEX UNIQUE SCAN SYS_C0016820 (cr=0 pr=0 pw=0 time=0 us starts=0 cost=1 size=7 card=1)(object id 98670)

</pre>

### audit policy
* allow to check incoming sql and its bind variable
<pre>
begin
   dbms_fga.add_policy(
      object_schema      =>  'scott', 
      object_name        =>  'emp', 
      policy_name        =>  'mypolicy1', 
      audit_condition    =>  'sal < 100', 
      audit_column       =>  'comm,sal', 
      handler_schema     =>   NULL, 
      handler_module     =>   NULL, 
      enable             =>   TRUE, 
      statement_types    =>  'INSERT, UPDATE', 
      audit_column_opts  =>   DBMS_FGA.ANY_COLUMNS,
      policy_owner       =>  'sec_admin); 
end;
/

select * from v$xml_audit_trail;
</pre>

### sql error trap
* source: https://community.oracle.com/tech/developers/discussion/1042287/trapping-important-oracle-errors
<pre>
grant select on sys.gv_$session to <u>table_owner</u>;

create table audit_server_error
(
    audit_date             date,
    sid                    number,
    osuser                 varchar2(128),
    username               varchar2(30),
    ip_address             varchar2(128),
    host                   varchar2(64),
    module                 varchar2(64),
    sql_id                 varchar2(13), 
    sql_child_number       number,
    server_error           varchar2(30),
    server_error_msg       varchar2(500),
    num_params             number,
    param                  varchar2(4000),
    sql_text               clob,
    sysevent               varchar2(30)
);

create or replace trigger tase_audit_server_error
after servererror on database
when (SYS.SERVER_ERROR(1) in (1652))
declare
     sql_text           ora_name_list_t;
     c_stmnt            number;
     v_stmnt            clob;
     c_param            number;
     v_param            varchar2(4000);
     c_sid              number;
     v_sql_id           varchar2(13);
     v_sql_child_number number;
begin
     c_stmnt := ora_sql_txt(sql_text);
     if (c_stmnt is not null) then
        for i in 1..c_stmnt
        loop
            v_stmnt := v_stmnt || sql_text(i);
        end loop;
     end if;
     
     c_param := ora_server_error_num_params(1);
     if c_param > 0 then
        for i in 1..c_param
        loop
            v_param := v_param || i || ':' || ora_server_error_param(1,i);
        end loop;
     end if;
     
     select count(*) into c_sid from gv$session where sid = sys_context('USERENV','SID');

     if c_sid = 1 then
        -- use sql_id and sql_child_number to check v$sql_bind_capture, but it is not guaranteed that the bind must be sucessfully captured
        select sql_id into v_sql_id from gv$session where sid = sys_context('USERENV','SID');
        select sql_child_number into v_sql_child_number from gv$session where sid = sys_context('USERENV','SID');
     else
        select 'more than 1 sid' into v_sql_id from dual;
     end if;
     
     insert into audit_server_error (audit_date, sid, osuser, username, ip_address, host, module, sql_id, sql_child_number, server_error, server_error_msg, num_params, param, sql_text, sysevent)
        values (
            sysdate,
            sys_context('USERENV','SID'),
            sys_context('USERENV','OS_USER'),
            ora_login_user, 
            sys_context('USERENV','IP_ADDRESS'),
            sys_context('USERENV','HOST'),
            sys_context('USERENV','MODULE'),
            v_sql_id,
            v_sql_child_number,
            ora_server_error(1), ora_server_error_msg(1), ora_server_error_num_params(1), v_param, 
            v_stmnt, 
            ora_sysevent
            );
     exception when others then
        insert into audit_server_error (audit_date, server_error_msg) values (sysdate, 'trigger error');
end;
/
</pre>