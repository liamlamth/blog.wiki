#### use case
* aix7.1 to aix7.2.5.5

#### prerequisite
* patches
  * inserted cd (7200-03-02)
  * file (7200-05-05)
* interim fix

#### cd upgrade
1. mount cd
   1. login HMC, identify if the cd-rom is connected to the correct lpar  
      * **curl**; or  
        <code>HMC >> left bar(system management > servers > <u>server-lamth</u>) >> <u>vios1</u>/<u>vios2</u> >> hardware information >> virtual i/o adapters >> scsi </code>  
      * **putty**
        <pre>
        vt menu                 ### padmin
        lsdev -type optical
        lsmap -all
        lsmap -vadapter <u>vhost0</u>
        </pre>

   2. login the wrong lpar, remove the cd-rom from the lpar
      <pre>
      lsdev -l <u>cd0</u>
      lsdev -l <u>cd0</u> -F parent
      rmdev -dl <u>vscsi0</u> -R
      </pre>
   3. login the correct lpar, map the cd-rom
      <pre>
      cfgmgr
      lsdev -l <u>cd0</u>
      mount -o ro /dev/<u>cd0</u> /mnt
      </pre>
   4. if not work
      * login vio, export <u>cd0</u> to another lpar  
        <pre>
        rmvdev -f -vtd <u>vtopt0</u>                   ### remove the virtual target device (vtd) to release <u>cd0</u>
        mkvdev -vdev <u>cd0</u> -vadapter <u>vhost1</u>       ### to export the cd0 to <u>vhost1</u>
        </pre>
      * check lpar id  
        <pre>
        lssyscfg -m <u>ServerName</u> -r lpar -F name,lpar_id
        </pre>
2. backup if possible
3. health check: <code>errpt</code> <code>lppchk -vm3</code>
4. stop application/database/hacmp service if any
5. apply patch
   1. putty HMC
   2. <code>shutdown -Fr</code>, do not use reboot
   3. when rebooting, keep pressing <code>1</code> to enter sms mode  
      <pre>
      [5] Select boot options   >>>
      [1] Select Install/Boot Device   >>>
      [3] CD/DVD   >>>
      [9] List All Devices   >>>
      [4] SCSI CD-ROM   >>>
      [2] Normal Mode Boot   >>>
      [1] Yes   >>>
      Input "1" and press Enter   >>>
      Input "1" and press Enter   >>>
      [1] Start Install Now with Default Settings   >>>
      [1] Continue with Install   >>>
      <b><u><i>MIGRATION title should be shown in title</i></u></b>, otherwise it is new installation
      [0] Continue with the migration
      </pre>  
   4. after bootup  
      <pre>
      xterm >>>
      accept license agreement >>>
      accept installed license agreement >>> yes   >>>   enter   >>>   F3   >>>   F3   >>>   F3
      tasks completed - exit to login
      </pre>  
      * <code>tab</code> to change; <code>F3</code> = <code>esc</code>+<code>3</code>
      * about 30-50 mins to complete
6. pro-check:  
   <code>oslevel -s</code>: os version is updated but may not be the expected version  
   <code>bootlist -m normal -o</code>: bootlist is assigned to rootvg</code>
7. apply other patches file
   1. mount to the server if needed (aix servers requires to add the target/source ip and hostnames in <code>/etc/hosts</code> in both server)
   2. <code>instfix -i | grep ML</code>
   3. <code>instfix -ick <code>&lt;the patch not found> | grep :-:</code>, find out the missing patch
   4. <code>smit update_all</code>, fill in the patch location  
      *set <code>preview</code> to true, <code>commit</code>to false, in order to pre-check  
      *set <code>agreement</code> to true  
      *usually it may need to patch twice as the first update may still be missing some patch, use <code>oslevel -s</code> to check
   5. <code>shutdown -Fr</code>
8. apply interim fix
   <pre>
   emgr -e IJ43869s5a.221212.epkg.Z -p     ### preview
   emgr -e IJ43876s5a.221212.epkg.Z -X     ### execute
   emgr -l                                 ### confirm, state should be Q
   shutdown -Fr
   emgr -l                                 ### confirm, state should be S
   </pre>
9. unload cd-rom
   
   
