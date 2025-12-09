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
`Adapter`: Allows incompatible interfaces to work together by wrapping an existing class with a new interface.

`Decorator`: Dynamically adds new behavior or responsibilities to an object without modifying its code (a flexible alternative to subclassing).

`Facade`: Provides a simplified, higher-level interface to a complex subsystem, making it easier to use.

`Composite`: Composes objects into tree structures to represent part-whole hierarchies, letting clients treat individual objects and compositions uniformly.

`Proxy`: Provides a placeholder or surrogate for another object to control access to it (e.g., for lazy initialization, access control, or logging).

***

**3. Behavioral Patterns **: 
` To increase flexibility in carrying out communication and to delegate responsibilities among objects`

* `Observer`: Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

* `Strategy`: Defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

* `Command`: Encapsulates a request as an object, thereby allowing for parameterization of clients with queues, requests, and operations.

* `Iterator`: Provides a way to access the elements of a collection sequentially without exposing its underlying representation.

* `Template Method`: Defines the skeleton of an algorithm in an operation, deferring some steps to subclasses. It lets subclasses redefine certain steps without changing the algorithm's structure.

## how Singletone pattern (creational) will help us to fix the issues ?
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