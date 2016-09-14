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

Configure a custom factory to be conditionally executed using:

```C#
Mapper.WhenMapping
    .From<CustomerViewModel>()
    .To<Customer>()
    .If((cvm, c) => vcm.Discount > 0)
    .CreateInstancesUsing((pvm, c, i) => new Customer
    {
        HasDiscount = true,
        Number = i
    });
```