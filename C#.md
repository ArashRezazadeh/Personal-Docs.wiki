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
    $baseUrl = "http://localhost:5294"
    $testEndpoint = "/product?pageSize=10"
    $fullUrl = $baseUrl + $testEndpoint;

    $params = @{
       Uri = $fullUrl
       Headers = @{
         "Accept" = "application/json"
       }
    }
    $response = Invoke-WebRequest @params

    $xPaginationHeader = $response.Headers["X-Pagination"]
    $xPagination = $xPaginationHeader | ConvertFrom-Json 

    $nextPageUrl = $baseUrl + $xPagination.NextPageUrl

    $response = Invoke-WebRequest -Uri $nextPageUrl
    $jsonContent = $response.Content | ConvertFrom-Json

    $jsonContent | Format-Table -AutoSize | Out-String | Write-Host


another way to doing that:

    $body = @{
        FullName = "Garry Cabrera"
        Email = "garry@example.com"
        EventName = "C# Conference"
        EventDate = "2025-12-01"
        ConfirmEmail = "garry@example.com"
        DaysAttending = 5
      }
     $jsonBody = $body | ConvertTo-Json
     Invoke-RestMethod -Uri 'http://localhost:5217/api

# What is a Dapper Type Handler?
Dapper is a micro-ORM that maps database results to C# objects. When it encounters a type it doesn't know how to handle automatically, or when you need custom conversion logic, you can create a type handler.

### When You Would Use This:
1. Database stores GUIDs as strings (VARCHAR) but C# uses Guid
2. Legacy databases with non-standard GUID formats
3. Cross-database compatibility where some databases handle GUIDs differently

### How This GuidHandler Works:
    using Dapper;
    using System.Data;

    public class GuidTypeHandler : SqlMapper.TypeHandler<Guid>
    {
      public override void SetValue(IDbDataParameter parameter, Guid value)
      {
          parameter.Value = value.ToString();
      }
                       
      public override Guid Parse(object value)
      {
          return Guid.Parse((string)value);
      }
    }