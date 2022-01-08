### list policy
<pre>
select * from dba_policies;
</pre>
### add & enable policy
* allow multiple policies applied to one object (where policy 1 and policy 2)
<pre>
begin
  dbms_rls.add_policy('<u>EFFECT_OBJ_OWNER</u>', '<u>EFFECT_OBJ</u>', '<u>POLICYNAME</u>', '<u>FUNCTION_OWNER</u>', '<u>FUNCTION_NAME</u>', '<u>select</u>');
end;
/
</pre>

### drop policy
<pre>
dbms_rls.drop_policy('<u>EFFECT_OBJ_OWNER</u>', '<u>EFFECT_OBJ</u>', '<u>POLICY_NAME</u>'); 
</pre>
### enable/disable policy
<pre>
dbms_rls.enable_policy('<u>EFFECT_OBJ_OWNER</u>', '<u>EFFECT_OBJ</u>', '<u>POLICY_NAME</u>', true);
</pre>

### function template
* to change filtering logic, only need to amend function
<pre>
create or replace function <u>FUNCTION_NAME</u> (owner varchar2, objname varchar2)
return varchar2 is
    v_predicate varchar2(4000);
    v_session_user varchar2(100);
begin
    select user into v_session_user from dual;
    if v_session_user like 'LOW_USER%' then
        v_predicate := 'tblcol_RANK = ''LOW''';
    else
        v_predicate := null;
    end if;
    return v_predicate;
end;
/
</pre>
