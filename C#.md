#why to use IQueryable for sql queries ?!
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


# what is the differencne between IEnumerable and IQueryable in C#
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

# what is the differencne between IEnumerable and IEnumertor in C# ?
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

# what is IEnumerable in C# ?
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

# what is the differencne between List and Dictionary Collections ?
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

# what is the differencne between ArrayList and Hashtable ?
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


# what is the difference between Array and ArrayList ? 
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

# Abstract keyword: 
The abstract keyword declares that a type cannot be instantiated directly and must be inherited by a derived class/record.

Key points:
 - Cannot create: new AbstractType()
 - Must be inherited
 - Can contain abstract members that derived types must implement

# What are collections in C# and what are their types? 
collection are used to store, manage and manipulate data.

type of collection: 
 - Normal collections : (ArrayList, Hashtable, queue, stack) Basics
 - Concurrent : thread safe
 - Generic: Dictionary<TKey, TValue>, List<T>, Queue<T>

Dictionary<TKey, TValue> is generic version of Hashtable.
List<T>  is generic version of ArrayList.

# What are Generics in C# ?
 * Introduce the concept of type parameters to .NET
 * Allow you to define type-safe data structures

# When and Why to Use Generics in a Real Application ? 
 * Working with Collections:(List<T>, Dictionary<TKey, TValue>, etc.
 * Creating Reusable Libraries: (e.g., a Repository<T> class, a Logger<T>, a generic Helper method).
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

# Entity Framework Core: Owned Entity Types & Value Objects
### 1. Introduction: The Problem We're Solving
The Flat Class Anti-Pattern
<pre><span class="token comment">// ❌ ANTI-PATTERN: Unstructured data</span>
<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Customer</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">int</span></span> Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> Street <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> City <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> ZipCode <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> Country <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> PhoneNumber <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> PhoneCountryCode <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span></pre>

Problems: 
<ul><li><p class="ds-markdown-paragraph"><span>No logical grouping</span></p></li><li><p class="ds-markdown-paragraph"><span>Hard to maintain</span></p></li><li><p class="ds-markdown-paragraph"><span>Poor domain representation</span></p></li><li><p class="ds-markdown-paragraph"><span>Business logic scattered</span></p></li></ul>


<h2><strong><span>2. Core Concepts</span></strong></h2>

<h3><strong><span>What are Owned Entity Types?</span></strong></h3>
<p class="ds-markdown-paragraph"><span>Owned Types are classes that don't have their own identity and are conceptually part of another entity.</span></p>
<div class="ds-scroll-area _1210dd7"><div class="ds-scroll-area__gutters" style="position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 230px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; top: calc(var(--container-height) - 12px); height: 8px;"><div class="ds-scroll-area__horizontal-bar" style="display: none;"></div></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 8px; bottom: calc(0px - var(--container-height) + 8px); width: 8px;"><div class="ds-scroll-area__vertical-bar" style="display: none;"></div></div></div><table><thead><tr><th><strong><span>Entities</span></strong></th><th><strong><span>Value Objects</span></strong></th></tr></thead><tbody><tr><td><span>Have identity</span></td><td><span>No identity</span></td></tr><tr><td><span>Tracked by ID</span></td><td><span>Tracked by values</span></td></tr><tr><td><span>Can stand alone</span></td><td><span>Only exist within parent</span></td></tr><tr><td><span>Mutable</span></td><td><span>Typically immutable</span></td></tr></tbody></table></div>



### Basic Example: Address Value Object: 
<pre><span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Customer</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">int</span></span> Id <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> Name <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Owned Entity - Value Object</span>
    <span class="token keyword">public</span> <span class="token return-type class-name">Address</span> ShippingAddress <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name">Address</span> BillingAddress <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
<span class="token punctuation">}</span>

<span class="token keyword">public</span> <span class="token keyword">class</span> <span class="token class-name">Address</span>
<span class="token punctuation">{</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> Street <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> City <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> ZipCode <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> Country <span class="token punctuation">{</span> <span class="token keyword">get</span><span class="token punctuation">;</span> <span class="token keyword">set</span><span class="token punctuation">;</span> <span class="token punctuation">}</span>
    
    <span class="token comment">// Business logic</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">bool</span></span> <span class="token function">IsDomestic</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> Country <span class="token operator">==</span> <span class="token string">"USA"</span><span class="token punctuation">;</span>
    <span class="token keyword">public</span> <span class="token return-type class-name"><span class="token keyword">string</span></span> <span class="token function">GetFullAddress</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token interpolation-string"><span class="token string">$"</span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">Street</span><span class="token punctuation">}</span></span><span class="token string">, </span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">City</span><span class="token punctuation">}</span></span><span class="token string">, </span><span class="token interpolation"><span class="token punctuation">{</span><span class="token expression language-csharp">ZipCode</span><span class="token punctuation">}</span></span><span class="token string">"</span></span><span class="token punctuation">;</span>
