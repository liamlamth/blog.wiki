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

### directory
1. directory object
   <pre>
   grant read on <u>UTL_DIR</u> to APEX_PUBLIC_USER;
   grant read on <u>UTL_DIR</u> to <i>WORKSPACE_SCHEMA</i>;
   </pre>
2. shared components >> application process
   * process point: <code>ajax callback: run this application process when requested by a page process.</code>
   * name: <code>download_utl_file</code>
   * PL/SQL
     <pre>
     DECLARE
         v_file_name  varchar2(200);
         v_length     number;
         lob_loc      bfile;
         v_errcode    number;
     BEGIN
         v_file_name := <u>:P10_FILE_NAME</u>;
         lob_loc := bfilename('UTL_DIR', v_file_name);
     
         owa_util.mime_header('text/plain', False);
         htp.p('Content-length: ' || dbms_lob.getlength(lob_loc));
         htp.p('Content-Disposition: attachment; filename="' || SUBSTR(v_file_name, INSTR(v_file_name, '/') + 1) || '"');
         owa_util.http_header_close;
         wpg_docload.download_file(lob_loc);
     END;
     </pre>
3. page configuration
   * authentication: <code>Page Is Public</code>
   * page item: <code>P10_FILE_NAME</code>, <code>P10_FILE_SIZE</code>, <code>P10_FILE_STATUS</code>, <code>FILE_ID</code>, <code>P10_ERR_MSG</code>  
     *optional: hide item by <code>server condition</code>
   * button: <code>DOWNLOAD</code>  
     dynamic actions: 
     * Execute Server-side Code >> PL/SQL (i) <code>null;</code> (ii) <code>Items to Submit: P10_FILE_NAME</code>  
     * Execute JavaScript >><code>javascript:window.open('f?p=&APP_ID.:10:&SESSION.:APPLICATION_PROCESS=download_utl_file:NO', '_self');</code>  
   * prcosses after header: <code>execute code</code> - <code>PL/SQL</code>
     <pre>
     DECLARE
         v_file_exists   BOOLEAN;
         v_file_length   NUMBER;
         v_block_size    BINARY_INTEGER;
         v_file_length_h VARCHAR2(100);
         v_errcode       NUMBER;
     
     begin
         select null into <u>:P10_ERR_MSG</u> from dual;
         select utl_raw.cast_to_varchar2(dbms_crypto.decrypt(:FILE_ID, 4353, utl_raw.cast_to_raw ('<u>LIAM.LAMTH</u>'))) into <u>:P10_FILE_NAME</u> from dual;
     
         UTL_FILE.FGETATTR(
             'UTL_DIR',
             <u>:P10_FILE_NAME</u>,
             v_file_exists,
             v_file_length,
             v_block_size
             );
     
         if v_file_exists then
             select 'Avaliable' into <u>:P10_FILE_STATUS</u> from dual;
             select case when v_file_length < power(1024,1) then v_file_length || ' Byte'
                         when v_file_length < power(1024,2) then round(v_file_length/power(1024,1), 0) || ' KB'
                         else round(v_file_length/power(1024,2), 0) || ' MB'
                     end into <u>:P10_FILE_SIZE</u> from dual;
         else
             select 'Expired' into <u>:P10_FILE_STATUS</u> from dual;
             select '-' into <u>:P10_FILE_SIZE</u> from dual;
         end if;
     
         exception
             when others then
                 v_errcode := sqlcode;
                 if v_errcode = -28817 then
                     select 'Invalid URL' into <u>:P10_ERR_MSG</u> from dual;
                 end if;
         
     END;
     </pre>