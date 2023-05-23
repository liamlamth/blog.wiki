1. after cow complete
2. scan device
   <pre>
   # cfgmgr
   </pre>
3. list out import vg  
   <pre>
   # lspv
   <u>hdisk5</u> 00f88af1783d1abc none
   
   # importvg -y <u>app_vg</u> <u>hdisk5</u>
   </u>
4. mount filesystems in imported VG  
   <pre>
   # lsvg -l <u>app_vg</u>
   # mount -o noguard <u>/dir1</u>
   # mount -o noguard <u>/dir2</u>
   </pre>
   * if unable to mount, may be due to incorrect allocated disk.
     > 0506-324 Cannot mount /dev/dir1lv on /dir1: The media is not formatted or the format is not correct.  
       0506-342 The superblock on /dev/dir1lv is dirty. Run a full fsck to fix
     
     check disk number. in this case, true copy is mistakenly allocated, as it keep being written.
     <pre>
     # lscfg -vpl <u>hdisk5</u>
     ...
     Device Specific.(Z1)........<b><i>0123</i></b> 4k ....
     ...
     </pre>  
     
     remove device
     <pre>
     # varyoffvg <u>app_vg</u>
     # exportvg <u>app_vg</u>
     # rmdev -dl <u>hdisk5</u>
     </pre>
     