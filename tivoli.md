* setup workstation:  
  * <b>install agent</b>
     <pre>
     root $ chage -m 0 -M 99999 maestro
     ## unzip install file
     root $ ./twsinst -new -uname maestro -acceptlicense yes -inst_dir "<u>/maestro</u>" -agent fta -company <u>company_name</u> -master <u>tivoli_host</u>
     root $ cd /maestro/TWS
     maestro $ ./StartUp
     maestro $ ./StartUpLwa                  ### optional
     * may need to stop firewall
     </pre>  
  * <b>create workstation</b>: <code>tivoli workload scheduler > scheduling environment > design > create workstation</code>
  * <b>verify on workstation</b>: <code>telnet <u>hostip</u> 31111</code>
* install agent:  
  <code>./twsinst -update -uname maestro -acceptlicense yes -inst_dir "<u>/maestro</u>"</code>
