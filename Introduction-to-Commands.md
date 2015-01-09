The primary job that GenericServices does is standardise the interface between the User Interface (UI) and the database using Entity Framework (EF). GenericServices provides commands for List, Detail, Create, Update and Delete of data. All the commands apart from Delete can work either directly with the database (EF) classes or via [Data Transfer Objects - DTOs](http://msdn.microsoft.com/en-us/magazine/ee236638.aspx).

# Direct or indirect data access via a DTO 
Each command, apart from Delete, can work with either a database (EF) classes or a DTO. The commands work out whether the type/class you provided is one or the other of these and takes appropriate action. 
* If the given type inherits from GenericDTO/GenericDTOAsync then it will do certain transformations on the data. See [PostsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs) for example of using DTO with commands.
* Otherwise it assumes the given type is a database (EF) class and then directly accesses that data. See [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs) for example of direct access to database class.

# The database-to-DTO and DTO-to-database copying
We use [AutoMapper's projection method](https://github.com/AutoMapper/AutoMapper/wiki/Projection) to do the database-to-DTO or DTO-to-database using LINQ. This uses a convention-based mapping that tries to link up by name and type. 

AutoMapper is really sophisticated with many options which you can read about in the [AutoMapper Wiki](https://github.com/AutoMapper/AutoMapper/wiki). However to save you time I will list the ones that I use the most:
- **Match by name/Type**. If you have an `int` property in your databases class called `CustomerID` and another `int` property called `CustomerId` in your DTO then it will copy the data (see note below for exception).
- [**Flattening**](https://github.com/AutoMapper/AutoMapper/wiki/Flattening). If a database class called `Product` has a relationship such that it can access a property by writing `ProductCategory.Name` then adding the same name without the full stop, i.e. `ProductCategoryName`, with the right type to the DTO will access that property.
- [**Aggregation**](https://github.com/AutoMapper/AutoMapper/wiki/Queryable-Extensions#aggregations). AutoMapper allows you some simple, but powerful aggregations, with the most useful being Count. If I have a property called `Orders`, which is a collection of all orders placed by a customer then having a property called `OrdersCount` in the DTO will return the number of orders.

**NOTE:** When coping data from a DTO to a database class if a DTO property has the GenericServices attribute called `[DoNotCopyBackToDatabase]` that property will NOT be copied back to the database class. 
**This is a very important attribute as allows the developer to stop certain properties from being updated by the user, e.g. MySalary**. This provides a similar capability to the `[Bind()]` attribute on MVC action parameters.

# Feedback errors/success
The Create, Update and Delete methods in GenericServices provide useful information as to how their operation went. For instance it traps any validation errors found by EF and a small subset of SQL errors and returns them as human friendly strings. It also provides a human friendly confirmation message if the method was successful. This is done via a [`ISuccessOrErrors`](https://github.com/JonPSmith/GenericServices/blob/master/GenericLibsBase/ISuccessOrErrors.cs) class found the GenericLibsBase. 

The Detail method also returns a [`ISuccessOrErrors<T>`](https://github.com/JonPSmith/GenericServices/blob/master/GenericLibsBase/Core/SuccessOrErrors.Generic.cs) which can catch if the specific item is missing. This can happen if another user deletes some data in between the time that a list of items appears on the screen this user clicks on a link that calls the DetailService. If this is unlikely to happen you can ignore the result, but if this error happens the result will be null.

# Sync/Async support
All the commands support both synchronous (sync) and asynchronous (async) access to the data. Async has become fairly easy since .NET 4.5 and provides better scalability for web applications. Examples are:
- Data class (Tag), sync [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs)
- Data class (Tag), async [TagsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsAsyncController.cs)

If you don't know anything about async/await in MVC then I recommend 
* [this video by Rowan Miller](http://channel9.msdn.com/events/TechEd/NorthAmerica/2013/DEV-B337#fbid=) for why async is useful.
* My article [The .NET 4.5 async/await feature in Promise and Practice](https://www.simple-talk.com/dotnet/.net-framework/the-.net-4.5-asyncawait-feature-in-promise-and-practice/)

