<pre>
set echo off
set verify off
set serveroutput on size 100000
set linesize 100
set pagesize 120
col machine format a20
col service_name format a20

select inst_id, machine, service_name, count(*) from gv$session where service_name='<u>PROD.liamlamth.local</u>' group by inst_id, machine, service_name;
select inst_id, machine, service_name, count(*) from gv$session where service_name='<u>PROD.liamlamth.local</u>' group by inst_id, machine, service_name;
select inst_id, machine, service_name, count(*) from gv$session where service_name='<u>PROD.liamlamth.local</u>' group by inst_id, machine, service_name;

set feedback off

declare
inst1_cnt number;
inst2_cnt number;
inst3_cnt number;
inst4_cnt number;
inst5_cnt number;
inst1_shcnt number;
inst2_shcnt number;
inst3_shcnt number;
inst4_shcnt number;
inst5_shcnt number;
diff_cnt number;
begin
select count(*) into inst1_cnt from gv$session where type='USER' and service_name='<u>PROD.liamlamth.local</u>' and inst_id=1;
select count(*) into inst2_cnt from gv$session where type='USER' and service_name='<u>PROD.liamlamth.local</u>' and inst_id=2;
select count(*) into inst3_cnt from gv$session where type='USER' and service_name='<u>PROD.liamlamth.local</u>' and inst_id=3;
select count(*) into inst4_cnt from gv$session where type='USER' and service_name='<u>PROD.liamlamth.local</u>' and inst_id=4;
select count(*) into inst5_cnt from gv$session where type='USER' and service_name='<u>PROD.liamlamth.local</u>' and inst_id=5;


--#if inst1_cnt >= inst2_cnt then
--#diff_cnt := inst1_cnt - inst2_cnt;
dbms_output.put_line('<u>PROD.liamlamth.local</u>_RAC1 service=<u>PROD.liamlamth.local</u>: '||inst1_cnt);
dbms_output.put_line('<u>PROD.liamlamth.local</u>_RAC2 service=<u>PROD.liamlamth.local</u>: '||inst2_cnt);
dbms_output.put_line('<u>PROD.liamlamth.local</u>_RAC3 service=<u>PROD.liamlamth.local</u>: '||inst3_cnt);
dbms_output.put_line('<u>PROD.liamlamth.local</u>_RAC4 service=<u>PROD.liamlamth.local</u>: '||inst4_cnt);
dbms_output.put_line('<u>PROD.liamlamth.local</u>_RAC5 service=<u>PROD.liamlamth.local</u>: '||inst5_cnt);
end;
/

exit
</pre>