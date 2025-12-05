# Method Parameters, Delegates & Events

## What is the difference between First and FirstOrDefault  method in LINQ ?
`First`: Throws exception if no elements.
```C#
var numbers = new List<int> { 1, 2, 3 };
var first = numbers.First(n => n > 2); // Returns 3
var error = numbers.First(n => n > 5); // ❌ Throws InvalidOperationException
```

`FirstOrDefault`: Returns `default` (null/0) if no elements.
```C# 
var numbers = new List<int> { 1, 2, 3 };
var first = numbers.FirstOrDefault(n => n > 2); // Returns 3
var safe = numbers.FirstOrDefault(n => n > 5); // Returns 0 (default int)
```


## What is LINQ When to use LINQ in real applications ?
LINQ (Language Integrated Query) lets you query collections/databases with SQL-like syntax in C#.

* Data Transformation/Filtering
```C#
var highValueOrders = orders
    .Where(o => o.Total > 1000)
    .GroupBy(o => o.CustomerId)
    .Select(g => new {
        CustomerId = g.Key,
        TotalSpent = g.Sum(o => o.Total),
        OrderCount = g.Count()
    });
```

* API Response Shaping
```C# 
// Shape data for API response
var apiResponse = products
    .Select(p => new ProductDto {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price * 1.1m, // Add tax
        Category = p.Category.Name
    });

```

When NOT to use:
* Simple if/for loops are clearer
* Performance-critical sections (sometimes)
* Very complex queries might be better as stored procedures



## What is the use of Yield keyword in C#?
`yield` returns elements one at a time without creating the full collection first.


Without yield (eager):
```C#
List<int> GetNumbers()
{
    var result = new List<int>();
    for (int i = 0; i < 1000000; i++)
        result.Add(i); // Builds entire list in memory
    return result; // Returns all at once
}
```

With yield (lazy):

```C# 
IEnumerable<int> GetNumbers()
{
    for (int i = 0; i < 1000000; i++)
        yield return i; // Returns each number immediately
        // Can also use: yield break; to stop
}

// Usage - processes one at a time
foreach (var num in GetNumbers())
{
    if (num > 10) break; // Only generates 11 numbers, not 1 million
}
```

Benefits: Memory efficient, faster start, infinite sequences possible.

## What is the difference between “var” and “dynamic” in C#
`var`: Type is inferred at compile-time (type-safe).
```C#
var name = "John"; // Compiler knows it's string
// name = 123; // ❌ Compile error - can't assign int to string
```

`dynamic`: Type is resolved at runtime (not type-safe).
```C#
dynamic value = "Hello";
value = 123; // ✅ Runtime OK - changes type
value.NonExistentMethod(); // ❌ Runtime error only (no compile error)
```

## What is “Static” class When to use it ?
Static class = Can't be instantiated, contains only static members.
Can not be inherited
```C# 
// UTILITY/HELPER CLASSES
public static class MathHelper
{
    public static double CircleArea(double radius) => Math.PI * radius * radius;
    public static bool IsPrime(int n) { /* logic */ }
}

// Usage (no instance needed)
double area = MathHelper.CircleArea(5);

// EXTENSION METHOD CONTAINERS
public static class StringExtensions
{
    public static bool IsNumeric(this string s) => int.TryParse(s, out _);
}

// Use as extension
bool result = "123".IsNumeric();
```

`Key points`: Use for utility methods, extension methods, constants, or stateless functions.


## What is the difference between “Readonly” and “Constant” variables ?
`const`: Value set at compile time, must be literal.

```C# 
const int MaxUsers = 100; // Must be assigned at declaration
// MaxUsers = 200; // ❌ Compile error
```

`readonly`: Value set at runtime (in constructor).

```C#
readonly DateTime Created;
public MyClass() 
{
    Created = DateTime.Now; // Can be set in constructor
}
// Created = DateTime.Today; // ❌ Error outside constructor
```
constant field value cannot be changed, but ReadOnly can.
constant is a `compile` time constant, ReadOnly is a `Runtime`constant.

