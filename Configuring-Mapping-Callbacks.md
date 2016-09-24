You can configure code to be executed at specific points in a mapping. For example:

Before mapping of a specified type begins:

```C#
mapper.WhenMapping
    .To<Customer>() // Apply to Customer creation, updates and merges
    .Before
    .MappingBegins
    .Call(ctx => Console.WriteLine(
        "Mapping customer " + ctx.Target.CustomerId));
```