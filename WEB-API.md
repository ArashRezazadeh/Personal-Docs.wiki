## What is the difference Rest API and Web API ?
`Web API` = Any API over web (SOAP, REST, RPC, GraphQL, etc.)

`REST API` = Specific architectural style using HTTP principles

REST API (Subset of Web APIs)
* Follows REST constraints (stateless, cacheable, uniform interface)

* Uses HTTP methods as verbs (`GET`, `POST`, `PUT`, `DELETE`)

* Resource-based URLs (`/users/123` not `/getUser?id=123`)

* Typically returns JSON/XML

## What are REST guidlines ?
1. Client-Server Architecture
- Separation of concerns
- UI separate from data storage

2. Stateless
- No client context stored on server between requests
- Each request contains all needed information

3. Cacheable
- Responses must define themselves as cacheable or not

4.Uniform Interface: 
- Resource identification: Each resource has unique URI
```txt
/users/123         # NOT /getUser?id=123
/users/123/orders  # Sub-resource
```
- Resource manipulation through representations: Client has representation (JSON/XML) of resource

- Self-descriptive messages: Each message has enough info to process it

- HATEOAS (Hypermedia as the Engine of Application State): Responses include links to related actions

```json
{
  "id": 123,
  "name": "John",
  "_links": {
    "self": { "href": "/users/123" },
    "orders": { "href": "/users/123/orders" }
  }
}
```

5. Layered System
* Client doesn't know if it's connecting to end server or intermediary (proxies, load balancers)

RESTful HTTP Practices:

```txt
# CORRECT RESTful design
GET    /users          # List users
GET    /users/1        # Get user 1
POST   /users          # Create user
PUT    /users/1        # Update user 1 (full replace)
PATCH  /users/1        # Partial update
DELETE /users/1        # Delete user 1

# HTTP Status Codes
200 OK                 # Success
201 Created            # Resource created
204 No Content         # Success, no body
400 Bad Request        # Client error
404 Not Found          # Resource doesn't exist
500 Internal Error     # Server error

# Headers
Content-Type: application/json
Accept: application/json
Location: /users/123   # For 201 responses
```

## what is the difference between REST and RESTful ?
`REST` = Architectural style/constraints (the theory)

`RESTful` = Implementation following REST principles (the practice)

REST (The Specification)
* Set of 6 constraints (client-server, stateless, cacheable, uniform interface, layered system, code-on-demand)
* Academic definition by Roy Fielding
* The "rulebook"

RESTful (The Implementation)
* API that follows REST principles
* "REST-like" or "mostly REST-compliant"

## What is Token-based authentication ?
Client gets a token after login, uses it for subsequent requests (instead of sending credentials each time).

Example (JWT Token):
```csharp 
// 1. Login (get token)
POST /api/auth/login
Body: { "username": "john", "password": "secret" }

Response: {
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}

// 2. Use token in future requests
GET /api/orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

// Server validates token without database lookup
```
Token Structure (JWT):

```txt
Header.Payload.Signature
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.     # Header (algorithm, type)
eyJzdWIiOiIxMjM0IiwibmFtZSI6IkpvaG4ifQ.   # Payload (data: user id, name, expiry)
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV         # Signature (verifies token)
```

## what are the main return type supported by in web api ? 

1. HttpResponseMessage (Low-level control)
```csharp 
public HttpResponseMessage Get()
{
    var response = Request.CreateResponse(HttpStatusCode.OK, new { Name = "John" });
    response.Headers.Add("X-Custom", "Value");
    response.Content.Headers.Expires = DateTimeOffset.Now.AddHours(1);
    return response;
}
```

2. IHttpActionResult (Preferred in Web API 2+)
```csharp
public IHttpActionResult Get()
{
    var user = new { Name = "John" };
    
    // Helper methods:
    return Ok(user);                      // 200 OK
    return NotFound();                    // 404
    return BadRequest("Invalid data");    // 400
    return Content(HttpStatusCode.Accepted, user); // Custom status
    return Redirect("https://example.com"); // 302
}
```

## What is difference between IActionResult and IHttpActionResult ? 
`IHttpActionResult` = Web API 2 ([ASP.NET](https://asp.net/))
`IActionResult` = [ASP.NET](https://asp.net/) Core (unified for MVC & Web API)

## What is Content Negotiation in Web Api?
Content Negotiation = Web API automatically returns data in the format the client requests (JSON, XML, etc.).
```http 
GET /api/users/1
Accept: application/json  → Returns JSON
Accept: application/xml   → Returns XML
Accept: text/csv         → Returns CSV (if configured)
```

## What is MediaTypeFormatter class in Web Api ?
`MediaTypeFormatter` = Class that serializes/deserializes data to/from HTTP messages (JSON, XML, CSV, etc.).

Example (Custom CSV Formatter):
```csharp 
public class CsvFormatter : MediaTypeFormatter
{
    public CsvFormatter()
    {
        SupportedMediaTypes.Add(new MediaTypeHeaderValue("text/csv"));
    }
    
    public override Task WriteToStreamAsync(Type type, object value, 
        Stream stream, HttpContent content, TransportContext context)
    {
        // Convert object to CSV
        var csv = ConvertToCsv(value);
        var writer = new StreamWriter(stream);
        return writer.WriteAsync(csv);
    }
    
    public override bool CanReadType(Type type) => false; // Read-only
    public override bool CanWriteType(Type type) => true;
}
```
Register in Web API:

```csharp 
public static void Configure(HttpConfiguration config)
{
    config.Formatters.Add(new CsvFormatter());
    // Now supports: Accept: text/csv
}
```

Purpose: Extend Web API to support different data formats beyond JSON/XML.

## What are Response Codes in Web API ?

1xx: Informational
`100 Continue` - Server ready for request body

`102 Processing` - Request being processed

2xx: Success
`200 OK` - Request succeeded

`201 Created` - Resource created (POST success)

`204 No Content` - Success but no response body

`202 Accepted` - Request accepted for processing

3xx: Redirection
`301 Moved Permanently` - Resource moved permanently

`302 Found` - Temporary redirect

`304 Not Modified` - Cached version still valid

4xx: Client Errors
`400 Bad Request` - Invalid request syntax

`401 Unauthorized` - Authentication needed

`403 Forbidden` - Authenticated but no permission

`404 Not Found` - Resource doesn't exist

`405 Method Not Allowed` - HTTP method not supported

`409 Conflict` - Resource state conflict

429 Too Many Requests - Rate limiting

5xx: Server Errors
`500 Internal Server Error` - Generic server error

`502 Bad Gateway` - Invalid response from upstream

`503 Service Unavailable` - Server down/maintenance

`504 Gateway Timeout` - Upstream timeout