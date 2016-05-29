
Represents the current Collection's Work Items and corresponds to the `IWorkItemRepositoryExposed` interface.
It exposes these methods:
 * `GetWorkItem`
 * `QueryWorkItems`
 * `MakeNewWorkItem`
 * `GetGlobalList`

## GetWorkItem method

Retrieves a work item from the current Collection by ID.

```
var myWorkitem = store.GetWorkItem(42);
```


## QueryWorkItems method

Query TFS for a set of work items using the [WIQL](https://msdn.microsoft.com/en-us/library/bb130306(v=vs.120).aspx) language.

```
string project = (string)self["System.TeamProject"];
string wiqlQuery = "SELECT Id,Title FROM WorkItems WHERE [System.TeamProject] = '" + project + "' AND [System.WorkItemType] = 'User Story'";
var parent = store.QueryWorkItems(wiqlQuery).FirstOrDefault();
if (parent != null) {
    self.AddWorkItemLink(parent, WorkItemImplementationBase.ParentRelationship);
} else {
    logger.Log("Parent workitem not found!");
}
```


## MakeNewWorkItem methods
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

## GetGlobalList method
Retrieves the collection of items for the named Global List.

```
var items = store.GetGlobalList("Aggregator - UserParameters");
```

> The global list name must be unique per-collection.



______

Previous topic: [self](self-Object)
Next topic: [logger](logger-Object)
Up: [Objects Reference](Object-Model)