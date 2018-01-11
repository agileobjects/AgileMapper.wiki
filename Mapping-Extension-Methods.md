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

// Update a Customer from a CustomerSaveRequest
customerSaveRequest.Map().Over(customer);

// Merge a CustomerDto onto a Customer:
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

// Update a Customer from a CustomerSaveRequest using
// the given instance-scoped mapper:
customerSaveRequest
    .Map(_ => _.Using(myInstanceScopedMapper))
    .Over(customer);

// etc.
```

### Configuring Inline

You can also configure extension-method mappings inline, for example:

```C#
var customerSaveRequest = customerDto.Map().ToANew<CustomerSaveRequest>(cfg => cfg
    .Map((dto, csr) => dto.Id)
    .To(csr => csr.CustomerId));
```

...and combine that with an instance-scoped mapper, for example:

```C#
customerSaveRequest
    .Map(_ => _.Using(instanceMapper))
    .Over(customer, cfg => cfg
        .Map((csr, c) => csr.AddressSaveRequest)
        .To(c => c.Address));
```