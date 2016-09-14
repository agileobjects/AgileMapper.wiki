Configure a custom factory for a particular type using:

```C#
Mapper.WhenMapping
    .InstancesOf<Customer>()
    .CreateUsing(ctx => new Customer
    {
        Number = ctx.EnumerableIndex
    });
```

Configure a custom factory for a particular type when mapping between particular types using:

```C#
Mapper.WhenMapping
    .From<PersonViewModel>()
    .To<Customer>()
    .CreateInstancesUsing((pvm, c, i) => new Customer
    {
        Number = i
    });
```