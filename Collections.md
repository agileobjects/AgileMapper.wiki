The following collection types are supported out of the box:

- Arrays
- `IEnumerable`
- `IEnumerable<T>`
- `ICollection`
- `ICollection<T>`
- `Collection<T>`
- `IList<T>`
- `List<T>`

Generic `List<T>` instances are created for interface-type members. If a member is already populated with something other than an array, the existing object will be reused.

[Updates](/agileobjects/AgileMapper/wiki/Performing-Updates) and [merges](/agileobjects/AgileMapper/wiki/Performing-Merges) of object collections are performed in an id-aware manner.