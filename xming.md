1. xlaunch > display number: <code><u>97</u></code>  
   other choose default and complete the settings
2. putty > connection > ssh > x11  
   * enable X11 forwarding: <code>checked</code>
   * x display location: <code><u>:97</u></code>
3. login putty and use <code>xclock</code> to test
4. if su to other user 
   * check below by the successful user
     1. <code>echo $DISPLAY</code>
        <pre>
        <u>localhost:11.0</u>
        </pre>
     2. <code>xauth list</code>
        <pre>
        <u>prdvsaa01/unix:11  MIT-MAGIC-COOKIE-1  f5d3a2a33dafcaae452d71800c744b39
        <b>prdvsaa01/unix:10  MIT-MAGIC-COOKIE-1  fe9584b4588ad6ba211257f797f2bgai</b></u>
        </pre>
        
   * after su
     1. <code>xauth add <u>prdvsaa01/unix:11  MIT-MAGIC-COOKIE-1  f5d3a2a33dafcaae452d71800c744b39</u></code>
     2. <code>export DISPLAY=<u>localhost:11.0</u></code>
     3. use <code>xclock</code> to test
