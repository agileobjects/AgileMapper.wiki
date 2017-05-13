By default, the mapper looks for derived types in the assembly in which the base type is declared. If there are other assemblies in which it should look, use:

```C#
Mapper.WhenMapping.LookForDerivedTypesIn(
    typeof(DerivedType1).Assembly,
    typeof(DerivedType2).Assembly);
```