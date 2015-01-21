[Dependency Injection](http://www.codeproject.com/Articles/25380/Dependency-Injection-with-Autofac) (DI) is a really helpful way of linking up different classes at run time. If you don't know about it then follow the link above or Google it, or ignore it as you can use GenericServices without it if you like - see [a unit test](https://github.com/JonPSmith/GenericServices/blob/master/Tests/UnitTests/Group08CrudServices/Test02PostsDirect.cs) for examples of that.

However I really like DI and have come up with a really nice way to implement it in MVC. Therefore I spent some time making sure GenericServices worked well with DI. I will give you links to the key parts in [SampleMvcWedApp](http://samplemvcwebapp.net/) that makes GenericServices work with with DI. 

### A worked example
Taking the [SampleMvcWebApp](https://github.com/JonPSmith/SampleMvcWebApp) application as an example here is how DI has been set up in it. NOTE: I use [AutoFac](http://autofac.org/) as my chosen DI tool, but any DI will work.

#### 1. DataLayer
1. Its important to put the `IGenericServicesDbContext` on your DbContext - see [[IGenericServicesDbContext]]
2. I have a class called [`DataLayerModule`](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/DataLayer/Startup/DataLayerModule.cs), which is AutoFac Module, is called at startup by the Service Layer. If you look at this you will see it:
  - Registers any classes with interfaces, called AutoWire (in my case there aren't any)
  - It then sets up DbContext `SampleWebAppDb` as both itself, so that the BizLayer could use it, and as `IGenericServicesDbContext` for GenericServices to use it. Note the use of `InstancePerLifetimeScope` which is important but isn't a GenericServices thing, but an Entity Framework/AutoFac thing (look it up if interested - it is important).

#### 2. ServiceLayer
1. The [`ServiceLayerModule`](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/Startup/ServiceLayerModule.cs), again an AutoFac Module, this:
  - Calls the `DataLayerModule` (and the BizLayerModule if one existed). 
  - AutoWire any classes with interfaces in the Service Layer (I don't think there are any, but to be sure)
  - **Important**. It Autowires the GenericServices assembly using the line of code below. This is what makes the GenericServices methods available.

```C#
      builder.RegisterAssemblyTypes(typeof(IListService).Assembly).AsImplementedInterfaces();
```

#### 3. PresentationLayer
1. In the [`WebUiInitialise`](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Infrastructure/WebUiInitialise.cs) class the following happens:
  - It calls the static method `AutofacDi.SetupDependency()` is called, which registers the `ServiceLayerModule`, which in turn registers anything else. I don't have any interfaces in the PresentationLayer so I don't have to register this 
  - It sets up the MVC dependency resolver
2. I also override the DefaultModelBinder in the [Global.asax.cs](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Global.asax.cs) with the [`DiModelBinder`](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Infrastructure/DiModelBinder.cs). This is my clever way of getting the services injected into the Action Method calls. Look at any of the controllers on how this looks.

### A footnote
You might see that I do not use interfaces on either the data classes or the DTOs. The problem is that Entity Framework cannot work with Interfaces. It was therefore simpler to use DTOs directly as well.

From the DI/decoupling point of view this isn't a good idea, but after looking at it long and hard I decided to go this way. There are ways round it but they are nasty.