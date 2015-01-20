All the GenericServices methods, like [[ListService]], have a common constructor pattern, see below (`xxx` is the name of the service):

```C#
public xxxService(IGenericServicesDbContext db)
```

The `IGenericServicesDbContext` interface conforms to the basic Entity Framework DbContext, so for this to work you need to add the `IGenericServicesDbContext` to your DbContext, i.e. 

```C#
public class SampleWebAppDb : DbContext, IGenericServicesDbContext
{
   //... etc.
```

You can see an example of this in the definition of [DbContext in SampleMvcWebApp](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/DataLayer/DataClasses/SampleWebAppDb.cs). Do read the [[Dependency Injection]] section how this interface makes wiring up GenericServices easy to do.

