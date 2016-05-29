
Represents the work item that triggered the rule and corresponds to the `IWorkItemExposed` interface.

## Fields collection

You can access the [Fields](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.field.aspx) collection using either syntax:
```
self.Fields["field_name"]
```
Prefer using Reference names e.g. `System.Title` as they do not depend on localization and are more resilient to Process template changes.

To simply access a field value, you can use `self["field_name"]` as a shorthand for `self.Fields["field_name"].Value`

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



## Parent property
Helper property to navigate a work item's parent in the Parent-Child hierarchy. Applies to any work item object.

```
self.Parent["System.Title"]
```

## Children property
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

## HasParent / HasChildren / HasRelation methods
Helper methods to avoid referencing null properties. Applies to any work item object.
```
if (self.HasParent()) {
   self.Parent["System.Title"] = "*** " + self.Parent["System.Title"];
}
```
Always prefer the Immutable name of the Link Type, e.g. `System.LinkTypes.Hierarchy-Reverse` instead of `Parent` in 
`HasRelation`.
You can use the pre-defined `WorkItemImplementationBase.ChildRelationship` and `WorkItemImplementationBase.ParentRelationship`.


## WorkItemLinks collection
Allows access to the collection of work item links.
It offers five methods:
 * Contains
 * Filter
 * WhereMatches
 * Add
 * Remove

### WorkItemLinks.Contains
Returns `true` if work item has the specified link.

### WorkItemLinks.Filter
Returns all links matching the type.
It may be useful to search for specific relation (but see also [Fluent Queries](#Fluent_Queries)) or to remove a set of links.

```
var tests = self.WorkItemLinks.Filter("Tested By");
foreach(var link in tests) {
   if (link.Target.Id == 42) {
      self.WorkItemLinks.Remove(link);
   }
}
```
You may find the [`RemoveWorkItemLinks`](RemoveWorkItemLinks_method) method more simple to use.

### WorkItemLinks.WhereMatches
Similar to `Filter` accept the `*` wildcard.

### WorkItemLinks.Add
Adds the specified link.
You may find the [`AddWorkItemLink`](#AddWorkItemLink_methods) method more simple to use.

### WorkItemLinks.Remove
Remove the specified link.

```
var tests = self.WorkItemLinks.Filter("Tested By");
foreach(var link in tests) {
   if (link.Target.Id == 42) {
      self.WorkItemLinks.Remove(link);
   }
}
```
You may find the [`RemoveWorkItemLinks`](RemoveWorkItemLinks_method) method more simple to use.


## AddWorkItemLink methods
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

> Prefer using the Immutable name of a Link Type, e.g. `System.LinkTypes.Hierarchy-Reverse`.

## RemoveWorkItemLink method
Remove the work item link of the specified `linkTypeName` referencing the specified work item.

> Prefer using the Immutable name of a Link Type, e.g. `System.LinkTypes.Hierarchy-Reverse`.

## RemoveWorkItemLinks method
Remove all the work item links of the specified `linkTypeName`.

> Prefer using the Immutable name of a Link Type, e.g. `System.LinkTypes.Hierarchy-Reverse`.

## AddHyperlink method
Add an hyperlink to an URL with optional comment.
```
self.AddHyperlink("https://github.com/tfsaggregator/tfsaggregator", "Automatically added");
```

## History and related properties
`self` offers the [`History`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.history.aspx) [RevisedDate](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.reviseddate.aspx) and [Revision](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.revision.aspx) properties.

In addition, the `LastRevision` property offers access to latest Fields values. While `PreviousRevision` and `NextRevision` can be used to traverse the history of the workitem.

Please read the information at [History field](History-Field).

## Miscellaneous properties

The [`IsValid`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.isvalid.aspx) method is important to check is you set some invalid field value on a work item.

You can get the [`Id`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitem.id.aspx) and [`TypeName`](https://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.workitemtracking.client.workitemtype.name.aspx) of a work item

<!--
    // state helpers; must be on interface to work on WorkItemLazyReference
    void TransitionToState(string state, string comment);
-->


## Fluent Queries

You can get a set of related work items using the following utility methods to build a query. They applies to any work item object.

 - `WhereTypeIs` filters on work item type
 - `AtMost` depth of search, i.e. maximum number of links to follow
 - `FollowingLinks` filters on link type

It is particularly useful for traversing many links levels.

### Example

```
var tests = self.FollowingLinks("Microsoft.VSTS.Common.TestedBy-Forward").WhereTypeIs("Test Case");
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

Next topic: [store](store-Object)
Up: [Objects Reference](Object-Model)