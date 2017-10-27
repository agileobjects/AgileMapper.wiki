There are several ways of configuring a custom data source for a target member.

A source member:

```C#
Mapper.WhenMapping
    .From<ProductDto>()          // Apply to ProductDto mappings
    .To<Product>()               // Apply to Product creation, updates and merges
    .Map(ctx => ctx.Source.Spec) // ctx.Source is the ProductDto
    .To(p => p.Specification);   // p is the Product
```

A source expression (in this example supplied [inline](Inline-Configuration)):

```C#
// Source, target and mapping types are implicit from the mapping:
Mapper
    .Map(productDto).ToANew<Product>(cfg => cfg
        .Map(ctx => "$" + ctx.Source.Price) // ctx.Source is the ProductDto
        .To(p => p.Price));                 // p is the Product    
```

A constant value:

```C#
Mapper.WhenMapping
    .From<ProductDto>()        // Apply to ProductDto mappings
    .OnTo<Product>()           // Apply to Product merges only
    .Map("Company ABC")        // Always the same value
    .To(p => p.CompanyName);   // p is the Product
```

The result of a function call ([inline](Inline-Configuration)):

```C#
Func<ProductDto, Product, string> companyNameFactory = 
    (dto, p) => dto.ManufaturerName + " Ltd";

// Source, target and mapping types are implicit from the mapping:
Mapper
    .Map(productDto).ToANew<Product>(cfg => cfg
        .Map(companyNameFactory)  // Map the factory function result
        .To(p => p.CompanyName)); // p is the Product
```

Any of these methods can be configured to be conditional:

```C#
Mapper.WhenMapping
    .From<ProductDto>()                 // Apply to ProductDto mappings
    .ToANew<Product>()                  // Apply to Product creation only
    .If((dto, p) => dto.CompanyId == 0) // Apply only if CompanyId is 0
    .Map("No-one")                      // Always the same value
    .To(p => p.CompanyName);            // p is the Product
```

And in an [inline](Inline-Configuration) example:

```C#
Mapper
    .Map(productDto).ToANew<Product>(cfg => cfg
        .If((dto, p) => dto.CompanyId == 0) // Apply only if CompanyId is 0
        .Map("No-one")                      // Always the same value
        .To(p => p.CompanyName);            // p is the Product
```