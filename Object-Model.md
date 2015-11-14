## Object Model

Aggregator exposes three predefined variables to your rules:

 - [`self`](self-Object) as the pivot for all computation.
 - [`store`](store-Object) to access the entire set of work items.
 - [`logger`](logger-Object) to add a trace message to the log output

We will refer the TeamCollection containing the `self` work item as the *current* Collection. 

______

Previous topic: [Scripting Rules](Scripting)
Next topic: [Examples of Policies](Policy-Examples)