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
