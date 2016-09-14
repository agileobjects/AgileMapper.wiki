Configure a custom factory for a particular type using:

```C#
Mapper.WhenMapping
    .InstancesOf<Customer>()
    .CreateUsing(ctx => new Customer
    {
        SourceCode = ctx.Source.GetType()
    });
```