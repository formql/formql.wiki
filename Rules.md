### Overview
Rules are a set of expressions that control the state of each component in the form. 

### Rule Types
FormQL comes with 4 types of rule, they 
* **Calculated Field**: this rule calculates a component value based on a static or dynamic value. Static being a fix value (e.g. the value of a field to be always `true`) and a dynamic value is a rule that depends on another values (e.g. contact.firstName + " " + contact.lastName). It's recommended that components that use this rule should also be read only
* **Hidden**: this rule hides the component if the condition expression evaluates to true.
* **Read Only**: makes the component read only if the condition expression evaluates to true.
* **Required**: makes the component required if the condition expression evaluates to true. There is also the ability to write an error message that will be displayed when the form is validated and the field is not populated.

### Condition Expression 
The expression used on every rule is a JavaScript expression that gets evaluated against the data imputed in the form. When modifying the rules in the FormQL Editor, the rules are evaluated in real time and the result shown below the expression