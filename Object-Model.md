## Object Model

Aggregator exposes three predefined variables to your rules:

 - `self` as the pivot for all computation.
 - `store` to access the entire set of work items.
 - `logger` to add a trace message to the log output

We will refer the TeamCollection containing the `self` work item as the *current* Collection. 


## _self_ predefined variable

Represents the work item that triggered the rule and corresponds to the `IWorkItemExposed` interface.

### Fields

You can access the [Fields](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.aspx) collection using either syntax:
```
self.Field["field_name"]
```
or simply
```
self["field_name"]
```

Prefer using Reference names e.g. `System.Title`.

For numeric and dates you may prefer using
```
var num = self.GetField<int>("field_name", 42);
```
for other type of fields we suggest to use the following syntax
```
var str = self["field_name"]?.ToString();
```

The Aggregator `Field` exposes the following properties:
 * [`Name`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.name.aspx)
 * [`ReferenceName`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.referencename.aspx)
 * [`Value`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.value.aspx)
 * [`Status`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.status.aspx)
 * [`OriginalValue`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.originalvalue.aspx)
 * [`DataType`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.fielddefinition.systemtype.aspx)



### Parent property
Helper property to navigate a work item's parent in the Parent-Child hierarchy. Applies to any work item object.

```
self.Parent["System.Title"]
```

### Children property
Helper property to navigate a work item's children in the Parent-Child hierarchy.

```
foreach (var child in self.Children)
{
   if (child.TypeName == "Bug")
   {
      //...
   }
}
```

### HasParent / HasChildren / HasRelation methods
Helper methods to avoid referencing null properties. Applies to any work item object.
```
if (self.HasParent()) {
   self.Parent["System.Title"] = "*** " + self.Parent["System.Title"];
}
```
Always prefer the Immutable name of the Link Type, e.g. `System.LinkTypes.Hierarchy-Reverse` instead of `Parent` in 
`HasRelation`.
You can use the pre-defined `WorkItemImplementationBase.ChildRelationship` and `WorkItemImplementationBase.ParentRelationship`.

### AddWorkItemLink methods
Add a link to another work item.
```
var parent = self;
if (!self.HasChildren())
{
    var child = store.MakeNewWorkItem((string)parent["System.TeamProject"], "Task");
    child["Title"] = "Task auto-generated for " + parent["Title"];
    child.AddWorkItemLink(parent, WorkItemImplementationBase.ParentRelationship);
}
```
You can use the pre-defined `WorkItemImplementationBase.ChildRelationship` and `WorkItemImplementationBase.ParentRelationship`.

### AddHyperlink method
Add an hyperlink to an URL.
```
self.AddHyperlink("https://github.com/tfsaggregator/tfsaggregator", "Automatically added");
```

### History and related properties
`self` offers the [`History`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.history.aspx) [RevisedDate](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.reviseddate.aspx) and [Revision](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.revision.aspx) properties.

In addition, the `LastRevision` property offers access to previous Fields values. 

### Miscellaneous

The [`IsValid`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.isvalid.aspx) method is important to check is you set some invalid field value on a work item.

You can get the [`Id`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.id.aspx) and [`TypeName`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitemtype.name.aspx) of a work item

<!--
    // state helpers; must be on interface to work on WorkItemLazyReference
    void TransitionToState(string state, string comment);
-->


## _store_ predefined variable

Represents the current Collection's Work Items and corresponds to the `IWorkItemRepositoryExposed` interface.
It exposes only two methods `GetWorkItem` and `MakeNewWorkItem`.

### GetWorkItem method

Retrieves a work item from the current Collection by ID.

```
var myWorkitem = store.GetWorkItem(42);
```

### MakeNewWorkItem methods
Add a new WorkItem to current Collection.

```
var newWorkItem = store.MakeNewWorkItem(self, "Bug");
```

This syntax will create the new work item in the same TeamProject as `self`.  

```
var newWorkItem = store.MakeNewWorkItem("MyProject", "Bug");
```

Using this overload, you can specify the TeamProject.

Both methods require specifying the new work item's type.

The new work item Fields have default values; it is not committed to the database until all the rules have fired and Aggregator returns control to TFS.

<!--
### GetGlobalList method
Retrieves the collection of items for the named Global List.

```
var items = store.GetGlobalList("Aggregator - UserParameters");
```

> The global list name must be unique per-collection.
-->



## _logger_ predefined variable

Allows to add a trace message to the log output via the `Log` method.
It works like `Console.WriteLine`, accepting a format string followed by optional arguments.
If you do not specify the importance, the message will be logged at `Verbose` level.

### Examples

```
logger.Log("Hello, World from {1} #{0}!", self.Id, self.TypeName);

logger.Log(Warning, "Unexpected work item state!");
```


## Fluent Queries

You can get work items related using the utility methods to build a query. Applies to any work item object.

 - `WhereTypeIs` filters on work item type
 - `AtMost` depth of search, i.e. maximum number of links to follow
 - `FollowingLinks` filters on link type

It is particularly useful for traversing many links.

### Example

```
var tests = self.FollowingLinks("Tested-By").WhereTypeIs("Test Case");
foreach (var test in tests)
{
   if (test["Microsoft.VSTS.Common.Severity"] == "1 - Critical") {
      // do something
   }
}
```

## Linq

You can use Linq queries on these collections:
 - `Children`
 - `Fields`

### Example

Roll-up code
```
var totalEffort = self.Parent.Children.Where(child => child.TypeName == "Task").Sum(child => child.GetField("TaskEffort", 0));
```
______

Previous topic: [Scripting Rules](Scripting)
Next topic: [Examples of Policies](Policy-Examples)