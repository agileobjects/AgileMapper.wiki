Target members which have no [matching](/agileobjects/AgileMapper/wiki/Member-Matching), [compatible](/agileobjects/AgileMapper/wiki/Type-Conversion) source member are ignored by default, but you can also tell a mapper to ignore members which would usually be mapped. For example:

```C#
public class OrderDto
{
    public int Id { get; set; }
}

public class Order
{
    public int? Id { get; set; }
    public DateTime DateCreated { get; set; }
}
```

`Order.DateCreated` will be ignored because `OrderDto` has no matching member, but out of the box the `Id` property will be updated. You can stop this using:

```C#
Mapper.WhenMapping
    .From<OrderDto>()   // Optional; only ignore when mapping from OrderDto
    .To<Order>()        // Apply the ignore to Order creation, updates and merges
    .Ignore(o => o.Id); // Ignore the Order.Id property
```

Multiple fields can be ignored with a single configuration, and ignores can be made conditional:

```C#
Mapper.WhenMapping
    .From<OrderDto>()            // Only ignore when mapping from OrderDto
    .Over<Order>()               // Apply the ignores to Order updates only
    .If((dto, o) => dto.Id == 0) // Apply the ignores if OrderDto.Id is 0
    .Ignore(
        o => o.Id,
        o => o.DateCreated);     // Ignore Order.Id and Order.DateCreated
```