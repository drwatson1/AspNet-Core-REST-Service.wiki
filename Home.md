Welcome to the ASP.Net Core RESTful Service  wiki!

## Cross-Origin Resource Sharing (CORS)

*Quote from an [MDN article](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)*:
> Cross-Origin Resource Sharing (CORS) is a mechanism that uses additional HTTP headers to tell a browser to let a web application running at one origin (domain) have permission to access selected resources from a server at a different origin. A web application makes a cross-origin HTTP request when it requests a resource that has a different origin (domain, protocol, and port) than its own origin.

By default, all origins, methods and headers are allowed. If you want more control you can adjust CORS-policy in [Startup.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/Startup.cs#L121).

More information can be found in the [official documentation](https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.1).

## Dependency Injection

[Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) is a form of [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) that supports the [dependency inversion design principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle).  
This project uses [Autofac](https://autofaccn.readthedocs.io/en/latest/) as an [IoC Container](https://martinfowler.com/articles/injection.html) but it can be replaced with any other if you will.

First of all, you must configure a container. There are two methods to do this in the `Startup.cs` - [ConfigureContainer](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/Startup.cs#L97) and [ConfigureProductionContainer](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/Startup.cs#L107). The later only gets called if your environment is Production. Read comments in these methods to get more information.

You can place your registration there directly, but I don't recommend that. According to the official documentation a recommended way is to use so called [modules](https://autofaccn.readthedocs.io/en/latest/configuration/modules.html). The project already has a default module ([Configuration\AutofacModules\DefaultModule.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Configuration/AutofacModules/DefaultModule.cs)) that you can use for your own. Just register your components and services there and have fun. For example:

```csharp
builder.RegisterType<Repo.ProductsRepo>().As<Repo.IProductsRepo>().SingleInstance();
```

If you add a new module, please, don't remember to add it to a container in one of the methods - `ConfigureContainer` or `ConfigureProductionContainer`:

```csharp
builder.RegisterModule<DefaultModule>();
```

Second, you typically use registered types and interfaces in constructors of your controllers or of other services.

```csharp
IProductsRepo ProductsRepo { get; }

public ProductsController(IProductsRepo productsRepo)
{
    ProductsRepo = productsRepo ?? throw new ArgumentNullException(nameof(productsRepo));
}
```

`productsRepo` parameter will be autowired by the container.

You can read more on this in the [official Autofac documentation](https://autofaccn.readthedocs.io/en/latest/).

## AutoMapper

When you create a web-service it is a common case to map one object to another. For example, you may want to map entity read from DB to DTO (Data Transmission Object) to return it as a response. You can write your own code to do that mapping or use a ready-made solution.  Automapper is a solution to this problem.

*Quote from the [official site](https://automapper.org/):*
> AutoMapper is a simple little library built to solve a deceptively complex problem - getting rid of code that mapped one object to another

The detailed information about using it in different cases you can get from an [official documentation](https://automapper.readthedocs.io/en/latest/).

As an additional advantage of using Automapper, you get a segregation of mapping code from using it. Here we will focus on the most common cases and some simple examples to give you a starting point.

Automapper is already configured for you and ready to use. It is integrated with Autofac so you can inject IMapper interface to your services or controllers, or you can use Autofac to resolve services in mapping code! All the mapping code gathered in so called `profiles`. Profile is a class inherited from [Automapper.Profile](https://automapper.readthedocs.io/en/latest/Configuration.html#profile-instances). The project already has one for demo purposes (see [Configuration\AutoMapperProfiles\DefaultProfile.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Configuration/AutoMapperProfiles/DefaultProfile.cs)). You can use that one or add as many profiles as you want. To add profile you must create a new class derived from `AutoMapper.Profile`. At startup time your profile will be discovered and loaded automatically. If you want to use some service registered in DI-container just inject its interface in profile contructor.

Let's say for example you need to return Dto.Product object from some method of your controller, but you have Model.Product in your code. First of all, we should create a mapping from Model.Product to Dto.Product. This can be done in [Configuration\AutoMapperProfiles\DefaultProfile.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Configuration/AutoMapperProfiles/DefaultProfile.cs):

```csharp
  CreateMap<Model.Product, Dto.Product>();
```

Second, use it in your [controller](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/Controllers/ProductsController.cs#L31):

```csharp
  [HttpGet]
  public IEnumerable<Dto.Product> Get()
  {
      return ProductsRepo.Get().Select(Mapper.Map<Dto.Product>);
  }
```

Let's see a couple of examples of how to configure mappings:

```csharp
cfg.CreateMap<Model.Product, Dto.Product>()
  // Using a custom constructor
  .ConstructUsing(src => new Dto.Product(src.Id))
  // Using a custom formatting
  .ForMember(x => x.Date, o => o.ResolveUsing((src, dest, destMember, context) =>
    $"{src.Year}-{src.Month:D2}-{src.Day:D2}"))
  // Calculated value from another fields of original object
  .ForMember(x => x.Contract, o => o.ResolveUsing((src, dest, destMember, context) =>
    $"{src.Contract.Number} from {src.Contract.Date}"))
  .AfterMap((src, dest, ctx) =>
  {
    // Resolve service from DI-container
    dest.SupplierName = c.Options.CreateInstance<ISuppliersRepo>().GetById(src.SupplierId);
  });
```

## Logging

Each server in a production environment must log information messages and errors. There are many libraries to do this. This project template use [Serilog](https://serilog.net/). You don't need to do any configuration. All things are configured for you and will work without any additional configuration.

To use a logger you must inject `ILogger<YourClass>` interface into any controller or service as usual you don in any ASP.Net Core application. Here's an example:

```csharp
public class ProductsContoller
{
  ILogger Logger { get; }

  public ProductsContoller(ILogger<ProductsContoller> logger)
  {
    Logger = logger ?? throw new ArgumentNullException(nameof(logger));
  }

  public IActionResult Create(int id, [FromBody]Dto.UpdateProduct newProductDto)
  {
    // ... other code
    Logger.LogInformation("New product was created: {@product}", createdProduct);
    // some more code
  }
}
```

You can use `Error`, `Warning` and so on instead of `Information` in the example above. By default, `Debug` is used as a minimum log level for a development environment and `Warning` for a production one, but you can adjust it in [appsettings.json](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/appsettings.json#L4) file.

Log files are created in %AppData%/Logs folder, specific to the current process user. For example, if your server runs by AppService user than the folder will be `C:\Users\AppService\AppData\Roaming\Logs`. A name of the file is the same as a service main assembly name with '.txt' extension. Log files are rotated each day and the folder stores log files for last 30 days.

If you want you can change log file folder in [settings](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/dbfa32dec7416d5f1ae69224ff592f3b47f3a2fb/ProjectTemplates/ReferenceProject/appsettings.json#L14) as well as any other Serilog options. More information about using and configuring Serilog you can get in the [official documentation](https://serilog.net/).

## Cache control

In the most cases, you don't want to allow a browser to cache server responses. The project use [Filters/CacheControlFilter.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Filters/CacheControlFilter.cs) to add `cache-control` header to all responses for any of `GET` requests. It will be enough for the most cases, but you can change it as needed.

## Unhandled exceptions handling

If something goes wrong and a server has crashed, we want to know what have been happened exactly and where it is. It is extremely helpful to log all of the unhandled exceptions.

By default ASP.Net Core returns `500 Internal Server error` HTTP status with the exception message and call stack in case of any exceptions. But this is not a recommended way to report errors for REST-services. Typically we want to return 401 status code if requested object not found, 403 if the action does not permitted and so on.

The project contains [Middleware/ExceptionMiddleware.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Middleware/ExceptionMiddleware.cs) to do this. The idea is simple. We just check whether an exception is one of the well-known types and, if so, create and return appropriate HTTP status and response and also log additional information about the exception.

Let's see an example:

```csharp
async Task HandleExceptionAsync(HttpContext context, Exception ex)
{
    int statusCode = 500;

    context.Response.ContentType = "application/json";
    context.Response.StatusCode = statusCode;

    // We can decide what the status code should return
    if (ex is KeyNotFoundException)
    {
        context.Response.StatusCode = StatusCodes.Status404NotFound;
    }
    else if (ex is DuplicateKeyException)
    {
        context.Response.StatusCode = StatusCodes.Status400BadRequest;
    }

    await context.Response.WriteAsync(
        JsonConvert.SerializeObject(
            new ErrorResponse(ex, Environment.IsDevelopment())));

    if (context.Response.StatusCode == StatusCodes.Status500InternalServerError)
    {
        Logger.LogError(ex, "Unhandled exception occurred");
    }
    else
    {
        Logger.LogDebug(ex, "Unhandled exception occurred");
    }
}
```

You should define your own exceptions and handle them here to get the right HTTP status code. For more information obout exceptions see the [official documentation](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters?view=aspnetcore-2.1#exception-filters).

## Content formatting

Formatters are used by ASP.Net Core to deserialize data from request and serialize response. Generally, we want to use JSON for that. The project supply the default options, but but you can ajust them as you want in [Startup.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/b6337c12276e1ef728899b86cb35ac467b8fc04b/ProjectTemplates/ReferenceProject/Startup.cs#L74).

## Using environment variables in configuration options

"Build once - deploy anywhere" is a very useful principle that gives us the ability to easily deploy an app to any environment. Environment variables are a recommended way to store any config options that can vary from one environment to another. If you want to know more about this you can learn [12 Factor Apps Methodology](https://12factor.net/config).

The standard implementation of IConfiguration does not expand environment variables that can be used in configuration options, so we need a wrapper to do this manually. A file [Settings.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Settings.cs) contains helper methods and example settings that can use environment variables.

Let's see an example.

First, let's add some config option to [appsettings.json](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/21d32c04cf0cd8cd0711c5f9cd626f37146fceef/ProjectTemplates/ReferenceProject/appsettings.json#L25) and use env var in it:

```json
"CoolServiceEndpoint": "http://%ENDPOINT_HOST%/cool"
```

Second, we should create a new property in class [Settings](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/21d32c04cf0cd8cd0711c5f9cd626f37146fceef/ProjectTemplates/ReferenceProject/Settings.cs#L18).

```csharp
public static class Settings
{
    public static string GetConnectionString(string name) => Environment.ExpandEnvironmentVariables(Startup.Configuration.GetConnectionString(name));
    public static string Get(string name) => Environment.ExpandEnvironmentVariables(Startup.Configuration[name]);

    public static class Services
    {
        public static string CoolService { get; } = Get("CoolServiceEndpoint");
    }
}
```

Ok, now we are able to set up any options in environment variables but is there "the right" way to set env vars up? Of cause, we can set them up on OS-level and all will work fine. But it is not the only way to do this. In Unix-world, the dot-env files (.env) are a convenient way to set up environment variables.
Luckily, we can use [DotNetEnv](https://github.com/tonerdo/dotnet-env) NuGet-package to do the same thing on Windows.

All that we needed is to create a file with `.env` name and put it near the `appsettings.json` of our app. All configurations are already done in [Startup.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/21d32c04cf0cd8cd0711c5f9cd626f37146fceef/ProjectTemplates/ReferenceProject/Startup.cs#L32) file.

So, let's create this file and add our variable from the example above:

```env
ENDPOINT_HOST=localhost
```

After that the `Settings.Services.CoolService` property will return `http://localhost/cool` value.

## Documenting API

Documentation is a very useful thing for those who will use your API. But creating the documentation is a somewhat borrowing process. Moreover, once you wrote this documentation you have to publish it somewhere.

[Swagger](https://swagger.io/) is a full and comprehensive solution to that problem. API documentation is one of the features. The full list of them you can find on the official site.

This project template use [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore). "Swagger tooling for API's built with ASP.NET Core. Generate beautiful API documentation, including a UI to explore and test operations, directly from your routes, controllers and models" - as written in it's GitHub repo. This library does automatically create an interactive documentation for all controllers' actions and models as an HTML-page that is hosted within your service. You don't need to bother about hosting the documentation anymore. Your service turned self-documenting. You can use standard .Net comments to add more information.

> Once you have an API that can describe itself in Swagger, you've opened the treasure chest of Swagger-based tools including a client generator that can be targeted to a wide range of popular platforms. See [swagger-codegen](https://github.com/swagger-api/swagger-codegen) for more details.

Let's see an example.

In [this line of code](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/24b73356ca31d979d9c8dad6c453c87519d6b1d6/ProjectTemplates/ReferenceProject/Controllers/ProductsController.cs#L39) we set action's description:

```csharp
/// <summary>
/// Get a product by id
/// </summary>
/// <param name="id">A product id</param>
[ProducesResponseType(typeof(Dto.Product), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public Dto.Product GetById(int id)
{
  // implementation
}
```

This is a documentation for a class [Dto.Product](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/master/ProjectTemplates/ReferenceProject/Dto/Product.cs):

```csharp
    /// <summary>
    /// DTO for reading product (-s)
    /// </summary>

    public class Product
    {
        /// <summary>
        /// Product id
        /// </summary>
        public int Id { get; set; }

        /// <summary>
        /// Product name
        /// </summary>
        /// <example>lime</example>
        public string Name { get; set; }
    }
```

To see a result you should run your service and navigate to [http://localhost:5000/swagger](http://localhost:5000/swagger) in your favorite browser. And magic appears :).

All aspects of Swashbuckle configuration gathered in [Configuration/DependenciesConfig.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/24b73356ca31d979d9c8dad6c453c87519d6b1d6/ProjectTemplates/ReferenceProject/Configuration/DependenciesConfig.cs#L11) and [Configuration/MiddlewareConfig.cs](https://github.com/drwatson1/AspNet-Core-REST-Service/blob/24b73356ca31d979d9c8dad6c453c87519d6b1d6/ProjectTemplates/ReferenceProject/Configuration/MiddlewareConfig.cs#L7) files.