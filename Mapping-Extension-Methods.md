If you include:

```C#
using AgileObjects.AgileMapper.Extensions;
```

...mapping can be performed via extension methods. Use:

```C#
// Create a new Customer from a CustomerViewModel:
var customer = customerViewModel.Map().ToANew<Customer>();

// Deep-clone a Customer:
var clonedCustomer = customerToBeCloned.DeepClone();

// [Update](Performing-Updates) a Customer from a CustomerSaveRequest
customerSaveRequest.Map().Over(customer);

// [Merge](Performing-Merges) a CustomerDto onto a Customer:
customerDto.Map().OnTo(customer);
```
