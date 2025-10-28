* refers to the current HTTP request context within the ASP.NET Core pipeline
* provides access to the current HTTP request/response context


What information does HttpContext contain?
* Request data (headers, method, path, query string, body)

* Response data (status code, headers)

* User information (authentication, claims)

* Connection info (remote IP, local IP)

* Service providers (for dependency injection)

* TraceIdentifier - a unique identifier for the request