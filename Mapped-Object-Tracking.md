There are two circumstances in which you might want to keep track of objects mapped during a mapping:

### Circular References

If you're mapping objects with circular references to each other, for example:

```C#
var child = new Child();
var parent = new Parent();
child.Parent = parent;
parent.Child = child;

Mapper.Map(child).ToANew<Child>(); // StackOverflowException!
```

### Identity Integrity

If you want to maintain a 1-to-1 relationship between source and destination objects, for example:

```C#
var child = new Child();
// use the same instance twice in a source array:
var children = new[] { child, child };

var result = Mapper.Map(children).ToANew<ChildDto[]>();
// result[0] and result[1] are different ChildDto instances
```

### Enabling Object Tracking

Object tracking addresses both of these issues. You switch it on like so:

```C#
// Globally - track objects in mappings between all types:
Mapper.WhenMapping.TrackMappedObjects();

// Specifically in mappings from Child -> ChildDto:
Mapper.WhenMapping
    .From<Child>()
    .To<ChildDto>()
    .TrackMappedObjects();
```