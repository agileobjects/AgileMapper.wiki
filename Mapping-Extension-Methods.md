If you include:

```C#
using AgileObjects.AgileMapper.Extensions;
```

...mapping can be performed via extension methods. For example:

```C#
// Create a new CustomerViewModel from a Customer:
var customerViewModel = customer.Map().ToANew<CustomerViewModel>();

// Deep-clone a Customer:
var clonedCustomer = customerToBeCloned.DeepClone();

// [Update](Performing-Updates) a Customer from a CustomerSaveRequest
customerSaveRequest.Map().Over(customer);

// [Merge](Performing-Merges) a CustomerDto onto a Customer:
customerDto.Map().OnTo(customer);
```

### Using an Instance-Scoped Mapper

Mappings performed via these extension methods use the default mapper - the same one you map with via the [static Mapper API](Static-vs-Instance-Mappers). To use an instance mapper with an extension method, use:

```C#
// Create a CustomerViewModel from a Customer using 
// the given instance-scoped mapper:
var customerViewModel = customer
    .Map(_ => _.Using(myInstanceScopedMapper))
    .ToANew<CustomerViewModel>();

// [Update](Performing-Updates) a Customer from a CustomerSaveRequest using
// the given instance-scoped mapper:
customerSaveRequest.Map(_ => _.Using(myInstanceScopedMapper)).Over(customer);

// etc.
```