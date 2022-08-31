* reference: https://access.redhat.com/documentation/en-us/reference_architectures/2017/html-single/deploying_oracle_rac_database_12c_release_2_on_red_hat_enterprise_linux_7/index

#### network setup
1. dns server
   <pre>
   LPD-SCAN   192.168.1.201
   LPD-SCAN   192.168.1.202
   LPD-SCAN   192.168.1.203
   NODE1-VIP  192.168.1.51
   NODE2-VIP  192.168.1.52
   NODE1      192.168.1.11
   NODE2      192.168.1.12
   </pre>

2. node bonding setup  
   <details>
   <summary>node1</summary>
   <pre>
   [root@node1 ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno1</u>,primary_reselect=better"
   [root@node1 ~] nmcli connection add type bond con-name bond1 ifname bond1 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno2</u>,primary_reselect=better"
   [root@node1 ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.11/24</u>'                  ### public ip
   [root@node1 ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
   [root@node1 ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
   [root@node1 ~] nmcli connection modify bond0 ipv4.dns-search '<u>mynet.local</u>'
   [root@node1 ~] nmcli connection modify bond0 ipv4.method manual
   [root@node1 ~] nmcli connection modify bond1 ipv4.addresses '<u>10.0.0.11/24</u>'                     ### private ip
   [root@node1 ~] nmcli connection modify bond1 ipv4.method manual
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname <u>eno1</u> master bond0
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname <u>eno3</u> master bond0
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port1 ifname <u>eno2</u> master bond1
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port2 ifname <u>eno4</u> master bond1
   </pre>
   </details>
   <details>
   <summary>node2</summary>
   <pre>
   [root@node2 ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno1</u>,primary_reselect=better"
   [root@node2 ~] nmcli connection add type bond con-name bond1 ifname bond1 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno2</u>,primary_reselect=better"
   [root@node2 ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.12/24</u>'                  ### public ip
   [root@node2 ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
   [root@node2 ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
   [root@node2 ~] nmcli connection modify bond0 ipv4.dns-search '<u>mynet.local</u>'
   [root@node2 ~] nmcli connection modify bond0 ipv4.method manual
   [root@node2 ~] nmcli connection modify bond1 ipv4.addresses '<u>10.0.0.12/24</u>'                     ### private ip
   [root@node2 ~] nmcli connection modify bond1 ipv4.method manual  
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname <u>eno1</u> master bond0
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname <u>eno3</u> master bond0
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port1 ifname <u>eno2</u> master bond1 
   [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port2 ifname <u>eno4</u> master bond1
   </pre> 
   </details>  
   <pre>
   [root@both ~] vi /etc/hostname
   </pre

#### os setup
1. both nodes -- create lvm: storage, u01
2. both nodes -- extend swap size
3. both nodes -- turn off swappiness
   <pre>
   [root@both ~] sysctl -w vm.swappiness=0
   [root@both ~] echo 'vm.swappiness=0' >> /etc/sysctl.d/99-swappiness.conf
   </pre>
4. both nodes -- turn off firewall
   <pre>
   [root@both ~] systemctl stop firewalld
   [root@both ~] systemctl disable firewalld
   </pre>
5. both nodes -- turn off selinux, require reboot
   <pre>
   [root@both ~] vi /etc/selinux/config
     <i>SELINUX=disabled</i>
   </pre>
6. both nodes -- clock sync
   <pre>
   [root@both ~] vi /etc/chrony.conf                                         ### clock sync
   [root@both ~] systemctl enable chronyd
   </pre>


#### rac setup
1. preinstallation
   <pre>
   [root@both ~] ### install preinstallation
   [root@both ~] groupadd --gid 54327 asmdba 
   [root@both ~] groupadd --gid 54328 asmoper
   [root@both ~] groupadd --gid 54329 asmadmin
   [root@both ~] useradd --uid 54322 --gid oinstall --groups dba,asmadmin,asmdba,asmoper,racdba grid
   [root@both ~] usermod -a -G asmdba oracle
   [root@both ~] passwd oracle
   [root@both ~] passwd grid
   [root@both ~] vi /etc/security/limits.d/oracle-database-preinstall-19c.conf
     <details><summary><i>modify body</i></summary>
     <i>oracle   soft   nofile    1024
     oracle   hard   nofile    65536
     oracle   soft   nproc    16384
     oracle   hard   nproc    16384
     oracle   soft   stack    10240
     oracle   hard   stack    32768
     oracle   hard   memlock    237394652
     oracle   soft   memlock    237394652
     
     grid   soft   nofile    1024
     grid   hard   nofile    65536
     grid   soft   nproc    16384
     grid   hard   nproc    16384
     grid   soft   stack    10240
     grid   hard   stack    32768
     grid   hard   memlock    237394652
     grid   soft   memlock    237394652
   
     # oracle-database-preinstall-19c setting for data soft limit is 'unlimited'
     oracle   soft   data    unlimited

     # oracle-database-preinstall-19c setting for data hard limit is 'unlimited'
     oracle   hard   data    unlimited</i></details>
   [root@both ~] mkdir -p /u01/app/19.0.0/grid
   [root@both ~] chown -R grid:oinstall /u01
   [root@both ~] chown grid:oinstall grid19c.zip
   [root@node1 ~] mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/
   [root@node1 ~] chown -R oracle:oinstall /u01/app/oracle
   [root@node2 ~] mkdir -p /u01/app/oracle/
   [root@node2 ~] chown -R oracle:oinstall /u01/app/oracle
   [grid@node1 ~] su -l grid
   [grid@node1 ~] unzip grid19c.zip -d /u01/app/19.0.0/grid
   [root/grid/oracle@both ~] ssh-keygen
   [root/grid/oracle@both ~] ssh-copy-id node1/node2
   [root@node1 ~] scp /u01/app/19.0.0/grid/cv/rpm/cvuqdisk-1.0.10-1.rpm node2:/storage/
   [root@node2 ~] yum localinstall /storage/cvuqdisk-1.0.10-1.rpm
   </pre>

2. multipath
   <pre>
   [root@both ~] yum install device-mapper-multipath
   [root@both ~] mpathconf --enable
   [root@both ~] vi /etc/multipath.conf
     <details><summary><i>modify body</i></summary>
     <i>defaults {
             user_friendly_names yes
             find_multipaths yes
     }
   
     devices {
             device {
                     vendor "COMPELNT"
                     product "Compellent Vol"
                     path_grouping_policy multibus
                     path_selector "service-time 0"
                     path_checker tur
                     features "0"
                     hardware_handler "0"
                     prio const
                     failback immediate
                     rr_weight uniform
                     no_path_retry queue
             }
     } 
     
     ### find wwid by 
     ###    1) /usr/lib/udev/scsi_id --whitelisted --replace-whitespace --device=/dev/sdb
     ###    2) in shared device software
     multipaths {
            multipath {
                    wwid 36000d41004a71c00000000000000005e
                    alias TESTRAC_ARCH1
            }
            multipath {
                    wwid 36000d41004a71c00000000000000005f
                    alias TESTRAC_ARCH2
            }
     }</i></details>
   [root@both ~] systemctl start multipathd.service
   [root@both ~] systemctl enable multipathd.service
   </pre>

3. oracle asm
   <pre>
   [root@both ~] yum install oracleasm-support                                                       ### asmlib is not needed in oracle linux
   [root@both ~] oracleasm configure -i
     <i>Default user to own the driver interface [grid]:
     Default group to own the driver interface [oinstall]:
     Start Oracle ASM library driver on boot (y/n) [y]:
     Scan for Oracle ASM disks on boot (y/n) [y]:</i>
   [root@both ~] oracleasm init                                                                      ### otherwise: oracleasm module not loaded or /dev/oracleasm not mounted.
   [root@both ~] oracleasm scandisks
     or manual creation
     [root@both ~] oracleasm createdisk TESTRAC_ARCH1 /dev/mapper/TESTRAC_ARCH1
        use below if error: Unable to open device "/dev/mapper/TESTRAC_ARCH1": Device or resource busy
        /usr/sbin/asmtool -C -l /dev/oracleasm -n TESTRAC_ARCH1 -s /dev/mapper/TESTRAC_ARCH1 -a force=yes
        /usr/sbin/asmtool -C -l /dev/oracleasm -n TESTRAC_ARCH2 -s /dev/mapper/TESTRAC_ARCH2 -a force=yes
        ......
   [root@both ~] oracleasm listdisks
   [root@both ~] ls -l /dev/oracleasm/disks
   </pre>

4. install grid
   <pre>
   [grid@node1 ~] export DISPLAY=192.168.2.10:0.0                                                    ### project to the remote source xwindows
   [grid@node1 ~] export CV_ASSUME_DISTID=OEL7.8                                                     ### may not be needed for patched grid
   [grid@node1 ~] rm -rf /u01/app/19.0.0/grid/OPatch
   [grid@node1 ~] unzip /storage/p6880880_190000_Linux-x86-64.zip -d /u01/app/19.0.0/grid
   [grid@node1 ~] /u01/app/19.0.0/grid/gridSetup.sh -applyRU <u>/storage/31305339</u>                       ### applying patch before is a must installation (apply patch: Doc ID 1410202.1), otherwise 
                                                                                                     ### i)  [INS-06006] Passwordless SSH connectivity not set up (Doc ID 2555697.1)
                                                                                                     ### ii) clocksync requires to use ntpd instead of chronyd
   </pre>
   * <details>
     <summary><i>cluster name must ≤ 14 characters</i></summary>
     otherwise, when installing 1-node grid, return errors below
     <pre>
        execute root script on hub nodes failed
        CRS-2674: Start of 'ora.grid' on '<hostname>' failed
        CLSRSC-119: Start of the exclusive mode cluster failed
     </pre>
     Solution of Doc ID 2568395.1: ≤ 15 characters does not work
     </details>
   * Network Interface Usage: bond1 --> ASM & Private
   * Create Grid Infrastructure Management Repository: Yes
   * Grid Infrastructure Management Repository Option: No
   * Create ASM Disk Group
     * Redundancy: external
     * Allocation Unit: 8MB
     * Disk Discovery Path: '/dev/oracleasm/disks'
   * Failure Isolation: Do not use IPMI
   * Installation Location: Oracle base --> /u01/app/grid

5. install oracle
   <pre>
   [oracle@node1 ~] export DISPLAY=192.168.2.10:0.0                                                  ### project to the remote source xwindows
   [oracle@node1 ~] export CV_ASSUME_DISTID=OEL7.8                                                   ### may not be needed for patched oracle
   [oracle@node1 ~] rm -rf /u01/app/oracle/product/19.0.0/dbhome_1/OPatch
   [oracle@node1 ~] unzip /storage/p6880880_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1
   [oracle@node1 ~] /u01/app/oracle/product/19.0.0/dbhome_1/runInstaller -applyRU <u>/storage/31305339</u>  ### patch seems not a must but still recommended
                                                                                                     ### clocksync requires to use ntpd instead of chronyd will still happen but it is safe to ignore
   [root@both ~] /u01/app/oracle/product/19.0.0/dbhome_1/root.sh
   </pre>
   * Configuration Option: Set Up Software Only
   * Database Installation Option: Oracle Real Application Clusters database installation
   * Database Edition: Enterprise Edition

6. create asm disgroup
   <pre>
   [grid@node1 ~] export DISPLAY=192.168.2.10:0.0
   [grid@node1 ~] export CV_ASSUME_DISTID=OEL7.8
   [grid@node1 ~] /u01/app/19.0.0/grid/bin/asmca
     <i>create disk group</i>
   </pre>

7. create database
   <pre>
   [oracle@node1 ~] export DISPLAY=192.168.2.10:0.0
   [oracle@node1 ~] export CV_ASSUME_DISTID=OEL7.8
   [oracle@node1 ~] /u01/app/oracle/product/19.0.0/dbhome_1/bin/dbca
   </pre>

8. post installation
   * environment variable: <code>vi ~/.bash_profiles</code>
     * root
       <pre>
       export ORACLE_BASE=/u01/app/grid
       export GRID_HOME=/u01/app/19.0.0/grid
       export ORACLE_HOME=/u01/app/19.0.0/grid
       export PATH=$ORACLE_HOME/bin:$GRID_HOME/OPatch:$BASE_PATH:$PATH
       </pre>
     * grid
       <pre>
       export ORACLE_BASE=/u01/app/grid
       export GRID_HOME=/u01/app/19.0.0/grid
       export ORACLE_HOME=/u01/app/19.0.0/grid
       export ORACLE_SID=-MGMTDB
       export PATH=$ORACLE_HOME/bin:$GRID_HOME/OPatch:$BASE_PATH:$PATH
       </pre>
     * oracle
       <pre>
       PS1='${ORACLE_SID}@${HOSTNAME%} ${PWD} $ '

       export ORACLE_SID=TESTPD1
       export ORAENV_ASK=NO
       . oraenv
       export PATH=$PATH:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch
       export ORAENV_ASK=YES
       </pre>
   * oratab -- do not have slash(/) in the path tail, otherwise error ORA-12547: TNS:lost contact
   * tnsname.ora