## What are SOLID ?
SOLID = 5 principles for writing maintainable OOP code.
* Single Responsibility Principle (SRP)
* Open/Closed Principle (OCP)
* Liskov Substitution Principle (LSP)
* Interface Segregation Principle (ISP)
* Dependency Inversion Principle (DIP)

## What is Single Responsibility Principle ?
A class should have only one reason to change.

A class that **Violates SRP**
```C#
public class UserManager  // Does TOO MUCH!
{
    // Responsibility 1: User Validation
    public bool ValidateUser(string email, string password) { ... }
    
    // Responsibility 2: Database Operations  
    public void SaveUser(User user) { ... }
    public User GetUser(int id) { ... }
    
    // Responsibility 3: Email Sending
    public void SendWelcomeEmail(User user) { ... }
    
    // Responsibility 4: Logging
    public void LogError(string error) { ... }
}
// 4 reasons to change = violates SRP
```

**Good Example**: 
```C# 
// Each class has SINGLE responsibility

public class UserValidator  // ONLY validates
{
    public bool Validate(User user) { ... }
}

public class UserRepository  // ONLY database operations
{
    public void Save(User user) { ... }
    public User Get(int id) { ... }
}

public class EmailService  // ONLY sends emails
{
    public void SendWelcome(User user) { ... }
}

public class Logger  // ONLY logs
{
    public void Log(string message) { ... }
}

// Usage:
var validator = new UserValidator();
var repository = new UserRepository();
var emailService = new EmailService();
var logger = new Logger();

if (validator.Validate(user))
{
    repository.Save(user);
    emailService.SendWelcome(user);
}
else
{
    logger.Log("Validation failed");
}
```

## What is Open-Closed Principle ?
Software entities should be open for extension but closed for modification.
Simple test: Can you add new feature by only writing new code, not changing old code? If yes, follows OCP.
SINGLE responsibility is the prerequisite for OCP.

* Open for extension = Can add new functionality
* Closed for modification = Don't change existing working code

**Violates OC** :
```C# 
public class DiscountCalculator
{
    public decimal CalculateDiscount(string customerType, decimal amount)
    {
        // ❌ Adding new type requires MODIFYING this method
        if (customerType == "Regular")
            return amount * 0.1m;
        
        if (customerType == "Premium") 
            return amount * 0.2m;
            
        if (customerType == "VIP")
            return amount * 0.3m;
            
        // ❌ To add "SuperVIP", must MODIFY working code
        return 0;
    }
}
```

**Good Practice**: 
```C# 
// 1. Base abstraction (CLOSED for modification)
public abstract class DiscountStrategy
{
    public abstract decimal Calculate(decimal amount);
}

// 2. Implementations (OPEN for extension)
public class RegularDiscount : DiscountStrategy
{
    public override decimal Calculate(decimal amount) => amount * 0.1m;
}

public class PremiumDiscount : DiscountStrategy
{
    public override decimal Calculate(decimal amount) => amount * 0.2m;
}

public class VipDiscount : DiscountStrategy  
{
    public override decimal Calculate(decimal amount) => amount * 0.3m;
}

// 3. Calculator doesn't change when adding new types
public class DiscountCalculator
{
    public decimal CalculateDiscount(DiscountStrategy strategy, decimal amount)
    {
        return strategy.Calculate(amount); // ✅ No modification needed
    }
}

// 4. ADD NEW TYPE WITHOUT MODIFYING existing code
public class SuperVipDiscount : DiscountStrategy  // ✅ EXTENSION
{
    public override decimal Calculate(decimal amount) => amount * 0.4m;
}
// ✅ DiscountCalculator works with SuperVipDiscount WITHOUT changes!
```

## What is Liskov Substitution Principle ?
Subtypes must be substitutable for their base types without breaking the program.If you replace parent with child and the program behaves unexpectedly, violates LSP. Should be seamless substitution.

`If class B inherits from class A, you should be able to use B anywhere you use A without knowing the difference.`

**Bad Example ** :
```C#
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    
    public int Area => Width * Height;
}

public class Square : Rectangle  // ❌ Square IS-A Rectangle?
{
    public override int Width
    {
        get => base.Width;
        set { base.Width = value; base.Height = value; } // Breaks expectation!
    }
    
    public override int Height
    {
        get => base.Height;
        set { base.Height = value; base.Width = value; } // Breaks expectation!
    }
}

// Usage that BREAKS:
void TestRectangle(Rectangle rect)
{
    rect.Width = 5;
    rect.Height = 4;
    
    // Expectation: Area = 20 (5 * 4)
    Console.WriteLine($"Area: {rect.Area}");
    
    // With Rectangle: Area = 20 ✓
    // With Square: Area = 16 (sets both to 4!) ❌ BROKEN!
}

TestRectangle(new Rectangle()); // Works: Area = 20
TestRectangle(new Square());    // Fails: Area = 16 (unexpected!)
```
**Good Example ** :
```C#
// Solution 1: Separate inheritance
public abstract class Shape
{
    public abstract int Area { get; }
}

public class Rectangle : Shape
{
    public int Width { get; set; }
    public int Height { get; set; }
    public override int Area => Width * Height;
}

public class Square : Shape
{
    public int Side { get; set; }
    public override int Area => Side * Side;
}

// Solution 2: Interface segregation
public interface IShape { int Area { get; } }

public interface IRectangle : IShape 
{ 
    int Width { get; set; } 
    int Height { get; set; } 
}

public interface ISquare : IShape 
{ 
    int Side { get; set; } 
}

// Now both can be substituted as IShape
void PrintArea(IShape shape)
{
    Console.WriteLine(shape.Area); // Works for ANY shape
}
```
What is Interface Segregation Principle ?

