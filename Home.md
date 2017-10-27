## Overview

AgileMapper is a zero-configuration, [highly-configurable](/agileobjects/AgileMapper/wiki/Configuration) object-object mapper with [viewable execution plans](/agileobjects/AgileMapper/wiki/Using-Execution-Plans), conforming to [.NET Standard 1.0](https://docs.microsoft.com/en-us/dotnet/articles/standard/library). It performs object creation, id-aware [updates](/agileobjects/AgileMapper/wiki/Performing-Updates) and [merges](/agileobjects/AgileMapper/wiki/Performing-Merges), and can be used via a [static or instance](/agileobjects/AgileMapper/wiki/Static-vs-Instance-Mappers) API.

Mapping functions are created and cached the first time two types are mapped - no up-front configuration is necessary. You can [cache up-front](/agileobjects/AgileMapper/wiki/Using-Execution-Plans) if you want to, though.

[Available via NuGet](https://www.nuget.org/packages/AgileObjects.AgileMapper) and licensed with the [MIT licence](/agileobjects/AgileMapper/blob/master/LICENCE.md), you can install it via the [package manager console](https://docs.nuget.org/consume/package-manager-console):

    PM> Install-Package AgileObjects.AgileMapper

[![NuGet version](https://badge.fury.io/nu/AgileObjects.AgileMapper.svg)](https://badge.fury.io/nu/AgileObjects.AgileMapper)

## Basic Use

### Object Creation

Create an object from another using:

```C#
var customer = Mapper.Map(customerViewModel).ToANew<Customer>();
```

### Deep Cloning

Deep-clone an object using:

```C#
var clonedCustomer = Mapper.Clone(customerToBeCloned);
```

### Updating

[Update](/agileobjects/AgileMapper/wiki/Performing-Updates) an object's members with values from another using:

```C#
Mapper.Map(customerViewModel).Over(customer);
```

### Merging

[Update](/agileobjects/AgileMapper/wiki/Performing-Merges) an object's unpopulated members with values from another using:

```C#
Mapper.Map(customerViewModel).OnTo(customer);
```

## View a Mapping Execution Plan

View an [execution plan](/agileobjects/AgileMapper/wiki/Using-Execution-Plans) to see how two object types will be mapped; this also caches the plan, so you can use it to choose when to incur that cost. Use:

```C#
// For object creation:
string mappingPlan = Mapper.GetPlanFor<Customer>().ToANew<CustomerViewModel>();
// For updates:
string mappingPlan = Mapper.GetPlanFor<Customer>().Over<CustomerViewModel>();
// For merges:
string mappingPlan = Mapper.GetPlanFor<Customer>().OnTo<CustomerViewModel>();

// For all three in one call:
string mappingPlans = Mapper.GetPlansFor<Customer>().To<CustomerViewModel>();
```