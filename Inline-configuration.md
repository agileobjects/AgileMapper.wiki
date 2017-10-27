To supply some or all of a configuration inline - at the point the mapping is performed - use:

```C#
var dto = mapper
    .Map(product).ToANew<ProductDto>(cfg => cfg
        .Map((p, d) => p.Spec).To(d => d.Specification));
```