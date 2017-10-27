Many aspects of mapping can be configured, but no up-front type registration is required - a mapping function is created and cached the first time two types are mapped.

[Static](Static-vs-Instance-Mappers) configuration (`Mapper.WhenMapping`) configures a default, instance-scoped mapper behind the scenes. [Instance](Static-vs-Instance-Mappers) configuration (`mapper.WhenMapping`) configures that instance. [Inline](/agileobjects/AgileMapper/wiki/Inline-configuration) configuration combines the configuration of the mapper performing the mapping with the inline configuration you supply. The same API is available in all three contexts.

