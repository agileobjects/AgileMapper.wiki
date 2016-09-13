Pairs of derived types can be configured so particular target types are used for particular source types. For example:

```C#
Mapper.WhenMapping
   .From<AnimalViewModel>() // Apply to AnimalViewModel mappings
   .ToANew<Animal>()        // Apply to Animal creation mappings only
   .Map<DogViewModel>()     // If the source is an instance of DogViewModel
   .To<Dog>();              // Create an instance of Dog
```

Type pairs are used when mapping complex types:

```C#
AnimalViewModel dogViewModel = new DogViewModel();
Animal dog = Mapper.Map(dogViewModel).ToANew<Animal>();
// dog will be of type Dog
```

...or collections:

```C#
var animalViewModels = new[]
{
    new AnimalViewModel(),
    new DogViewModel()
};
var animals = Mapper.Map(animalViewModels).ToANew<List<Animal>>();
// animals[0] will be of type Animal
// animals[1] will be of type Dog
```

...and can be applied conditionally:

```C#
Mapper.WhenMapping
   .From<AnimalViewModel>()             // Apply to AnimalViewModel mappings
   .ToANew<Animal>()                    // Apply to Animal creation mappings only
   .If((avm, a) => avm.Sound == "Woof") // If the animal woofs
   .MapTo<Dog>();                       // Create an instance of Dog
```