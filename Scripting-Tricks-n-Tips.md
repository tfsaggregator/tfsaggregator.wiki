## Field can be null

Style #1
```
(double)(self.Parent["Microsoft.VSTS.Scheduling.OriginalEstimate"] ?? 0d)
```
notice the parentheses and the cast.

Style #2
```
self.Parent.GetField<double>("Microsoft.VSTS.Scheduling.OriginalEstimate", 0d)
```
use the `GetField` helper function.

Style #3

```
var parentField = self.Parent["Microsoft.VSTS.Scheduling.OriginalEstimate"];
if (parentField.Status == FieldStatus.Valid) {
  parentField.Value += (double)self["Microsoft.VSTS.Scheduling.OriginalEstimate"];
}
```
notice that parent field is left untouched is it has no value.



## Pick children satisfying condition

```
var child in self.Children.Where(
   child => child.Field.Any(
      field => field.ReferenceName == "Custom.Product")
);
```



## Using Linq to Aggregate

```
<rule name="RollupTask" appliesTo="Task"><![CDATA[
if (self.HasParent())
{
    var parent = self.Parent;
    parent["Microsoft.VSTS.Scheduling.CompletedWork"] = parent.Children.Sum(task => task.GetField<double>("Microsoft.VSTS.Scheduling.CompletedWork", 0d));
    parent["Microsoft.VSTS.Scheduling.RemainingWork"] = parent.Children.Sum(task => task.GetField<double>("Microsoft.VSTS.Scheduling.RemainingWork", 0d));
    parent["Microsoft.VSTS.Scheduling.OriginalEstimate"] = parent.Children.Sum(task => task.GetField<double>("Microsoft.VSTS.Scheduling.OriginalEstimate", 0d));
}
]]></rule>
```



## History field

the history field always appends a new message

This code causes an infinite loop (stopped by the 
```
self.History = "Hello";
```

### Some background information

The TFS aggregator only updates a work item if any field has changed by its calculations. If the calculations yield the same value as last time, the work item is considered clean and no new revision is created.

The History field is a strange kind of field, it always being empty, unless you've added a new value to it while processing. Therefore, setting the history field to anything other than `string.Empty` or `null` will cause a workitem to be saved.

Whenever a workitem is saved, the TFS Aggregator triggers again. This is by design and allows for cascading rules. It's also why we've recently added a rate limiter. Normally the same set of rules triggers again, all calculations yield the same value and that breaks the loop that would otherwise be created.

*Except* when a rule always sets the value of the history field. As it was **empty** when we started calculating and is now **not empty** it will cause the work item to be saved.

To prevent this from happening there are a few things you can do:

 1. Before setting the History field, check the `.IsDirty` property of the work item. If it's not dirty, don't add anything to the history.
 2. Iterate through the revisions of the work item to ensure that you're not adding the same comment you added last time. This causes additional database and network traffic, and is therefore less desirable.
 3. Don't store your data in the History Field, instead stick it in a custom field or use any of the pre-existing fields to store your data in. (Don't append to an existing field as that would cause the same behavior)
 4. If you're not using Impersonation, check whether the "_Changed By_" field is set to the service account and assume that the changes are not made by a human, therefore skipping the changes to the history field.

### Marker Technique

This corresponds to suggestion #2, i.e. using a Marker to distinguish between user and rule changes.

```
const string HistoryMarker = "===";

var lastRevision = self.LastRevision;
var history = lastRevision.Fields["History"];
string lastValue = (string) history.Value;

logger.Log("At revision {0} History value is '{1}'", lastRevision.Index, lastValue);

if (!lastValue.StartsWith(HistoryMarker))
{
  self.History = HistoryMarker + "Hello";
  logger.Log("Marker added");
}
```



## Numeric Deltas

### The Problem

Consider the following rule
```
self.Parent["Custom.RemainingWork"] = (double)self.Parent["Custom.RemainingWork"] + (double)self["Microsoft.VSTS.Scheduling.RemainingWork"];
```
The problem is that the parent value will be increased with every change.

If the child has a value of 5, the parent value will be increased by 5. When I change the child value from 5 to 2, the parent value will be increased be 2, but it should be decreased with 3.

The requirement is to aggregate the difference from the new value to the old value and not the raw new value only.

### A Solution

A simple way is adding an hidden field, say `Custom.PreviousRemainingWork`. The rule will become something like

```
double delta = (double)(self["Custom.PreviousRemainingWork"]??0d) - (double)(self["Microsoft.VSTS.Scheduling.RemainingWork"]??0d);
self.Parent["Custom.RemainingWork"] = (double)(self.Parent["Custom.RemainingWork"]??0d) + delta;
self["Custom.PreviousRemainingWork"] = (double)(self["Microsoft.VSTS.Scheduling.RemainingWork"]??0d);
```


