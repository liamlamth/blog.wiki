<pre>
set serveroutput on size 10000
set feedback off

declare
    cursor c1 is
        select  FILE_NAME, TABLESPACE_NAME, AUTOEXTENSIBLE,
                to_char(round(BYTES/1024/1024/1024,2),9999990.99) used_gb,
                round(MAXBYTES/1024/1024/1024) max_gb,
                to_char(round((1-bytes/maxbytes)*100,1),990.9) free_p
        from dba_data_files;
    v_db varchar2(30);

begin
    select sys_context('USERENV','CON_NAME') into v_db from DUAL;
    dbms_output.put_line('Freespace Checking for Database - '||v_db);
    for rec in c1 loop
        if rec.free_p < 10 then
            dbms_output.put_line('TS - '||rpad(rec.TABLESPACE_NAME, 20)||', MAX - '||lpad(rec.max_gb,6)||' GB, FREE - '||lpad(rec.free_p,6)||'% (Status: Critical)');
        elsif rec.free_p < 20 then
            dbms_output.put_line('TS - '||rpad(rec.TABLESPACE_NAME, 20)||', MAX - '||lpad(rec.max_gb,6)||' GB, FREE - '||lpad(rec.free_p,6)||'% (Status: Warning)');
        else
            dbms_output.put_line('TS - '||rpad(rec.TABLESPACE_NAME, 20)||', MAX - '||lpad(rec.max_gb,6)||' GB, FREE - '||rec.free_p||'% (Status: OK)');
        end if;
   end loop;
end;
/

exit
</pre>