<span class="token punctuation">}</span></pre>

### Configuration in DbContext
<pre><span class="token keyword">protected</span> <span class="token keyword">override</span> <span class="token return-type class-name"><span class="token keyword">void</span></span> <span class="token function">OnModelCreating</span><span class="token punctuation">(</span><span class="token class-name">ModelBuilder</span> modelBuilder<span class="token punctuation">)</span>
<span class="token punctuation">{</span>
    modelBuilder<span class="token punctuation">.</span><span class="token generic-method"><span class="token function">Entity</span><span class="token generic class-name"><span class="token punctuation">&lt;</span>Customer<span class="token punctuation">&gt;</span></span></span><span class="token punctuation">(</span>entity <span class="token operator">=&gt;</span>
    <span class="token punctuation">{</span>
        <span class="token comment">// Configure ShippingAddress as owned type</span>
        entity<span class="token punctuation">.</span><span class="token function">OwnsOne</span><span class="token punctuation">(</span>c <span class="token operator">=&gt;</span> c<span class="token punctuation">.</span>ShippingAddress<span class="token punctuation">,</span> address <span class="token operator">=&gt;</span>
        <span class="token punctuation">{</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>Street<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"ShippingStreet"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>City<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"ShippingCity"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>ZipCode<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"ShippingZipCode"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>Country<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"ShippingCountry"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        
        <span class="token comment">// Configure BillingAddress as owned type</span>
        entity<span class="token punctuation">.</span><span class="token function">OwnsOne</span><span class="token punctuation">(</span>c <span class="token operator">=&gt;</span> c<span class="token punctuation">.</span>BillingAddress<span class="token punctuation">,</span> address <span class="token operator">=&gt;</span>
        <span class="token punctuation">{</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>Street<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"BillingStreet"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>City<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"BillingCity"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>ZipCode<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"BillingZipCode"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
            address<span class="token punctuation">.</span><span class="token function">Property</span><span class="token punctuation">(</span>a <span class="token operator">=&gt;</span> a<span class="token punctuation">.</span>Country<span class="token punctuation">)</span><span class="token punctuation">.</span><span class="token function">HasColumnName</span><span class="token punctuation">(</span><span class="token string">"BillingCountry"</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
        <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
    <span class="token punctuation">}</span><span class="token punctuation">)</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span></pre>

### Database Representation: 
<pre><span class="token keyword">CREATE</span> <span class="token keyword">TABLE</span> Customers <span class="token punctuation">(</span>
    Id <span class="token keyword">INT</span> <span class="token keyword">PRIMARY</span> <span class="token keyword">KEY</span><span class="token punctuation">,</span>
    Name NVARCHAR<span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    
    <span class="token comment">-- Shipping Address columns</span>
    ShippingStreet NVARCHAR<span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    ShippingCity NVARCHAR<span class="token punctuation">(</span><span class="token number">50</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    ShippingZipCode NVARCHAR<span class="token punctuation">(</span><span class="token number">20</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    ShippingCountry NVARCHAR<span class="token punctuation">(</span><span class="token number">50</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    
    <span class="token comment">-- Billing Address columns</span>
    BillingStreet NVARCHAR<span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    BillingCity NVARCHAR<span class="token punctuation">(</span><span class="token number">50</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    BillingZipCode NVARCHAR<span class="token punctuation">(</span><span class="token number">20</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    BillingCountry NVARCHAR<span class="token punctuation">(</span><span class="token number">50</span><span class="token punctuation">)</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span></pre>

<h2><strong><span>6. Best Practices &amp; Patterns</span></strong></h2>
<h3><strong><span>When to Use Owned Types</span></strong></h3>
<p class="ds-markdown-paragraph"><span>✅ </span><strong><span>Good Candidates:</span></strong></p>
<ul><li><p class="ds-markdown-paragraph"><span>Address information</span></p></li><li><p class="ds-markdown-paragraph"><span>Money/Currency amounts</span></p></li><li><p class="ds-markdown-paragraph"><span>Personal name (FirstName, LastName, MiddleName)</span></p></li><li><p class="ds-markdown-paragraph"><span>Contact information</span></p></li><li><p class="ds-markdown-paragraph"><span>Measurement units</span></p></li><li><p class="ds-markdown-paragraph"><span>Complex configuration objects</span></p></li></ul>
<h3><strong><span>When to Avoid Owned Types</span></strong></h3>
<p class="ds-markdown-paragraph"><span>❌ </span><strong><span>Poor Candidates:</span></strong></p>
<ul><li><p class="ds-markdown-paragraph"><span>Objects that need independent existence</span></p></li><li><p class="ds-markdown-paragraph"><span>Entities with their own business identity</span></p></li><li><p class="ds-markdown-paragraph"><span>Objects shared across multiple aggregate roots</span></p></li><li><p class="ds-markdown-paragraph"><span>When you need to query them independently</span></p></li></ul>