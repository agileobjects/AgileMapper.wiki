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

Finding the combined configuration for subsequent mappings incurs a [very] small performance penalty. For example, in the following mapping:

```C#
public class Product
{
    public string Spec { get; set; }
    public double Price { get; set; }
}

public class ProductDto
{
    public string Specification { get; set; }
    public double Cost { get; set; }
}

var dto = mapper
    .Map(new Product { Spec = "This is the spec!", Price = 99.99 })
    .ToANew<ProductDto>(cfg => cfg
        .Map((p, d) => p.Spec).To(d => d.Specification)
        .And
        .Map((p, d) => p.Price).To(d => d.Cost))
```

...examining the supplied specification and retrieving the cached configuration takes approximately 0.02 milliseconds. Over the course of 1 million mappings (**ie**: 1 million calls to `.Map()`, not one call to `.Map()` with 1 million objects), that adds up to a total delay of 20 seconds. This should be considered if mapping performance is a priority concern.