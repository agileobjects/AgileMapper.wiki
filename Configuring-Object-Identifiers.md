Objects are identified during collection [updates](/agileobjects/AgileMapper/wiki/Performing-Updates) and [merges](/agileobjects/AgileMapper/wiki/Performing-Merges) using members with the following names:

* `Id`
* `<Type name>Id`
* `Identifier`
* `<Type name>Identifier`

You can configure an object to be uniquely identified with a different member using:

```C#
Mapper.WhenMapping
    .InstancesOf<NamedCustomer>() // Apply to NamedCustomer mappings
    .IdentifyUsing(c => c.Name);  // Identify using NamedCustomer.Name
```