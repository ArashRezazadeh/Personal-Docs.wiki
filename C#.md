# new way of injecting services into class

     public class ProductReadService(AppDbContext context) : IProductsService
     {
        // The 'context' parameter is automatically available throughout the class
     }

a new C# feature called Primary Constructors that was introduced in C# 12 (.NET 8). It's not a replacement for dependency injection, but rather a more concise syntax for constructor parameter declaration.



# AsReadOnly()
* The AsReadOnly() method creates a read-only wrapper around your List<EventRegistrationDTO>. This means:

* Prevents modification: The list cannot be modified (no adding, removing, or replacing items)

* Still allows reading: You can still access items by index, iterate through them, etc.

Wrapper, not copy: It doesn't create a new list - it wraps the existing list with a read-only interface
### Best Practice Recommendation
* Returning collections from public API methods
* Sharing data between components where modification should be prevented
* Working with immutable data transfer objects (DTOs)







# Context.HttpContext
refers to the current HTTP request context within the ASP.NET Core pipeline
provides access to the current HTTP request/response context


### What information does HttpContext contain?

* Request data (headers, method, path, query string, body)

* Response data (status code, headers)

* User information (authentication, claims)

* Connection info (remote IP, local IP)

* Service providers (for dependency injection)

* TraceIdentifier - a unique identifier for the request

# Testing API in PowerShell
