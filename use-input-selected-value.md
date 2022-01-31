#### wanted outcome
before submitting the page,  when selected an employee, another field _manager_ will immediately display the manager name.  
whenever the selection changes, the field _manager_ changes accordingly.
the changes is expected 

#### method 1: apex item
* employee field >> dynamic actions: when item changes
  * <b>action:</b> <code>set value</code>
  * <b>item to submit:</b> <code>_employee_ field</code>
  * *Security >> Session State Protection: <code>unrestricted</code>  
    _otherwise, error: ORA-20987 APEX - Attempt to save item P2_EMPLOYEE in session state during show processing._

#### method 2: javascript parameter
* <code>$v("P6_TASK_PIC_ID")</code>