## What is the purpose of “using” keyword in C#
Resource Management (IDisposable pattern) which ensures files, database connections, etc. are properly closed/disposed.

```C# 
using (var file = new StreamWriter("test.txt"))
{
    file.WriteLine("Hello");
} // Automatically calls file.Dispose() even if exception occurs

// C# 8+ simplified:
using var file = new StreamWriter("test.txt");
file.WriteLine("Hello");
// Disposed at end of scope
```

## what "this" keyword and when to use it  in C#?

`this` keyword refers to the current instance of a class.

```C# 
public class Person
{
    private string name;
    
    // 1. DISAMBIGUATE same-name parameters/fields
    public Person(string name)
    {
        this.name = name; // this.name = field, name = parameter
    }
    
    // 2. PASS CURRENT OBJECT
    public void CopyTo(Person other)
    {
        other.name = this.name; // Pass current instance data
    }
    
    // 3. CHAIN CONSTRUCTORS
    public Person() : this("Unknown") { } // Calls constructor above
    
    // 4. EXTENSION METHODS (static context)
    public void Print() => Console.WriteLine(this.name);
}

// 5. INDEXERS
public string this[int index] => name[index].ToString();
```

## what are differences between events and delegates in C#?
`Delegate` A type that holds method references
`Event` A wrapper around a delegate with restricted access

```C# 
// DELEGATE
public delegate void ClickHandler(string buttonName);
public ClickHandler OnClick; // Can be invoked from anywhere

// EVENT
public event ClickHandler ButtonClicked; // Can only be invoked by declaring class

// Usage difference:
public class Button
{
    public event ClickHandler Clicked;  // Event
    
    public void Press()
    {
        // Delegate: OnClick?.Invoke("OK"); // Any class can call this
        // Event: Only this class can invoke
        Clicked?.Invoke("OK"); 
    }
}

var btn = new Button();
btn.Clicked += (name) => Console.WriteLine($"Clicked {name}");
// btn.Clicked = null; // ❌ Compile error - can't assign, only +=/-=
```

## what are multicast delegates in C#?
Multicast delegates hold references to multiple methods and invoke them in sequence.


```C# 
delegate void NotifyDelegate(string message);

// Multiple methods
void Email(string msg) => Console.WriteLine($"Email: {msg}");
void SMS(string msg) => Console.WriteLine($"SMS: {msg}");
void Log(string msg) => Console.WriteLine($"Log: {msg}");

// Combine methods
NotifyDelegate notifier = Email;
notifier += SMS;     // Add
notifier += Log;     // Add

// Invoke all
notifier("Order shipped!");
// Output:
// Email: Order shipped!
// SMS: Order shipped!
// Log: Order shipped!

// Remove method
notifier -= SMS;
notifier("Updated"); // Only calls Email and Log
```


## what are delegates method in C#

Delegates are type-safe function pointers that reference methods.
```C#
// Define delegate (method signature)
delegate void MessageDelegate(string text);

// Methods matching the signature
void Print(string msg) => Console.WriteLine(msg);
void Log(string msg) => File.WriteAllText("log.txt", msg);

// Assign method to delegate
MessageDelegate messenger = Print;
messenger("Hello!"); // Calls Print("Hello!")

// Multicast: chain multiple methods
messenger += Log;
messenger("Hi!"); // Calls Print("Hi!") then Log("Hi!")
```


## what are extension method in C#?
Extension methods add new methods to existing types without modifying them.
```C# 
// Define extension method
public static class StringExtensions
{
    public static bool IsNumeric(this string str)  // "this" keyword
    {
        return int.TryParse(str, out _);
    }
}

// Use like a normal method
string text = "123";
bool result = text.IsNumeric(); // true
```


