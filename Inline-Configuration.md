To supply some or all of a configuration inline - at the point the mapping is performed - use:

```C#
var dto = mapper
    .Map(product).ToANew<ProductDto>(cfg => cfg
        .Map((p, d) => p.Spec).To(d => d.Specification));
```

To supply multiple lines of configuration, use:

```C#
var dto = mapper
    .Map(product).ToANew<ProductDto>(cfg => cfg
        .Map((p, d) => p.Spec).To(d => d.Specification)
        .And
        .Map((p, d) => p.Price).To(d => d.Cost));

// Or if you prefer:
var dto = mapper
    .Map(product).ToANew<ProductDto>(
        cfg => cfg.Map((p, d) => p.Spec).To(d => d.Specification),
        cfg => cfg.Map((p, d) => p.Price).To(d => d.Cost));
```