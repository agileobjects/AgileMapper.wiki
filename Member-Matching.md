By default, source members will be matched to [compatibly-typed](https://github.com/agileobjects/AgileMapper/wiki/Type-Conversion) target members by name. Writable fields and properties and single-parameter methods prefixed with 'Set' are targeted by default. Members prefixed with 'Get' are matched without the prefix. Target members with no compatible source member are ignored. For example:

```C#
public class CustomerViewModel
{
    public string Name { get; set; }
    public string Id { get; set; }
    public string AddressLine1 { get; set; }
    public byte[] Data { get; set; }
}

public class Customer
{
    public string Name;
    public Guid CustomerId { get; set; }
    public Address Address
    {
        public string Line1 { get; set; }
    }
    public void SetData(DateTime value) {}
}
```

When mapping `CustomerViewModel` to `Customer`:

 - `Customer.Name` will be populated using `CustomerViewModel.Name`
 - The `Customer.CustomerId` Guid will be populated using the [parsed](https://github.com/agileobjects/AgileMapper/wiki/Type-Conversion) `CustomerViewModel.Id` string
 - `Customer.Address` will be populated with a new `Address` instance if one does not already exist
 - `Customer.Address.Line1` will be populated using `CustomerViewModel.AddressLine1`
 - `Customer.SetData(DateTime value)` will be ignored, because `CustomerViewModel.Data` is a `byte[]`, which cannot be parsed to a `DateTime`

