<details>
<summary>Warning: Using ALTER DATABASE to extend the log segment will cause user
thresholds on the log segment within 128 pages of the last chance
threshold to be disabled.</summary>

<b>cause:</b> <code>alter database <u>db name</u> log on <u>log device</u> = "<u>200M</u>"</code>  
<b>solution:</b> below are uncertain methods  
* <code>sp_helpreshold</code> to verify the existing threshold
* <code>sp_extend 'list','database','<u>db name</u>'</code> to verify auto extension policy
* <code>dbcc thresolds(<u>db id</u>)</code> to verify existing threshold
</details>