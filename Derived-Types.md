For most cases, derived types are taken into account with no need for configuration.

For example, with the following classes:

```C#
public class Person {}
public class Customer : Person
{
    public float Discount { get; set; }
}

public class CustomerViewModel
{
    public double Discount { get; set; }
}
```

...the derived `Customer` type is recognised and used, even though the source variable is of type `Person`:

```C#
var person = new Customer { Discount = 0.1f } as Person;
var viewModel = Mapper.Map(person).ToANew<CustomerViewModel>();
// viewModel.Discount is 0.1
```

Derived types are also paired up automatically - for example, with the following classes:

```C#
public class Animal {}
public class Dog : Animal {}
public class Cat : Animal {}

public class AnimalDto {}
public class DogDto : AnimalDto {}
public class CatDto : AnimalDto {}
```

The following mappings are performed:

```C#
var sourceAnimal = new Dog() as Animal;
var resultAnimal = Mapper.Map(sourceDog).ToANew<Animal>();
// resultAnimal is of type Dog

var sourceAnimals = new Animal[] { new Cat(), new Dog() };
var resultAnimals = Mapper.Map(sourceAnimals).ToANew<AnimalDto[]>();
// resultAnimals[0] is of type CatDto
// resultAnimals[1] is of type DogDto
```

In the second example above, the `Dog` -> `DogDto` and `Cat` -> `CatDto` types are paired by convention from the names of the original `Animal` -> `AnimalDto` pairing. [You can configure](/agileobjects/AgileMapper/wiki/Pairing-Derived-Types) type pairs which don't follow a standard naming convention.