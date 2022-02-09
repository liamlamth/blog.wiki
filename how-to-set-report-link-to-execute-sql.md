#### outcome
allow user click a row level link to execute plsql with row attribute
e.g. approve request row button to update status = 'APPROVED'

#### action
<pre>
1. setup link item property >> link >> target: URL
   javascript:$.event.trigger('APPROVE_REQUEST', [['#ID#']]);    ### multiple value: [['#ID#',#ITEM2#]]
2. setup variable item 'REQUEST_ID'
3. setup dynamic action
   3.1 <b><u>when</u></b>
       event:                   custom
       custom event:            APPROVE_REQUEST
       select type:             JavaScript Expression
       javascript expression:   document
   3.2 <b><u>action 1</u></b>
       action:                  set value
       set type:                JavaScript Expression
       javascript expression:   this.data[0]                     ### multiple value: this.data[1]...
       affected elements:       <u>P3_REQUEST_ID</u>
       fire on initialization:  off
   3.3 <b><u>action 2</u></b>
       action:                  execute server-side code
       language:                PL/SQL
       item to submit:          <u>P3_REQUEST_ID</u>
   3.4 <b><u>action 3</u></b>
       action:                  clear
       item(s):                 <u>P3_REQUEST_ID</u>
   3.5 <b><u>action 4</u></b>
       action:                  refresh
       region:                  <u>report name</u>
</pre>