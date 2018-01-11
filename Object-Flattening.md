AgileMapper automatically performs regular flattening mappings, for example:

```C#
class Address
{
    string Line1 { get; set; }
    string Line2 { get; set; }
}

class Customer
{
    string Name { get; set; }
    Address Address { get; set; }
}

class CustomerViewModel
{
    string Name { get; set; }
    string AddressLine1 { get; set; }
    string AddressLine2 { get; set; }
}
```

...but it can also perform specialised flattening mappings, for example:

```C#
var customerDictionary = Mapper.Flatten(customer).ToADictionary()
```