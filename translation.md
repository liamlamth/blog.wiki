#### build-in translation
* a contributor have already made a translation collection, but some of the translations are still incomplete (zh-cn)
  http://translate-apex.com/apex/
* to add manual translation, follow below step:

1. check translation table to find the translate text.  
   e.g. searching message_text with the display value in frontend
   <pre>
   select translatable_message,          ### the id
          message_text,                  ### the display value
          is_js_message                  ### used in javascript
   from apex_application_translations
   </pre>
2. edit application language
   <pre>
   shared component >> [globalization] globalization attributes >> application primary language
   </pre>
3. add translation against each translatable word
   <pre>
   shared component >> [globalization] text messages
   </pre>
   <pre>
   name:                  step 1 translatable_message
   language:              step 2 selection
   used in javascript:    step 1 is_js_message
   text:                  translation output
   </pre>