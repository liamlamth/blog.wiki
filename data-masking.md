### vpd policy
#### apply implicit <b>where cause</b> to user sql
* no effect to users who is granted exempt access policy or sys
* require right: <code>grant execute on dbms_rls to <u>policy_owner</u>;</code>
* usage
<pre>
<u><b>list policy:</b></u>           select * from dba_policies where object_owner <> 'XDB'

<u><b>add policy:<b></u>            begin 
                            dbms_rls.add_policy   ('<u>object_owner</u>','<u>object_name</u>','<u>policy_name</u>','<u>function_owner</u>', '<u>function_name</u>','<u>select</u>');
                       end;
                       /
<u><b>enable/disable policy:<b></u> begin 
                            dbms_rls.enable_policy('<u>object_owner</u>','<u>object_name</u>','<u>policy_name</u>',false);
                       end;
                       /
<u><b>drop policy:<b></u>           begin 
                            dbms_rls.drop_policy  ('<u>object_owner</u>','<u>object_name</u>','<u>policy_name</u>');
                       end;
                       /
</pre>
* function template
<pre>
create or replace function f_vpd_filtering_empdata_1(owner varchar2, objname varchar2) 
   return varchar2 is
        v_predicate varchar2(4000);
        v_session_user varchar2(100);
begin
    select user into v_session_user from dual;
    
    if ( v_session_user = 'JUNIOR_USER' ) then
        v_predicate := <u>'type in (''INSENSENTIVE'',''MISC'')'</u>;           ### same as: select * from tbl_empinfo where type in ('INSENSENTIVE','MISC')
    else
        v_predicate := null;
    end if;
    return v_predicate;
    
    exception
    when others then
        v_predicate := null;
        return v_predicate;
end;
/
</pre>

### redact policy
#### masking data
* usage
<pre>
<u><b>list policy:</b></u>           select * from redaction_columns;

                                                                                              <b>policy desc</b>     <b>column desc</b>             <b>function parameters</b>
                                                                                              ↓               ↓                       ↓
<u><b>add policy:<b></u>            begin 
                            dbms_redact.add_policy('<u>object_owner</u>','<u>object_name</u>','<u>policy_name</u>',null,'<u>col_name</u>',null,<u>dbms_redact.random</u>,null,'<u>sys_context(''userenv'',''session_user'') = ''JUNIOR_USER''')</u>;
                       end;
                       /
<u><b>drop policy:<b></u>           begin 
                            dbms_redact.drop_policy('<u>object_owner</u>', '<u>object_name</u>','<u>policy_name</u>');
                       end;
                       /
</pre>
