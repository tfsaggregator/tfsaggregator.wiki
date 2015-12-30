# Example: Auto-open, Auto Close
*Process template:* Any

```
    <!-- WorkItems -->
    <rule name="NewTask"
          appliesTo="Bug">
        <![CDATA[
        var parent = self;
        if (!self.HasChildren())
        {
            var child = store.MakeNewWorkItem(self, "Task");
            child["Title"] = "Task auto-generated for " + parent["Title"];
            child.AddWorkItemLink(parent, WorkItemImplementationBase.ParentRelationship);
            // child.AddWorkItemLink(parent, "parent"); //should also work
        }
        ]]>
    </rule>
```

See also:
 * https://github.com/tfsaggregator/tfsaggregator/blob/master/UnitTests.Core/ConfigurationsForTests/NewObjects.policies