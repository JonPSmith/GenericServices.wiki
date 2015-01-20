There are plenty of times you just want to transform the data or access a calculated property. In these cases the DTO is really easy to write. Here are some examples:

* [ListCustomerDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/CustomerServices/ListCustomerDto.cs) which is only used for listing Customers.
* [CrudSalesOrderDetailDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/OrdersServices/CrudSalesOrderDetailDto.cs) that is used for list, detail, create and update.

As you can see the main parts are:

1. The properties you want, with the right names to cause the copy. See [[DTO data copying]].
   - You might want to add attributes to a property that help the presentation layer, like `[DataType(DataType.Currency)]` or validation attributes like `[StringLength(25)]`
   - In the [CrudSalesOrderDetailDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/OrdersServices/CrudSalesOrderDetailDto.cs) you will see the use of the `[DoNotCopyBackToDatabase]` attribute. The name says what it does.
2. You must override the `SupportedFunctions` property say what methods this DTO supports. This is safety check to stop the wrong DTO being used in the wrong place.  
  - The `CrudFunctions` enum is a set of flags. You can find its definition in [EfGenericDtoBase.cs](https://github.com/JonPSmith/GenericServices/blob/master/GenericServices/Core/EfGenericDtoBase.cs)

### See what GenericServices saves you doing
You might like to look at the commented out definition of `ListQueryUntracked` in [ListSalesOrderDto.cs](https://github.com/JonPSmith/SampleMvcWebAppComplex/blob/master/ServiceLayer/OrdersServices/ListSalesOrderDto.cs) to see what you would need to do if GenericServices did not use AutoMapper and DelegateDecompiler. As you can see its not that hard to write your own copying, but that example is only for list. When you have hundreds of DTOs and two-way copying it gets boring, and you have to check them all.