Multiple, dedicated configuration classes can be created by deriving from the abstract `MapperConfiguration` base class. This enables configuration to be split up and placed nearer where mapping is performed (although [inline](Inline-Configuration) is nearer).

`MapperConfiguration` provides the same configuration API, and exposes services you inject.

### Configuration and Caching

Mapper configuration is set up by implementing the abstract `Configure` method:

```C#
public class ProductMappingConfiguration : MapperConfiguration
{
    protected override void Configure()
    {
        // Configure default Mapper ProductDto -> Productmapping:
        WhenMapping
            .From<ProductDto>()
            .To<Product>()
            .Map((dto, p) => dto.Spec)
            .To(p => p.Specification)
            .And
            .Ignore(p => p.Price, p => p.CatNum);

        // Cache all Product -> ProductDto mapping plans:
        GetPlansFor<Product>().To<ProductDto>();
    }
}
```

In this example the default mapper is configured - the one used via the [static](Static-vs-Instance-Mappers) Mapper API.

### Applying Configurations

`MapperConfiguration` classes can be discovered and applied in various ways.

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
// Scan all Assemblies from the AppDomain:
Mapper.WhenMapping
    .UseConfigurations.From(AppDomain.CurrentDomain.GetAssemblies());

// Scan all Assemblies from the AppDomain which match the filter -
// Assembly scanning can be expensive, so this is advisable!
Mapper.WhenMapping
    .UseConfigurations.From(
        AppDomain.CurrentDomain.GetAssemblies(),
        assembly => assembly.FullName.Contains(nameof(MyNamespace)));
```

### Injecting Services

Each of the `MapperConfiguration`-registration methods above support providing objects to make available during configuration. For example:

```C#
// Get a Dependency Injection container and a logger:
var diContainer = GetDiContainer();
var logger = GetLogger();

// Pass to configuration class registration:
Mapper.WhenMapping
    .UseConfigurations.FromAssemblyOf<Product>(diContainer, logger);
```

...the DI container and Logger are now available to the `MapperConfiguration` class via the `GetServiceOrThrow<TService>()` method:

```C#
public class MyMappingConfiguration : MapperConfiguration
{
    protected override void Configure()
    {
        // Get references to the passed services:
        var logger = GetServiceOrThrow<ILogger>();
        var diContainer = GetServiceOrThrow<IContainer>();

        // Create a new mapper for Product mapping:
        var productMapper = CreateNewMapper();

        // Configure productMapper Product -> ProductDto mapping:
        productMapper.WhenMapping
            .From<ProductDto>()
            .To<Product>()
            .Map((dto, p) => dto.Spec)
            .To(p => p.Specification);

        // Cache all Product -> ProductDto mapping plans:
        productMapper.GetPlansFor<Product>().To<ProductDto>();

        // Create a new mapper for Order mapping:
        var orderMapper = CreateNewMapper();

        // Configure orderMapper Order -> OrderDto create new mapping:
        orderMapper.WhenMapping
            .From<Order>()
            .ToANew<OrderDto>()
            .Map((o, dto) => o.Items.Sum(i => i.Cost))
            .To(dto => dto.TotalCost);

        // Cache the Order -> OrderDto create new mapping plan:
        orderMapper.GetPlanFor<Order>().ToANew<OrderDto>();

        // Register named IMapper instances with the container:
        diContainer.RegisterInstance("ProductMapper", productMapper);
        diContainer.RegisterInstance("OrderMapper", orderMapper);

        logger.LogDebug("Product and Order mapping configured and registered");
    }
}
```

`GetServiceOrThrow()` throws a `MappingConfigurationException` is the requested service Type was not passed into configuration registration; to retrieve an optional service without throwing an exception, use `GetServiceOrNull()`.