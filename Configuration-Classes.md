Multiple, dedicated configuration classes can be created by deriving from the abstract `MapperConfiguration` base class. `MapperConfiguration` provides the same configuration methods as the configuration API, and exposes services you inject.

### Configuration and Caching

Mapper configuration is set up by implementing the abstract `Configure` method:

```C#
public class ProductMappingConfiguration : MapperConfiguration
{
    protected override void Configure()
    {
        WhenMapping
            .From<ProductDto>()
            .To<Product>()
            .Map((dto, p) => dto.Spec)
            .To(p => p.Specification)
            .And
            .Ignore(p => p.Price, p => p.CatNum);

        GetPlansFor<Product>().To<ProductDto>();
    }
}
```

### Applying Configurations

Mapper configuration classes can be discovered and applied in various ways.

To apply a particular `MapperConfiguration` Type, supply it explicitly:

```C#
Mapper.WhenMapping
    .UseConfigurations.From<ProductMappingConfiguration>();
```

To apply all `MapperConfiguration` Types from an Assembly, supply a Type from that Assembly:

```C#
Mapper.WhenMapping
    .UseConfigurations.FromAssemblyOf<Product>();
```

