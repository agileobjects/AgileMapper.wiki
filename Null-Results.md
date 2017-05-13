To configure a condition under which a complex type mapping should return null instead of an instantiated object, use (e.g.):

```C#
Mapper.WhenMapping
    .ToANew<Address>()
    .If((o, a) => 
        string.IsNullOrWhiteSpace(a.Line1) || 
        string.IsNullOrWhiteSpace(a.Postcode))
    .MapToNull();
```

This only applies to complex type properties (e.g. Person.Address), not collection elements. Collection elements are mapped to instantiated objects rather than being left with null entries. 