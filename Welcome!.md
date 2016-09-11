AgileMapper is a zero-configuration, highly-configurable, portable object-object mapper with viewable execution plans. It performs deep clones, id-aware updates and merges, and can be used via a static or instance API.

[Available via NuGet](https://www.nuget.org/packages/AgileObjects.AgileMapper) and licensed with the [MIT licence](https://github.com/agileobjects/AgileMapper/blob/master/LICENCE.md), you can install it via the [package manager console](https://docs.nuget.org/consume/package-manager-console):

    PM> Install-Package AgileObjects.AgileMapper

[![NuGet version](https://badge.fury.io/nu/AgileObjects.AgileMapper.svg)](https://badge.fury.io/nu/AgileObjects.AgileMapper)

## Basic Use

### Deep Cloning

Deep-clone an object using:

```C#
var clonedCustomer = Mapper.Map(customerToBeCloned).ToANew<Customer>();
// Or, if you prefer:
var clonedCustomer = Mapper.Clone(customerToBeCloned);
```

### Updating

Overwrite all property values on one object with values from another using:

```C#
Mapper.Map(customerViewModel).Over(customer);
```

### Merging

Overwrite only unpopulated property values on an object with values from another using:

```C#
Mapper.Map(customerViewModel).OnTo(customer);
```

### View a Mapping Execution Plan

View the execution plan to see how the mapper will map two types of objects; this also caches the mapping plan, so you can choose when to incur the cost of figuring it out. Use:

```C#
// For deep cloning:
var mappingPlan = Mapper.GetPlanFor<Customer>().ToANew<CustomerViewModel>();
// For updates:
var mappingPlan = Mapper.GetPlanFor<Customer>().Over<CustomerViewModel>();
// For merges:
var mappingPlan = Mapper.GetPlanFor<Customer>().OnTo<CustomerViewModel>();
```