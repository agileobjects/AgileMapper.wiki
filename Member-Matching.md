By default, source members will be matched to compatibly-typed target members by name. For example:

    public class CustomerViewModel
    {
        public string Name { get; set; }
        public string Id { get; set; }
        public string AddressLine1 { get; set; }
    }

    public class Customer
    {
        public string Name { get; set; }
        public Guid CustomerId { get; set; }
        public Address Address
        {
            public string Line1 { get; set; }
        }
    }

In a mapping from a `CustomerViewModel` to a `Customer`:

 - `CustomerViewModel.Name` will be mapped to `Customer.Name`
 - The `CustomerViewModel.Id` string will be [parsed](https://github.com/agileobjects/AgileMapper/wiki/Type-Conversion) and mapped to the `Customer.CustomerId` Guid
 - `Customer.Address` will be populated with a new `Address` instance if one does not already exist
 - `CustomerViewModel.AddressLine1` will be mapped to `Customer.Address.Line1`