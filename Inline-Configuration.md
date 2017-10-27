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

Inline configuration can be supplied via the [static](Static-vs-Instance-Mappers) or [instance](Static-vs-Instance-Mappers) APIs.

### Side Effects

The first time an inline-configured mapping is performed, the mapper's configuration is cloned and combined with the the configuration you supply. The combined configuration is then cached.

Finding the combined configuration for subsequent mappings incurs a small performance penalty.