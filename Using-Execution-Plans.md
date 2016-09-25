Mappings are performed by creating an [expression tree](https://msdn.microsoft.com/en-us/library/mt654263.aspx), then compiling it to a function which is cached and executing. The cached function is the mapping execution plan.

### Caching execution plans

To cache an execution plan, use:

```C#
Mapper.GetPlanFor<PersonViewModel>().ToANew<Person>();
```

By default, executions plans are created and cached the first time two types of objects are mapped - this is a [relatively] expensive operation, so if you'd like to choose when to incur the cost (on app start-up, for example), you can use a set of calls like the above to do so.

### Viewing execution plans

Viewing an execution plan can help you:

- See what will and won't be mapped
- See how your configuration is applied
- Chase down any unexpected behaviour

To view a plan, assign the result of the call to a variable and view it in the debugger:

```C#
var plan = Mapper.GetPlanFor<PersonViewModel>().ToANew<Person>();
```

In this case, the plan looks like:

![An example mapping plan](https://gwb.blob.core.windows.net/mrsteve/Style-images-placeholder_173352/MappingPlan_2070785600.gif)