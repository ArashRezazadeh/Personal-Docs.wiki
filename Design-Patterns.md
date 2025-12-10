## What are the types of Design Patterns ?
**1. Creational Patterns**:
`To separate the instantiation logic from the system, making it more independent of how its objects are created, composed, and represented`
* `Singleton`: Ensures a class has only one instance and provides a global point of access to it.

* `Factory Method`: Defines an interface for creating an object but lets subclasses alter the type of objects that will be created..

* `Abstract Factory`: Provides an interface for creating families of related or dependent objects without specifying their concrete classes.

* `Builder`: Separates the construction of a complex object from its representation, allowing the same construction process to create different representations.

* `Prototype`: Creates new objects by copying an existing object (the prototype).


***

**2. Structural Patterns**:
* `Adapter`: Allows incompatible interfaces to work together by wrapping an existing class with a new interface.

* `Decorator`: Dynamically adds new behavior or responsibilities to an object without modifying its code (a flexible alternative to subclassing).

* `Facade`: Provides a simplified, higher-level interface to a complex subsystem, making it easier to use.

* `Composite`: Composes objects into tree structures to represent part-whole hierarchies, letting clients treat individual objects and compositions uniformly.

* `Proxy`: Provides a placeholder or surrogate for another object to control access to it (e.g., for lazy initialization, access control, or logging).

***

**3. Behavioral Patterns**: 

` To increase flexibility in carrying out communication and to delegate responsibilities among objects`

* `Observer`: Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

* `Strategy`: Defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

* `Command`: Encapsulates a request as an object, thereby allowing for parameterization of clients with queues, requests, and operations.

* `Iterator`: Provides a way to access the elements of a collection sequentially without exposing its underlying representation.

* `Template Method`: Defines the skeleton of an algorithm in an operation, deferring some steps to subclasses. It lets subclasses redefine certain steps without changing the algorithm's structure.

# Creational Patterns:

## how Singletone pattern will help us to fix the issues ?
**Problems It Solves**:
1-Uncontrolled Multiple Instances
```csharp 
// Problem: Every new Logger() creates separate instance
class Logger {
    public void Log(string message) => Console.WriteLine(message);
}

// Multiple services create their own loggers
var service1 = new Service(new Logger());  // Instance 1
var service2 = new Service(new Logger());  // Instance 2
// Different log files, inconsistent state
```

**Solution:**
```c#
public sealed class Logger {
    private static Logger _instance;
    private static readonly object _lock = new object();
    
    private Logger() {} // Private constructor
    
    public static Logger Instance {
        get {
            lock (_lock) {
                return _instance ??= new Logger();
            }
        }
    }
    
    public void Log(string message) { /* ... */ }
}

// Everyone gets same instance
Logger.Instance.Log("Service1 started");
Logger.Instance.Log("Service2 started");
```

**More Examples**: 
```c#
// Configuration, Cache, Connection Pool, Audit Trail
public sealed class AppConfig {
    private static AppConfig _instance;
    private readonly Dictionary<string, string> _settings;
    
    private AppConfig() {
        _settings = LoadFromFile(); // Expensive operation, do once
    }
    
    public static AppConfig Instance => _instance ??= new AppConfig();
    
    public string GetSetting(string key) => _settings[key];
}

// Anywhere in app, same config
var apiKey = AppConfig.Instance.GetSetting("ApiKey");
var dbConn = AppConfig.Instance.GetSetting("ConnectionString");
```

**Modern C# prefers:**
```csharp 
// Dependency Injection approach (better than classic Singleton)
services.AddSingleton<ILogger, Logger>();
services.AddSingleton<IConfiguration, AppConfig>();
// Container manages single instance lifetime
```

**WARNING**:
`Singleton guarantees single instance, but use carefully - can become "global variable" anti-pattern.`

## How Factory Method pattern (creational) will help us to fix the issues ?
**Factory Method Pattern Fixes**: Object creation tied to concrete types, violating Open/Closed principle.

