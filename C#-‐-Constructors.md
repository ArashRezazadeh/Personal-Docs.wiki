# What are type of constructors ? 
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