### generate file
1. page download button
   * dynamic actions: click button
   * (optional) execute server-side code
     * PL/SQL: <code>null;</code>
     * Items to Submit: page items will be used for the file generation PL/SQL
   * execute javascript code
     * <code>javascript:window.open('f?p=&APP_ID.:0:&SESSION.:APPLICATION_PROCESS=<u>download_file</u>', '_self');</code>
2. shared components >> application process
   * process point: <code>ajax callback: run this application process when requested by a page process.</code>
   * name: <code>download_file</code>
   * PL/SQL  
     <pre>
     Declare
         v_zip blob;
         v_file blob;
     
         cursor c0 is
             <u>--SQL</u>                                                                                                               --...File Separation SQL
     
         cursor c1 (in_file_number number) is
             <u>--SQL</u>                                                                                                               --...Report Body SQL   
     
     BEGIN
         
         apex_collection.create_or_truncate_collection('ZIP');
     
     	for c0_rec in c0 loop                                                                                               --generate files loop
     		dbms_lob.createtemporary(v_file, TRUE);
     		
     		for c1_rec in c1<u>(c0_rec.file_number)</u> loop                                                                   --...adjust passing parameter as needed
     		
     			dbms_lob.append(v_logfile, utl_raw.cast_to_raw(<u>'file line 1' || c1_rec.report_line ||chr(13)</u>));     --append line to the file
                                                                                                                                 --...adjust used column as needed
     		end loop;
     		apex_zip.add_file (v_zip, <u>'file_'||c0_rec.file_number || '.txt'</u>, v_file);                                   --append file to the zip
     		                                                                                                            --...adjust file name as needed
     		dbms_lob.freetemporary(v_file);
     	end loop;
     	
         apex_zip.finish(v_zip);
         apex_collection.add_member(
             p_collection_name => 'ZIP',
             p_blob001            => v_zip);
                                                                                                                                 --html return
         htp.flush;
         htp.init;
         owa_util.mime_header('application/zip', false);
         htp.p('Content-length: '||dbms_lob.getlength(v_zip));
         htp.p('Content-Disposition: attachment; filename="<u>reports.zip</u>"');                                                       --...adjust zip name as needed
         htp.p('Set-Cookie: filedownload=true; path=/');
     
         owa_util.http_header_close;
         wpg_docload.download_file(v_zip);
     END;
     </pre>