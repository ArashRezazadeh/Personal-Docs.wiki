public class ProductReadService(AppDbContext context) : IProductsService
{
    // The 'context' parameter is automatically available throughout the class
}

a new C# feature called Primary Constructors that was introduced in C# 12 (.NET 8). It's not a replacement for dependency injection, but rather a more concise syntax for constructor parameter declaration.