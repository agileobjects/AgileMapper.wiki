The following collection types are supported by default:

- Arrays
- `IEnumerable`
- `IEnumerable<T>`
- `ICollection`
- `ICollection<T>`
- `Collection<T>`
- `IList<T>`
- `List<T>`
- [`Dictionary<string, T>`](/agileobjects/AgileMapper/wiki/Dictionary-Mapping)
- [`IDictionary<string, T>`](/agileobjects/AgileMapper/wiki/Dictionary-Mapping)

Generic `List<T>` instances are created for interface-type members. If a member is already populated with a non-readonly collection (e.g. an array), the existing object will be reused.

[Updates](/agileobjects/AgileMapper/wiki/Performing-Updates) and [merges](/agileobjects/AgileMapper/wiki/Performing-Merges) of collections of identifiable objects (i.e. Entities) are performed in an id-aware manner.

## Null Source Collections

By default, if the source collection matching a target collection is null, the target collection is populated with an empty collection. You can configure setting the target collection to null instead like this:

```C#
// Map null-source collections to null for all source
// and target types:
Mapper.WhenMapping.MapNullCollectionsToNull();

// Map null collections to null only when mapping from
// Order to OrderDto:
Mapper.WhenMapping
    .From<Order>()
    .To<OrderDto>()
    .MapNullCollectionsToNull();
```