## what are named parameters method in C#? 
Named parameters let you pass arguments by parameter name instead of position.
```C# 
void PrintDetails(string name, int age, string city)
{
    Console.WriteLine($"{name}, {age}, {city}");
}

// Without named parameters (positional)
PrintDetails("John", 25, "NYC");

// With named parameters
PrintDetails(age: 25, city: "NYC", name: "John"); // Order doesn't matter
```

## what is the difference between out and ref parameters in C#?
`ref`: Must be initialized before passing - "I have a value, please modify it".
```C#
void Modify(ref int x) { x *= 2; }

int value = 5;  // Must initialize
Modify(ref value);  // value = 10
```


`out`: Must be assigned inside the method - "I need a value, please give me one".
```C# 
void Initialize(out int x) { x = 42; }  // Must assign

int value;  // Can be uninitialized
Initialize(out value);  // value = 42
```
## How to return more that one value from a method in C#? 
1. Tuple (Simplest)
```C# 
(string, int) GetPerson() => ("John", 25);
var person = GetPerson();
Console.WriteLine($"{person.Item1}, {person.Item2}"); // John, 25
```

2. Named Tuple (Recommended)
```C# 
(string Name, int Age) GetPerson() => ("John", 25);
var person = GetPerson();
Console.WriteLine($"{person.Name}, {person.Age}"); // John, 25
```

3. Out Parameters
```C#
void GetPerson(out string name, out int age) 
{ 
    name = "John"; 
    age = 25; 
}

GetPerson(out string n, out int a);
Console.WriteLine($"{n}, {a}"); // John, 25
```

4. Custom Class/Record
```C#
public record Person(string Name, int Age);

Person GetPerson() => new Person("John", 25);
```

## What is the differnce between pass by Value and pass by Reference Parameters?
- Pass by Value (default): Gets a copy of the value. 
```C# 
void Modify(int x) { x = 100; }

int num = 5;
Modify(num);
Console.WriteLine(num); // Still 5 (unchanged)
```
- Pass by Reference (ref/out): Works with the original variable.
```C#
void Modify(ref int x) { x = 100; }

int num = 5;
Modify(ref num);
Console.WriteLine(num); // Now 100 (changed)
```

# Constructors: 
## What are type of constructors ? 
1-Default Constructor (parameterless): 
```C#
public class Product
{
    public Product() { } // Created automatically if no other constructor exists
}
```

2-Parameterized Constructor
```C# 
public class Product
{
    public Product(string name, decimal price) { }
}
```

3-Static Constructor (runs once per type)
```C#
public class Logger
{
    static Logger() { Console.WriteLine("App started"); }
}
```

4. Private Constructor (for singletons/preventing instantiation): 
```C#
public class Singleton
{
    private Singleton() { }
    public static Singleton Instance { get; } = new Singleton();
}
```

5. Copy Constructor
```C# 
public class Product
{
    public Product(Product other) { /* Copy fields */ }
}
```

6. Primary Constructor (.NET 8+)
```C#
public class Product(string name, decimal price) // Parameters become fields
{
    public string Name { get; } = name;
}
```

# Generics & Collections
## why to use IQueryable for sql queries ?!
IQueryable is more efficient for database queries because it pushes filtering/sorting/aggregation to the database server rather than pulling all data to memory first.


```C#
// BAD: IEnumerable - Brings ALL 1M records to memory, then filters
IEnumerable<Product> result = db.Products.ToList()
    .Where(p => p.Price > 100 && p.Category == "Electronics");
// 1. Executes: SELECT * FROM Products (1M rows to client)
// 2. Filters in C# (slow, memory-heavy)

// GOOD: IQueryable - Sends filter to database, returns only needed data
IQueryable<Product> result = db.Products
    .Where(p => p.Price > 100 && p.Category == "Electronics");
// Executes: SELECT * FROM Products WHERE Price > 100 AND Category = 'Electronics'
// Returns maybe 100 rows instead of 1M
```
Key Benefits:
* Performance: Processes data at the database (which is optimized for this)
* Network Efficiency: Transfers only the result set, not entire tables
* Database Optimization: Can use indexes, SQL optimizations
* Deferred Execution: Query builds dynamically until execution


