AgileMapper has extensive support for mapping from Dictionaries. By default:

* Only dictionaries with string keys are supported
* Dictionary keys must match target member names exactly, ignoring case (configurable)
* Parent and child member names are matched to dictionary keys separated with a dot (configurable)
* Enumerable elements are matched to dictionary keys by their index inside square brackets (configurable)

## Default Behaviour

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