**Problem: New Product = Modify Client Code**
```csharp
// Client code picks concrete class
public Document CreateDocument(string type) {
    switch(type) {
        case "Word": return new WordDocument();  // Direct creation
        case "PDF": return new PdfDocument();    // Hard-coded
        case "Excel": return new ExcelDocument(); // New type? Modify here!
    }
}
// Adding "PowerPoint" requires changing this method
```

**Solution: Delegate Creation to Subclasses**
```csharp 
public abstract class DocumentCreator {
    // Factory Method - subclasses implement
    public abstract Document CreateDocument();
    
    public void Process() {
        Document doc = CreateDocument(); // Uses factory method
        doc.Generate();
        doc.Save();
    }
}


```
**Concrete Creators**
```csharp
public class WordCreator : DocumentCreator {
    public override Document CreateDocument() {
        return new WordDocument(); // Creation logic here
    }
}

public class PdfCreator : DocumentCreator {
    public override Document CreateDocument() {
        return new PdfDocument(); // Different creation
    }
}


```
**Usage - Client Doesn't Know Concrete Type**
```csharp
DocumentCreator creator = new PdfCreator(); // Or WordCreator
Document doc = creator.CreateDocument(); // Factory method does creation
// Client code works with Document abstraction
```

## how Abstract Factory design pattern will help ?
**Abstract Factory Pattern Fixes**: Creating families of related/dependent objects without specifying their concrete classes.

Database Provider Factory (ADO.NET Style)
```csharp
public interface IDbFactory {
    IDbConnection CreateConnection();
    IDbCommand CreateCommand();
    IDbDataAdapter CreateDataAdapter();
}

public class SqlServerFactory : IDbFactory {
    public IDbConnection CreateConnection() => new SqlConnection();
    public IDbCommand CreateCommand() => new SqlCommand();
    public IDbDataAdapter CreateDataAdapter() => new SqlDataAdapter();
}

public class OracleFactory : IDbFactory {
    public IDbConnection CreateConnection() => new OracleConnection();
    public IDbCommand CreateCommand() => new OracleCommand();
    public IDbDataAdapter CreateDataAdapter() => new OracleDataAdapter();
}

// Usage - switch database providers easily
IDbFactory dbFactory = new SqlServerFactory(); // Change to OracleFactory
using (var conn = dbFactory.CreateConnection()) {
    var cmd = dbFactory.CreateCommand();
    // All SQL Server or all Oracle objects
}
```

## how would "Builder" design pattern will help ?
**Builder Pattern Fixes**: Complex object construction with many optional/mandatory parameters, especially when objects have multiple representations.

**Problem: Telescoping Constructors**
```csharp 
// Nightmare constructors
public class Pizza {
    public Pizza(string size) { /* ... */ }
    public Pizza(string size, bool cheese) { /* ... */ }
    public Pizza(string size, bool cheese, bool pepperoni) { /* ... */ }
    public Pizza(string size, bool cheese, bool pepperoni, bool mushrooms) { /* ... */ }
    // 10+ parameters? Unreadable!
}

// Usage: Which parameter is which?
var pizza = new Pizza("Large", true, false, true, false, true, false, true);
// What does 'false' at position 3 mean? Unclear!
```

**Solution**: 
**1- Builder Interface**: 
```csharp
public interface IPizzaBuilder {
    IPizzaBuilder SetSize(string size);
    IPizzaBuilder AddCheese();
    IPizzaBuilder AddPepperoni();
    IPizzaBuilder AddMushrooms();
    IPizzaBuilder AddOnions();
    IPizzaBuilder AddPeppers();
    Pizza Build();
}
```
**2- Concrete Builder**:
```csharp
public class PizzaBuilder : IPizzaBuilder {
    private Pizza _pizza = new Pizza();
    
    public IPizzaBuilder SetSize(string size) {
        _pizza.Size = size;
        return this;
    }
    
    public IPizzaBuilder AddCheese() {
        _pizza.HasCheese = true;
        return this;
    }
    
    public IPizzaBuilder AddPepperoni() {
        _pizza.Toppings.Add("Pepperoni");
        return this;
    }
    
    public Pizza Build() {
        ValidatePizza(); // Business rules here
        return _pizza;
    }
}
```
**Usage**:

