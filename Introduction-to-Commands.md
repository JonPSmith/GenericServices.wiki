The primary job that GenericServices does is standardise the interface between the User Interface (UI) and the database using Entity Framework (EF). GenericServices provides commands for List, Detail, Create, Update and Delete of data. All the commands apart from Delete can work either directly with the database (EF) classes or via [Data Transfer Objects - DTOs](http://msdn.microsoft.com/en-us/magazine/ee236638.aspx).

### Direct or indirect data access via a DTO 
Each command, apart from Delete, can work with either a database (EF) classes or a DTO. See the section called [[Why DTOs?]] to hear why DTOs are so useful.

The commands work out whether the type/class you provided is one or the other of these and takes appropriate action. 
* If the given type inherits from EfGenericDTO/EfGenericDTOAsync then it will do certain transformations on the data. See [PostsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs) for example of using DTO with commands.
* Otherwise it assumes the given type is a database (EF) class and then directly accesses that data. See [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs) for example of direct access to database class.

### Use of status feedback
GenericServices tries to provide superior error checking and reporting back to the user. It does this by validating and then catching any errors at each level in the system and feeding them back in a human readable form, or if successful it provides an appropriate success message. For a full review of all the validation levels available to the developer I recommend you read my Simple-Talk article
[Catching Bad Data in Entity Framework](https://www.simple-talk.com/dotnet/.net-framework/catching-bad-data-in-entity-framework/).
 
All commands, apart apart from `ListService` return a status class. If the method is successful the property `.IsValid` is true and the property `SuccessMessage` has a confirmation message. 
If the property `.IsValid` is false then the List property `Errors` contains a list of errors. 
This is done via a [`ISuccessOrErrors`](https://github.com/JonPSmith/GenericServices/blob/master/GenericLibsBase/ISuccessOrErrors.cs) interface/class found the GenericLibsBase. 

* The Create, Update and Delete methods in GenericServices provide useful information as to how their operation went. For instance it traps any validation errors found by EF and a small subset of SQL errors and returns them as human friendly strings. It also provides a human friendly confirmation message if the method was successful. 

* The `DetailService` and `UpdateSetupService` methods also returns a [`ISuccessOrErrors<T>`](https://github.com/JonPSmith/GenericServices/blob/master/GenericLibsBase/Core/SuccessOrErrors.Generic.cs) which can catch if the specific item is missing. This can happen if another user deletes some data in between the time that a list of items appears on the screen this user clicks on a link that calls the `DetailService` or `UpdateSetupService`. If this is unlikely to happen you can ignore the result, but if this error happens the result will be null.

**Note:** The status success message and some of the error messages use the name of the class type in it, e.g. for a successful update of the class `Person` you would get the message *"Successfully updated Person."*. You can change the name used in DTO type accesses by overriding the property `DataItemName`. You cannot override the name in a direct access command on a database class.

### Sync/Async support
All the commands support both synchronous (sync) and asynchronous (async) access to the data. Async has become fairly easy since .NET 4.5 and provides better scalability for web applications. Examples are:
- Data class (Tag), sync [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs)
- Data class (Tag), async [TagsAsyncController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsAsyncController.cs)

If you don't know anything about async/await in MVC then I recommend 
* [this video by Rowan Miller](http://channel9.msdn.com/events/TechEd/NorthAmerica/2013/DEV-B337#fbid=) for why async is useful.
* My article [The .NET 4.5 async/await feature in Promise and Practice](https://www.simple-talk.com/dotnet/.net-framework/the-.net-4.5-asyncawait-feature-in-promise-and-practice/)

