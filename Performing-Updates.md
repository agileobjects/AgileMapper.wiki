Update an object's members with values from another using:

```C#
Mapper.Map(customerViewModel).Over(customer);
```

When updating a collection, objects are matched by id. For example:

```C#
var source = new[]
{
    new CustomerViewModel { Id = 1,    Name = "Rod" },
    new CustomerViewModel { Id = 2,    Name = "Jane" },
    new CustomerViewModel { Id = null, Name = "Freddy" }
};
var target = new[]
{
    new Customer { CustomerId = 2, Name = "Zippy" },
    new Customer { CustomerId = 1, Name = "Bungle" }
};
Mapper.Map(source).Over(target);
```

In this case:

* `source[0]` will be matched `target[1]`, so `target[1].Name` will be updated to "Rod"
* `source[1]` will be matched `target[0]`, so `target[0].Name` will be updated to "Jane"
* `source[2]` has no match in the target collection, so a new `Customer` will be added with `CustomerId` set to `null` and `Name` set to `Freddy`