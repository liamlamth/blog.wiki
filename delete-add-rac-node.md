1. <code>crsctl stop crs</code>, otherwise will lead to unrecoverable harm to the existing rac structure
* error
  <details>
  <summary>ora.asmgroup still referencing the old node (Doc ID 2812093.1)</summary>
  
  <b>comment: </b>abnormal behavior, subsequence action/management will lead to dead end
  </details>
  
  <details>
  <summary>CRS-4662</summary>
  
  <pre>
  [root@node1 grid]# crsctl delete node -n node2
  CRS-4662: Error while trying to delete node node2.
  CRS-4000: Command Delete failed, or completed with errors.
  </pre>
  <b>solution: </b>restart the running node (node1)
  <b>comment: </b>likely abnormal behavior, subsequence action/management may lead to dead end
  </details>

