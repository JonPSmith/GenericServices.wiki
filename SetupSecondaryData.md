There are times when you need to provide the user with extra information when creating or updating a database entry. This is where the  EfGenericDto virtual method `SetupSecondaryData` is really useful.

A good example is [SampleMvcWebApp Create Post](http://samplemvcwebapp.net/Posts/Create) - lick the link to go to that page. You will see it has two lists:

1. **Bloggers**, which is a dropdownlist of possible authors for the post.
2. **Tags**, which is a multiselectlist of tags to go with the new post.

If you look at the code for the [DetailPostDto.cs](https://github.com/JonPSmith/SampleMvcWebApp/blob/master/ServiceLayer/PostServices/DetailPostDto.cs) you will see that it overrides quite a few of the methods. I won't go through it in detail, but to give you an overview:

1. `SetupSecondaryData` is overridden to produce the data needed to display the possible Bloggers and Tags.
2. `CreateDataFromDto` and `UpdateDataFromDto` are needed to take the user's selection and convert it back to the form the database needs.

### Other examples

* [NewOrderDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/OrdersServices/NewOrderDto.cs) - simply setting a dynamic variable.
* [CreateLineItemDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/OrdersServices/CreateLineItemDto.cs) - the DTO needed to grab the DbContext and `SetupSecondaryData` provides it.

### What to do when you DO NOT need `SetupSecondaryData`

As a safety precaution the default `SetupSecondaryData` will throw an exception if called. That way I cannot forget it. If you don't need `SetupSecondaryData` then set you need to set the flag `DoesNotNeedSetup` in the `SupportedFunctions` property. See [CrudCustomerDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/CustomerServices/CrudCustomerDto.cs) for an example.