## what is the differencne between IEnumerable and IQueryable in C#
NOTE: IQueryable inherited from IEnumerable interface, anything you can do with IEnumerable, you can also do with an IQueryable.

* IEnumerable: Executes queries in memory (client-side).
```C#
IEnumerable<Product> result = db.Products
    .ToList() // Query runs here, all data to memory
    .Where(p => p.Price > 100); // Filter happens in C#
```
* IQueryable: Executes queries in database (server-side).
```C# 
IQueryable<Product> result = db.Products
    .Where(p => p.Price > 100); // Filter translated to SQL
// Query executes later when iterated: SELECT * FROM Products WHERE Price > 100
```
* IEnumerable = Already in memory → LINQ operates locally
* IQueryable = Not yet executed → LINQ translates to database query

## what is the differencne between IEnumerable and IEnumertor in C# ?
IEnumerable (The collection itself that can be iterated.): 
* Has a GetEnumerator() method that returns an IEnumerator
* Supports foreach loops
```C# 
IEnumerable<string> list = new List<string> { "a", "b", "c" };
```

IEnumerator (The cursor that does the actual iterating):
* Has MoveNext() (advances), Current (gets current item), and Reset() methods
```C# 
IEnumerator<string> cursor = list.GetEnumerator();
while (cursor.MoveNext())
{
    Console.WriteLine(cursor.Current); // "a", "b", "c"
}
```

## what is IEnumerable in C# ?
- IEnumerable is the base interface for all collections in .NET. It provides a single method GetEnumerator() to iterate over a sequence of items (like a read-only cursor). It's the foundation of foreach loops.

```C# 
IEnumerable<int> numbers = new int[] { 1, 2, 3, 4, 5 };

// LINQ works because it's IEnumerable
var evenNumbers = numbers.Where(n => n % 2 == 0); // { 2, 4 }

foreach (int num in evenNumbers)
{
    Console.WriteLine(num); // 2, then 4
}

// Behind the scenes, foreach calls:
IEnumerator<int> enumerator = numbers.GetEnumerator();
while (enumerator.MoveNext())
{
    Console.WriteLine(enumerator.Current);
}
```

## what is the differencne between List and Dictionary Collections ?
* List: Ordered collection, accessed by integer index:
```C#
List<string> fruits = new List<string>() { "Apple", "Banana" };
string first = fruits[0]; // "Apple"
```

* Dictionary: Key-value pairs, accessed by a unique key: 
```C#
Dictionary<string, int> prices = new Dictionary<string, int>();
prices.Add("Apple", 100);
int applePrice = prices["Apple"]; // 100
```

## what is the differencne between ArrayList and Hashtable ?
* ArrayList: Ordered list, accessed by index.
```C#
ArrayList<String> list = new ArrayList<>();
list.add("Apple"); // Index 0
list.add("Banana"); // Index 1
String fruit = list.get(0); // "Apple"
```

* Hashtable: Key-value pairs, accessed by key.
```C# 
Hashtable<String, Integer> table = new Hashtable<>();
table.put("Apple", 10);
table.put("Banana", 20);
int count = table.get("Apple"); // 10
```


## what is the difference between Array and ArrayList ? 
* Array: Fixed size, stores primitives or objects.
* ArrayList: Dynamic size (resizable), stores only objects, provides built-in methods (add, remove, etc.).
  String[] array = new String[3];
  array[0] = "Apple";

**Array:**
```java
String[] array = new String[3];
array[0] = "Apple";
```

**ArrayList:**
```java
ArrayList<String> list = new ArrayList<>();
list.add("Apple");
list.remove("Apple");
```
