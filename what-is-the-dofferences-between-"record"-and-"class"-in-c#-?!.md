
***
Records are for immutable data with value-based equality - two records are equal if their properties have the same values.

Classes are for mutable objects with reference-based equality - two class instances are equal only if they reference the same object.

Key differences:

* Records have built-in ToString(), Equals(), and GetHashCode() that use property values

* Records support with expressions for non-destructive mutation

* Records are primarily for data storage, classes for behavior and complex logic

Example of Record: 
=================================================================

`record Person(string Name, int Age);`

// Create two records with same data

var person1 = new Person("John", 25);

var person2 = new Person("John", 25);

// They are EQUAL because properties have same values

Console.WriteLine(person1 == person2); // True



Example of Class : 
=================================================================
    class PersonClass 
    {
    
      public string Name { get; set; }

      public int Age { get; set; }

    }

// Create two classes with same data
var class1 = new PersonClass { Name = "John", Age = 25 };
var class2 = new PersonClass { Name = "John", Age = 25 };

// They are NOT EQUAL because they're different objects in memory
Console.WriteLine(class1 == class2); // False