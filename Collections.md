The following collection types are supported out of the box:

- Arrays
- `IEnumerable`
- `IEnumerable<T>`
- `ICollection`
- `ICollection<T>`
- `Collection<T>`
- `IList<T>`
- `List<T>`

Generic `List<T>` instances are created for interface-type properties. If a property is already populated with something other than an array, the existing object will be reused.