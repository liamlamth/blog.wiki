<details>
<summary>unable to use build-in send email (interactive report/interactive grid)</summary>
<pre>
SQL> begin  
       APEX_INSTANCE_ADMIN.VALIDATE_EMAIL_CONFIG;  
     end; 
     /
ORA-29278: SMTP transient error: 421 Service not available
ORA-06512: at "SYS.UTL_SMTP", line 57
ORA-06512: at "SYS.UTL_SMTP", line 140
ORA-06512: at "SYS.UTL_SMTP", line 201
ORA-06512: at "APEX_200200.WWV_FLOW_MAIL", line 1026
ORA-06512: at "APEX_200200.WWV_FLOW_MAIL", line 2371
ORA-06512: at "APEX_200200.WWV_FLOW_INSTANCE_ADMIN", line 1611
ORA-06512: at line 2
</br>
<b>solution: </b>  
+ ACL: apex schema should have connect privilege to * host. or the using schema  
+ apex admin panel: change the smtp setting  
+ reset parameter smtp_out_server  
</pre>
</details>

<details>
<summary>JSON.WRITER.NOT_OPEN</summary>
<pre>
<b>solution: </b>disable vpd policy or change vpd authenticate function to use sys_content('APEX$SESSION','APP_USER')
<b>cause: </b>when <i>apex_util.set_session_state</i> is setup and <i>apex_util.fetch_app_item</i> is used as in vpd policy authenticate function
</pre>
</details>

<details>
<summary>ORA-22816: unsupported feature with RETURNING clause</summary>
<pre>
<b>solution: </b>process >> setting >> turn off "Return Primary Key(s) after Insert"
<b>cause: </b>remote table (db link) is used
</pre>
</details>