Clients shouldn't be forced to depend on interfaces they don't use. 
or other definition : 
Does implementing an interface require writing empty methods or throwing exceptions? If yes, violates ISP.

Solution: Create small, specific interfaces instead of one large "fat" interface.

**Bad Example**: 
```C#
// ❌ FAT interface - does too much
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
    void Code();
    void Design();
    void Test();
}

// Classes must implement ALL methods, even if irrelevant
public class Programmer : IWorker
{
    public void Work() { /* OK */ }
    public void Eat() { /* OK */ }
    public void Sleep() { /* OK */ }
    public void Code() { /* OK */ }
    public void Design() { /* ❌ Programmers don't design! */ }
    public void Test() { /* ❌ Programmers don't test! */ }
}

public class Tester : IWorker
{
    public void Work() { /* OK */ }
    public void Eat() { /* OK */ }
    public void Sleep() { /* OK */ }
    public void Code() { /* ❌ Testers don't code! */ }
    public void Design() { /* ❌ Testers don't design! */ }
    public void Test() { /* OK */ }
}
```

**Good Example**:
```C#
// ✅ SMALL, FOCUSED interfaces
public interface IWorker
{
    void Work();
}

public interface IEater
{
    void Eat();
}

public interface ISleeper
{
    void Sleep();
}

public interface ICoder
{
    void Code();
}

public interface IDesigner
{
    void Design();
}

public interface ITester
{
    void Test();
}

// Classes implement ONLY what they need
public class Programmer : IWorker, IEater, ISleeper, ICoder
{
    public void Work() { /* OK */ }
    public void Eat() { /* OK */ }
    public void Sleep() { /* OK */ }
    public void Code() { /* OK */ }
    // No Design() or Test() methods needed!
}

public class Tester : IWorker, IEater, ISleeper, ITester
{
    public void Work() { /* OK */ }
    public void Eat() { /* OK */ }
    public void Sleep() { /* OK */ }
    public void Test() { /* OK */ }
    // No Code() or Design() methods needed!
}

public class Robot : IWorker, ICoder  // Robots don't eat or sleep!
{
    public void Work() { /* OK */ }
    public void Code() { /* OK */ }
}
```
## What is Dependency Inversion Principle ?
High-level modules shouldn't depend on low-level modules. Both should depend on abstractions.
or :
Can you change the database/email provider/service without modifying your business logic classes? If yes, follows DIP

Depend on interfaces/abstractions, not concrete implementations.

**Bad Example**
```C#
// ❌ HIGH-LEVEL depends on LOW-LEVEL concretions
public class OrderService  // High-level (business logic)
{
    private SqlDatabase _database = new SqlDatabase(); // ❌ Direct dependency
    
    public void ProcessOrder(Order order)
    {
        _database.Save(order);  // Tight coupling to SQL Server
    }
}

public class SqlDatabase  // Low-level (implementation detail)
{
    public void Save(Order order)
    {
        // SQL Server specific code
    }
}
```

**Good Example**:
```C# 
// 1. ABSTRACTION (interface) that both depend on
public interface IOrderRepository
{
    void Save(Order order);
}

// 2. HIGH-LEVEL depends on ABSTRACTION
public class OrderService  // Business logic
{
    private readonly IOrderRepository _repository;
    
    // ✅ DEPENDENCY INJECTED via abstraction
    public OrderService(IOrderRepository repository)
    {
        _repository = repository;  // Depends on interface, not concrete class
    }
    
    public void ProcessOrder(Order order)
    {
        _repository.Save(order);  // Doesn't care about implementation
    }
}

// 3. LOW-LEVEL depends on SAME ABSTRACTION
public class SqlOrderRepository : IOrderRepository  // SQL implementation
{
    public void Save(Order order)
    {
        // SQL Server specific code
    }
}

public class MongoOrderRepository : IOrderRepository  // MongoDB implementation
{
    public void Save(Order order)
    {
        // MongoDB specific code
    }
}

public class TestOrderRepository : IOrderRepository  // Test/Mock implementation
{
    public void Save(Order order)
    {
        // In-memory for testing
    }
}

// 4. CONFIGURATION (Composition Root) decides implementation
var sqlRepo = new SqlOrderRepository();
var orderService = new OrderService(sqlRepo);  // Inject dependency

// OR switch implementations easily:
var mongoRepo = new MongoOrderRepository();
var orderService = new OrderService(mongoRepo);  // Same OrderService works!
```