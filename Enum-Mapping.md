Enums can be mapped from:

 - Other enums, strings or objects with a ToString() call, matched by enum member name case-insensitively
 - Any numeric value (int, long, decimal, etc), matched by enum member value

### Enum Mapping Mismatches

[Mapping plans](/agileobjects/AgileMapper/wiki/Using-Execution-Plans) will warn you of enum mapping mismatches when mapping from one enum type to another. For example, a mapping between the following enums:

```C#
// Source enum:
enum PaymentTypeUs { Cash, Card, Check }
// Target enum:
enum PaymentTypeUk { Cash, Card, Cheque }
```

...will have the following warning in its mapping plan:

```C#
// WARNING - enum mismatches mapping PaymentTypeUs to PaymentTypeUk:");
//  - PaymentTypeUs.Check matches no PaymentTypeUk");
//  - PaymentTypeUk.Cheque is matched by no PaymentTypeUs");
```

To have `PaymentTypeUs.Check` map to `PaymentTypeUk.Cheque`, use:

```C#
Mapper.WhenMapping
    PairEnum(PaymentTypeUs.Check).With(PaymentTypeUk.Cheque);
```

...which will also remove the enum mapping mismatch warning from the mapping plan.