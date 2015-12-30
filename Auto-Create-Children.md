# Example: Auto-Create Children
*Process template:* Any

```
<!-- WorkItems -->
<rule name="NewTask"
      appliesTo="Bug">
    <![CDATA[
    var parent = self;
    if (!self.HasChildren())
    {
        // use self to pass in the Team Project Context
        var child = store.MakeNewWorkItem(self, "Task");
        child["Title"] = "Task auto-generated for " + parent["Title"];
  
        // use the name of the relationship or one of the pre-defined static values
        child.AddWorkItemLink(parent, WorkItemImplementationBase.ParentRelationship);
        // child.AddWorkItemLink(parent, "parent"); //should also work
    }
    ]]>
</rule>
```

See also:
 * https://github.com/tfsaggregator/tfsaggregator/blob/master/UnitTests.Core/ConfigurationsForTests/NewObjects.policies