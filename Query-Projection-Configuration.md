Query projection supports a subset of regular mapping [configuration](Configuration). Anything applicable configured using the [static](Static-vs-Instance-Mappers) `Mapper.WhenMapping` API or the instance `mapper.WhenMapping` API will be used in query projections.

For example:

```C#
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