```csharp 
// Clear, readable, self-documenting
Pizza pizza = new PizzaBuilder()
    .SetSize("Large")
    .AddCheese()
    .AddPepperoni()
    .AddMushrooms()
    .AddOnions()
    .Build();

// Different configurations easily
Pizza veggiePizza = new PizzaBuilder()
    .SetSize("Medium")
    .AddCheese()
    .AddMushrooms()
    .AddOnions()
    .AddPeppers()
    .Build();
```

 
# Structural Patterns :

## how would "Adapter" design pattern will help ?
The Adapter design pattern helps when two parts of your system should work together but don’t match structurally or behaviorally. It provides a clean, maintainable way to integrate incompatible interfaces without modifying existing code.

Avoids conditional logic everywhere
```ts
Avoids conditional logic everywhere
```

Suppose your app expects:
```ts 
interface ILogger {
  log(message: string): void;
}

```
But you want to use a third-party logger:
```ts
class ThirdPartyLogger {
  write(msg: string) {
    console.log("TP:", msg);
  }
}

```
Adapter:
```ts
class LoggerAdapter implements ILogger {
  constructor(private tpLogger: ThirdPartyLogger) {}

  log(message: string): void {
    this.tpLogger.write(message);
  }
}

```

## how would "Decorator" design pattern will help ?

Decorator Pattern Fixes: The need to dynamically add/remove responsibilities to objects without changing their structure or creating numerous subclasses.
Problem: Class Explosion
```csharp
// Inheritance creates too many classes
public abstract class Coffee { }
public class BasicCoffee : Coffee { }
public class MilkCoffee : BasicCoffee { }
public class SugarCoffee : BasicCoffee { }
public class MilkSugarCoffee : BasicCoffee { } // Combinatorial explosion!
public class WhippedCreamMilkSugarCoffee : BasicCoffee { } // More!
// 2ⁿ combinations for n features = impossible!
```

**Solution: Wrap with Decorators**

```c#
public interface ICoffee {
    string Description { get; }
    decimal Cost { get; }
}

// Concrete Component
public class BasicCoffee : ICoffee {
    public string Description => "Basic Coffee";
    public decimal Cost => 5.00m;
}

// Base Decorator
public abstract class CoffeeDecorator : ICoffee {
    protected readonly ICoffee _coffee;
    
    protected CoffeeDecorator(ICoffee coffee) {
        _coffee = coffee;
    }
    
    public virtual string Description => _coffee.Description;
    public virtual decimal Cost => _coffee.Cost;
}


```

**Concrete Decorators**

```c#
public class MilkDecorator : CoffeeDecorator {
    public MilkDecorator(ICoffee coffee) : base(coffee) { }
    
    public override string Description => _coffee.Description + ", Milk";
    public override decimal Cost => _coffee.Cost + 1.00m;
}

public class SugarDecorator : CoffeeDecorator {
    public SugarDecorator(ICoffee coffee) : base(coffee) { }
    
    public override string Description => _coffee.Description + ", Sugar";
    public override decimal Cost => _coffee.Cost + 0.50m;
}

public class WhippedCreamDecorator : CoffeeDecorator {
    public WhippedCreamDecorator(ICoffee coffee) : base(coffee) { }
    
    public override string Description => _coffee.Description + ", Whipped Cream";
    public override decimal Cost => _coffee.Cost + 2.00m;
}

```

Usage: 
```c#
ICoffee coffee = new BasicCoffee();            // $5.00
coffee = new MilkDecorator(coffee);            // + $1.00 = $6.00
coffee = new SugarDecorator(coffee);           // + $0.50 = $6.50
coffee = new WhippedCreamDecorator(coffee);    // + $2.00 = $8.50

Console.WriteLine($"{coffee.Description}: ${coffee.Cost}");
// Output: "Basic Coffee, Milk, Sugar, Whipped Cream: $8.50"

// Different combinations without new classes
ICoffee another = new SugarDecorator(new BasicCoffee());  // Just sugar: $5.50
ICoffee fancy = new WhippedCreamDecorator(new MilkDecorator(new BasicCoffee())); // $8.00
```