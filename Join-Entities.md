Many-to-many relationships are sometimes (_e.g._ [EF Core 2](https://www.learnentityframeworkcore.com/configuration/many-to-many-relationship-configuration)) modelled using a joining type which joins one set of entities to another. For example:

```C#
class Course
{
    // One Course has many Students:
    public ICollection<CourseStudent> Students { get; set; }
}

class Student
{
    // One Student has many Courses:
    public ICollection<CourseStudent> Courses { get; set; }
}

// The join entity:
class CourseStudent
{
    public int CourseId { get; set; }
    public Course Course { get; set; }
    public int StudentId { get; set; }
    public Student Student { get; set; }
}
```

Often when projecting from entities to other types, we don't want the join entity, we want the _joined_ entity. For example:

```C#
class StudentDto
{
    public ICollection<CourseDto> Courses { get; set; }
}
```

In this case, the `StudentDto` contains a collection of `Course`s, not a collection of some joining DTO.

AgileMapper recognises this sort of relationship and automatically projects via the join entity to the joined Type - in this case `CourseDto`.

Projected joined entities are ordered using a join entity `Order` member if one exists, otherwise by using the joined Type's identifier.