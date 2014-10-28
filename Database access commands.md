## List of database  commands

#### Introduction
The primary job that GenericServices does is standardise the interface between the User Interface (UI) and the database using Entity Framework (EF). GenericServices provides commands for List, Detail, Create, Update and Delete of data. All the commands apart from Delete can work either directly with the database (EF) classes or via [Data Transfer Objects - DTOs](http://msdn.microsoft.com/en-us/magazine/ee236638.aspx).

The power of working with DTOs is that the data can be 'shaped' to and from the User Interface. This is useful as often the user wants to see a more user-friendly version of the data.

#### Summary
The commands listed below work on either a class that is used in the EF database, called data class from now on, or a DTO class that inherits from EfGenericDto or EfGenericDtoAsync. Most commands can work with either a data class or a DTO

You can see examples of a ASP.NET MVC controller using these commands:
- Data class (Tag), synchonous [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs)
- Data class (Tag), async [TagsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsAsyncController.cs)
- DTO (DetailPostDto), sync [PostsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs)
- DTO (DetailedPostDtoAsync), async [PostsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsAsyncController.cs)

#### Full list of commands

##### ListService: 
This returns an IQueryable list of the type T. Where T is either data class or DTO. 
If T is the data class then it simply returns that. 
If T is a DTO inherited from either EfGenericDto (sync) or EfGenericDtoAsync (async)
then the data properties are copied over using a convention-based object-object mapping 
(see [AutoMapper](http://automapper.org/)). This allows the data to be 'shaped'. 
See [SimplePostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/SimplePostDto.cs)
for an example of this. The commands are:

- `IQueryable<T> GetAll<T>()`

Note that the ListService is not sync or async, but returns `IQueryable`. 
Therefore you add a LINQ command on the end, e.g `.ToList()` or `.ToListAsync()`

##### DetailService/DetailServiceAsync : 
This finds an item in the database using its primary key(s). You specify what type of
class you want returned by providing the type T. 
If T is the data class then it simply returns that. 
If T is a DTO inherited from either EfGenericDto (sync) or EfGenericDtoAsync (async)
then the data properties are copied over using a convention-based object-object mapping 
(see [AutoMapper](http://automapper.org/)). This allows the data to be 'shaped'.
See [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/DetailPostDto.cs)
for an example of this.
The commands are:

- `ISuccessErrors<T> GetDetail<T>( param object [] keys)` - sync
- `Task<ISuccessErrors<T>> GetDetailAsync<T>( param object [] keys)` - async

Note that the status contains any errors caused by missing data 
(or sql security errors if GenericSecurity is used). 
If there is an error then the result will be a new, empty class. This may throw an error
somewhere else due to not filled in items, so checking the status is best.


##### CreateSetupService/CreateSetupServiceAsync: 
This is used to get a class to show to the user so they can 
fill in the properties etc to create a new data item. 
You define what you require by providing of type T, 
where T is either a data class or a DTO of the right type. 

If the item is a DTO then method `SetupSecondaryData` is optionally called. 
This allows the developer to overide `SetupSecondaryData` and add any other property setup
needed in the Dto. See [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/DetailPostDto.cs)
for an example of overriding `SetupSecondaryData`.
The commands are:

- `T GetDto<T>()` - sync
- `Task<T> GetDtoAsync<T>()` - async

##### CreateService/CreateServiceAsync
This creates a new data item from the class it is provided. 
The provided class should be either a class used in the EF database or
a DTO which must be inherited from `EfGenericDto` or `EfGenericDtoAsync` respectively.
This class must contain a property, or properties, that are the primary keys of the class 
and these keys must already been filled in (see CreateSetupService/CreateSetupServiceAsync above).

If the data T is a DTO then it calls the `CopyDtoToData` method which only copies over the 
properties in the DTO that have public setters into the original data. This gives the developer 
the option of excluding updates of certain properties if they so which. 
Also the developer can override the method `CopyDtoToData` to incorportate their own 
processes to set the right values of the properties before calling `base.CopyDtoToData`
(see example in [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/DetailPostDto.cs)).
The commands are:

- `ISuccessOrErrors Create( newData)` - sync
- `Task<ISuccessOrErrors> CreateAsync( newData)` - async

The `ISuccessOrErrors` class returns a status. If successful the property `.IsValid` is true and
the property `SuccessMessage` has a confirmation message. If the property `.IsValid` is false 
then the List property `Errors` contains a list of errors. 
If the status is not valid then the command calls `SetupSecondaryData`
to ensure any secondary properties needed to create the item are set 
(see CreateSetupServices above on why this is called).

One other command exists in the DTO version, called `ResetDto( dto)`. 
This should be called if there any model errors as, if required, it calls `SetupSecondaryData`
to ensure any secondary properties needed to create the item are set. 
The two versions of this command are:

- `TDto ResetDto( dto)` - sync
- `TDto ResetDtoAsync( dto)` -async

 
##### UpdateSetupService/UpdateSetupServiceAsync
This reads the data of an existing item in the database using its primary key(s). 
You specify what type of class you want returned by providing the type T.
If T is the data class then it simply returns the data found in the database.

If the item is a DTO then, like CreateSetupService, the data is copied from the 
linked data class using convention-based object-object mapping(see [AutoMapper](http://automapper.org/))
and the method `SetupSecondaryData` is optionally called. This allows the developer to
overide `SetupSecondaryData` and calculate any other properties needed in the Dto.
See an example of a DTO based UpdateSetup/Update action in
[PostsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsAsyncController.cs).
The commands are:

- `ISuccessErrors<T> GetOriginal<T>( param object [] keys)` - sync
- `Task<ISuccessErrors<T>> GetOriginalAsync<T>( param object [] keys)` - async

Note that the status contains any errors caused by missing data or sql security errors. 
If there is an error then the result will be a new, empty class. This may throw an error
somewhere else due to not filled in items, so checking the status is best.

##### UpdateService/UpdateServiceAsync
This updates a data item in the database using the data handed to it. The data, which can be a data class
or DTO which inherits from EfGenericDto/EfGenericDtoAsync, must have the primary key(s) of the
item to update correctly set. 

In the case of a data item it simply replaces all the data in the original data item. 
In the case of a DTO then the method loads the original data item and then it copies over the 
properties in the DTO that have public setters into the original data. 
This gives the developer the option of excluding updates of certain properties if they so which. 
Also, just like in the CreateService, the developer can override the 
method `CopyDtoToData` to incorportate their own processes to set the right values of the properties.
(see example in [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/DetailPostDto.cs)).
The commands are:

- `ISuccessOrErrors Update( updatedData)` - sync
- `Task<ISuccessOrErrors> UpdateAsync( updatedDto)` - async
- `TDto ResetDto( dto)`
- `TDto ResetDtoAsync( dto)`

See CreateService/CreateServiceAsync for explanation of `ISuccessOrErrors` and `ResetDto()`. 


##### DeleteService/DeleteAsyncService
The delete services: 
- `Delete' deletes a data item from the database using its primary key(s). 
- 'DeleteWithRelationships' provides the developer with a function that is called with the entity to delete and allows it to remove any other entities that it likes. All the removes will be committed together so if one remove fails then all the deletes are rolled back.
The commands are:

- `ISuccessOrErrors Delete<T>( param object [] keys)` - sync
- `ISuccessOrErrors DeleteWithRelationships<TEntity>(
Func<IGenericServicesDbContext, TEntity, ISuccessOrErrors> removeRelationships,
            params object[] key' - sync
- `Task<ISuccessOrErrors> DeleteAsync<T>( param object [] keys)` - async
- `Task<ISuccessOrErrors> DeleteWithRelationships<TEntity>(
Func<IGenericServicesDbContext, TEntity, Taks<ISuccessOrErrors>> removeRelationshipsAsync,
            params object[] key' - sync

See CreateService/CreateServiceAsync for explanation of `ISuccessOrErrors`. 

#### Other available commands 

- `SaveChangesWithChecking()` (sync and Async) is used in all the GenericServices to 
commit any changes to the database. It returns an ISuccessOrErrors status saying whether 
the save was succesful. It catches Validation Errors and some SQL Errors 
(see SqlErrorDict above) and returns Errors in the status rather than throwing an exception.
- `ISuccessOrErrors<T> RealiseSingleWithErrorChecking<T>(this IQueryable<T> request)` (sync and Async)
is used in various commands to produce a single or null item from an IQueryable request.
It checks for certain exceptions using `RealiseSingleWithChecking(exception, callingMethodName)` 
and will return an error rather than an exception if RealiseSingleWithChecking can turn the
Exception into a useful error message.