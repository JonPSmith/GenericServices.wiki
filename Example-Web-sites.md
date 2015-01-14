The primary example web site is [SampleMvcWebApp](http://samplemvcwebapp.net/). This is designed to show the basic usage of GenericServices. However it was written before [[Calculated Properties]] where introduced in later releases, so it does not use the DelegateDecompiler and its `Computed` attributes.

SampleMvcWebApp is made up of three layers:

* A DataLayer containing simple database around blog posts
* A ServiceLayer which contains the DTOs inheriting from GenericServices' `EfGenericDto` \ `EfGenericDtoAsync` 
* A Presentation Layer, SampleMvcWebApp, consisting of an ASP.NET MVC5 web application.

**Note:** There is no Business Layer as this is only about data access and display.

The SampleMvcWebApp has embedded code descriptions in a number of places - look for [Explanation of the code](http://samplemvcwebapp.net/Posts/CodeView) links normally on the right hand side above any data. 


### Presentation Layer
Each layer has some GenericService code in it. Let us start at the Presentation Layer and work down.

#### GenericService commands in Controllers
The Controllers in the MVC application give you a good look at how to use each command: [[ListService]], [[DetailService]], [[UpdateService]], [[CreateService]] and [[DeleteService]]. If you look at each controller you will see the code is identical apart from the classes. That is good as its easy to copy and ultimately it can be created automatically by scaffolding. You might like to compare:

1. [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs), which uses direct database accesses, apart from the List display.
2. [PostController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs), which uses DTOs throughout.

#### Sync and Async versions
SampleMvcWebApp also has two sets of controller for `Tag` and `Post` access, one using synchronous access methods and one using async access. These give you a chance to compare the two and see the differences. The two pairs are:

1. [TagsController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsController.cs) (sync) and [TagsControllerAsync](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/TagsControllerAsync.cs) (async).
2. [PostController](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsController.cs) (sync) and [PostControllerAsync](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/SampleWebApp/Controllers/PostsControllerAsync.cs)

### ServiceLayer
This contains a whole load of DTOs. Some are simple, like [TagListDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/TagServices/TagListDto.cs) and some are much more complicated, like [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/DetailPostDto.cs) which will be covered later.

I suggest you look at [TagListDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/TagServices/TagListDto.cs) and see the basic form. Note the need for the overriding of the `SupportedFunctions` that is used to check that the DTO is not used for services it is not designed for. 

The [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/DetailPostDto.cs) is much more complicated. The reason for this is that this DTO provides supporting data to help the user when creating or updating a `Post`. If try updating or creating a new Post on the [SampleMvcWebApp](http://samplemvcwebapp.net/) while looking at the code it should make sense.

Finially you might like to compare [DetailPostDto](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/DetailPostDto.cs) with [DetailPostDtoAsync](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/DetailPostDtoAsync.cs). This will allow you to see the differences in how they are written.

### DataLayer
The DataLayer is only slightly affected by GenericServices. The key thing is that the [`SampleWebAppDb`](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/DataLayer/DataClasses/SampleWebAppDb.cs) which inherits from DbContext has the interface `IGenericServicesDbContext` added to it. This is really important.














