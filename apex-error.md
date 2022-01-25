<details>
<summary>JSON.WRITER.NOT_OPEN</summary>
<pre>
<b>solution: </b>disable vpd policy or change vpd authenticate function to use sys_content('APEX$SESSION','APP_USER')
<b>cause: </b>when <i>apex_util.set_session_state</i> is setup and <i>apex_util.fetch_app_item</i> is used as in vpd policy authenticate function
</pre>
</details>