#### [[ in-memory ]]
#### tuning plan
* analyze tuning plan
  <pre>
  declare
    vTaskID  varchar2(255);
    vSQL     varchar2(4000);
  begin
    vSQL := '<u>select *</u>
             <u>from My_Table</u>';

    vTaskID := dbms_sqltune.create_tuning_task(
               sql_text => vSQL
             , user_name => '<u>username</u>'       -- schema
             , scope => 'COMPREHENSIVE'
             , task_name => 'TuningPlan'      -- insignificant
             );

    dbms_sqltune.execute_tuning_task( 'TuningPlan' );
  end;
  /
  </pre>
* analysis progress
  <pre>
  select status
  from dba_advisor_log
  where owner = '<u>username</u>'
  and task_name = 'TuningPlan';
  </pre>
* result
  <pre>
  select dbms_sqltune.report_tuning_task('TuningPlan') from dual;
  </pre>
* purge
  <pre>
  begin
    dbms_sqltune.drop_tuning_task( 'TuningPlan' );
  end;
  </pre>
  