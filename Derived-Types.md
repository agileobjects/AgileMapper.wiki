For most cases, derived types will be taken into account with no need for configuration.

For example, with the following classes:

```C#
public class Animal {}
public class Dog : Animal {}
public class Cat : Animal {}

public class AnimalDto {}
public class DogDto : AnimalDto {}
public class CatDto : AnimalDto {}
```

The following mappings will be made:

```C#
var sourceAnimal = new Dog() as Animal;
var resultAnimal = Mapper.Map(sourceDog).ToANew<Animal>();
// resultAnimal is of type Dog

var sourceAnimals = new Animal[] { new Cat(), new Dog() };
var resultAnimals = Mapper.Map(sourceAnimals).ToANew<AnimalDto[]>();
// resultAnimals[0] is of type CatDto
// resultAnimals[1] is of type DogDto
```

In the second example above the `Dog` -> `DogDto` and `Cat` -> `CatDto` type *pairs* are setup by convention based on the naming of the original `Animal` -> `AnimalDto` pairing. [You can configure](/agileobjects/AgileMapper/wiki/Pairing-Derived-Types) type pairs which don't follow a standard naming convention.