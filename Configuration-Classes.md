Multiple, dedicated configuration classes can be created by deriving from the abstract `MapperConfiguration` base class. This enables configuration to be split up and placed nearer where mapping is performed (although [inline](Inline-Configuration) is nearer).

`MapperConfiguration` provides the same configuration API, and exposes services you inject.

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

To apply all `MapperConfiguration` Types from multiple Assemblies, supply the Assemblies:

```C#
// Scan all assemblies from the AppDomain:
Mapper.WhenMapping
    .UseConfigurations.From(AppDomain.CurrentDomain.GetAssemblies());

// Scan all assemblies from the AppDomain which match the filter:
Mapper.WhenMapping
    .UseConfigurations.From(
        AppDomain.CurrentDomain.GetAssemblies(),
        assembly => assembly.FullName.Contains(nameof(MyNamespace)));
```