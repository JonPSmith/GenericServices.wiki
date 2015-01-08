## ListService
The `ListService` is used to return a list of items from the database. It returns an `IQueryable<>` list of the type T. Where T is either data class or DTO. If T is the data class then it simply returns that. 
If T is a DTO inherited from either EfGenericDto (sync) or EfGenericDtoAsync (async)
then the data properties are copied over using a convention-based object-object mapping 
(see [AutoMapper](http://automapper.org/)). This allows the data to be 'shaped'. 
See [SimplePostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/SimplePostDto.cs) for an example of this. 

The `ListService` has a single command:

- `IQueryable<T> GetAll<T>()`

The returned `IQueryable<T>` list can have further commands applied to it. This allows you to order, filter, page, include, select etc.  

Note that the `ListService` is not sync or async, but returns `IQueryable`. 
Therefore you add a LINQ command on the end, e.g `.ToList()` or `.ToListAsync()`.
You can see this by comparing the `return` statements in the `Index` action from the: 
* [Sync version](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs) of the Posts Controller which uses `.ToList()`.
* [Async version](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsAsyncController.cs) of the Posts Controller which uses `.ToListAsync()`.

## DetailService (sync and async)
This finds an item in the database using its primary key(s). You specify what type of
class you want returned by providing the type T. 
If T is the data class then it simply returns that. 
If T is a DTO inherited from either EfGenericDto (sync) or EfGenericDtoAsync (async)
then the data properties are copied over using a convention-based object-object mapping 
(see [AutoMapper](http://automapper.org/)). This allows the data to be 'shaped'.
See [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/Concrete/DetailPostDto.cs)
for an example of this.
The commands are:

- `ISuccessErrors<T> GetDetail<T>( param object [] keys)` - sync. See [PostsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs) `Details` action.
- `Task<ISuccessErrors<T>> GetDetailAsync<T>( param object [] keys)` - async. See [PostsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsAsyncController.cs) `DetailsAsync` action.

**Notes:**
* The direct version of the `GetDetail` will only return the specific class and no includes can be added. If you wish to access related tables that the class links to then you should use the DTO version which gives you much more control. (You could place a `virtual` on the related class/table, but that isn't very efficient so we do not recommend it).
* The returns status (see [Introduction to Commands, Feedback](https://github.com/JonPSmith/GenericServices/wiki/Introduction-to-Commands#feedback-errorssuccess) for explanation) contains any errors caused by missing data 
(or sql security errors if GenericSecurity is used). 
If there is an error then the result will be a new, empty class. This may throw an error
somewhere else due to not filled in items, so checking the status is best.
