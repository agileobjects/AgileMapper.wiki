AgileMapper has extensive support for mapping from Dictionaries. Out of the box:

* Only dictionaries with string keys are supported
* Dictionary keys must match target member names exactly, ignoring case ([configurable](#configuring-keys))
* Parent and child member names are matched to dictionary keys separated with a dot (configurable)
* Enumerable elements are matched to dictionary keys by their index inside square brackets (configurable)
* Dictionaries can contain all or a mixture of value type values, collections and complex types - anything with a matching key is used
* Target members with no matching key in the dictionary are ignored

### Default Behaviour

For example, the following target type:

```C#
public class ContactDetails
{
    public string Name { get; set; }
    public string[] PhoneNumbers { get; set; }
    public IEnumerable<Address> Addresses { get; set; }
}
public class Address
{
    public int HouseNumber { get; set; }
    public string StreetName { get; set; }
}
```

...can be mapped from the following source dictionary:

```C#
var source = new Dictionary<string, string>
{
    ["Name"] = "Steve",
    ["PhoneNumbers[0]"] = "01234 567890",
    ["PhoneNumbers[1]"] = "07890 654321",
    ["PhoneNumbers[2]"] = "01234 987654",
    ["Addresses[0].HouseNumber"] = "123",
    ["Addresses[0].StreetName"] = "Dictionary Street"
};

var contactDetails = Mapper.Map(source).ToANew<ContactDetails>();
```

The `contactDetails` variable has:

* `Name` set to 'Steve'
* `PhoneNumbers` set to a new, 3-element string array containing:
    * "01234 567890"
    * "07890 654321" and
    * "01234 987654"
* `Addresses` set to a new, 1-element `List<Address>` containing an `Address`:
    * With `HouseNumber` set to '123' ([parsed](/agileobjects/AgileMapper/wiki/Type-Conversion) from the string)
    * With `StreetName` set to "Dictionary Street"

### Configuring Keys

If your source dictionary keys don't match target member names, you can configure full keys or member name key parts to use instead. For example, this source dictionary:

```C#
var source = new Dictionary<string, string>
{
    ["ContactName"] = "Steve",
    ["PhoneNums[0]"] = "01234 567890",
    ["PhoneNums[1]"] = "07890 654321"
};
```

...can be configured to map to a `ContactDetails` object like so:

```C#
Mapper.WhenMapping
    .FromDictionaries
    .To<ContactDetails>()
    .MapKey("ContactName")      // Map the full key 'ContactName'
    .To(cd => cd.Name)          // ...to ContactDetails.Name
    .And
    .MapMemberName("PhoneNums") // Map the key part 'PhoneNums'
    .To(cd => cd.PhoneNumbers); // ...to ContactDetails.PhoneNumbers
```

## Configuring Separators