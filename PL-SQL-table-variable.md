<pre>
select column_value
from   table (sys.odcivarchar2list (                                                       --odcinumberlist
                '<u>text_a</u>',
                '<u>text_b</u>',
                '<u>text_c</u>'
                )
             )
--where column_value not in (select <u>verify_column</u> from <u>verify_table</u>)         --check if value is not in the table
</pre>