Query projection supports a subset of the regular mapping [configuration](Configuration). Anything applicable configured using the [static](Static-vs-Instance-Mappers) `Mapper.WhenMapping` API or the instance `mapper.WhenMapping` API will also be used in query projections.

For example:

```C#
// Configured on the default mapper, via the static API:
Mapper.WhenMapping
    .From<Product>()           // Apply to Product mappings
    .To<ProductDto>()          // Apply to all ProductDto mappings
    .Map((p, dto) => p.Spec)   // Map Product.Spec
    .To(p => p.Specification); // To ProductDto.Specification

// Using an EF Core DbContext;
// Product.Spec will be projected to ProductDto.Specification:
var productDtos = await context
    .Products
    .Project().To<ProductDto>()
    .ToArrayAsync();
```

In this case, the `Product.Spec` -> `ProductDto.Specification` custom [member value](Configuring-Member-Values) will be used in the projection because both the configuration and projection are performed using the default mapper.

Because projections are performed by [IQueryProvider](https://docs.microsoft.com/en-us/dotnet/api/system.linq.iqueryprovider)s, only the following configuration options are applied:

- Custom [member values](Configuring-Member-Values), as above

- Custom [constructor arguments](Configuring-Constructor-Arguments)

- Custom [naming patterns](Configuring-Member-Name-Patterns)

- To-String [formatting](To-String-Formatting)

- Enum [pairing](Enum-Mapping#configuring-enum-pairs)

- [Ignored](Ignoring-Target-Members) members

- Object [factories](Configuring-Object-Construction)

- Null [mapping results](Null-Results)

In each case, it is up to you to provide values your IQueryProvider can support.