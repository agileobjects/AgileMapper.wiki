By default, objects are created using the 'greediest' public constructor - the one with the most parameters that have [matching source members](/agileobjects/AgileMapper/wiki/Member-Matching). If there are no available constructors whose parameters can all be matched - and no parameterless constructor - the member for which the type would be created is ignored.

If a complex type takes a complex type constructor parameter, an instance will be created and passed in as an argument. An exception to this is 'copy constructors' - a constructor which takes a parameter of its own type - to avoid infinite loops, these constructors are ignored during constructor selection.

If required, object construction is highly [configurable](/agileobjects/AgileMapper/wiki/Configuring-Object-Construction).