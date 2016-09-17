Mapping execution plans have two uses:

### Caching mapping execution plans

To cache an execution plan, use:

```C#
Mapper.GetPlanFor<PersonViewModel>().ToANew<Person>();
```

By default, executions plans are created and cached the first time two types of objects are mapped - this is a [relatively] expensive operation, so if you'd like to choose when to incur the cost (on app start-up, for example), you can use a set of calls like the above to do so.

### Viewing mapping execution plans

To view a plan, assign the result of the call to a variable and view it in the debugger:

```C#
var plan = Mapper.GetPlanFor<PersonViewModel>().ToANew<Person>();
```

Which in this case, looks like this:

![An example mapping plan](https://gwb.blob.core.windows.net/mrsteve/Style-images-placeholder_173352/MappingPlan_2070785600.gif)

Viewing a plan can help you:

- See what will and won't be mapped
- See how your configuration will be applied
- Chase down any unexpected behaviour