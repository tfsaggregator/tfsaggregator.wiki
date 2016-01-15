# Example: Auto-open, Auto Close
*Process template:* Agile

```
<rule name="AutoOpen" appliesTo="Task,Bug,User Story,Feature">
    <![CDATA[
    if ((string)self["System.State"] == "Active" && self.HasParent() && ((string)self.Parent["System.State"]) != "New")
    {
        self.Parent.TransitionToState("Active", "Auto Activated");
    }
    ]]>
</rule>
```

```
<rule name="AutoClose" appliesTo="Task,Bug,User Story,Feature">
    <![CDATA[
    if ((string)self["System.State"] == "Closed" && self.HasParent() && ((string)self.Parent["System.State"]) != "Closed")
    {
        if (self.Parent.Children.Where(child => ((string)child.Parent["System.State"]) != "Removed").All(child => ((string)child.Parent["System.State"]) == "Closed"))
        {
            self.Parent.TransitionToState("Closed", "Auto Closed");
        }
    }
    ]]>
</rule>
```