#### use case
* aix7.1 to aix7.2.5.5

#### prerequisite
* patches
  * inserted cd (7200-03-02)
  * file (7200-05-05)
* interim fix

#### cd upgrade
1. mount cd
   1. login hmc, identify if the cd-rom is connected to the correct lpar  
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
   