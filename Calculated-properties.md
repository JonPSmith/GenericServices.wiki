There are many instances where a database property isn't available with the exact data you need. Here are some examples:

1. * The name is in parts, e.g. `FirstName`, `LastName` and you want to display it as one string.
2. * You would like a count of the number of orders a customer has.
3. * You would like someone's age today when the database contains their date of birth.

The most obvious way is to add a new property like `public string FullName { get { return FirstName + " " + LastName ; } }` to the data class. This works fine until we use DTOs in GenericServices, which is 90% of the cases. This is because we use AutoMapper's 'projection' to create a LINQ expression that will translate into a direct SQL command. For reasons I won't go into here EF cannot handle projections that have calculated properties like FullName above, but will throw an exception. We therefore need a way round this when using DTOs.

There are quite a few ways to do this, but I will explain the standard way GenericServices does this first and then describe the alternatives.

### Recommended way of handling calculated properties
GenericServices uses the open-source library [DelegateDecompiler](https://github.com/hazzik/DelegateDecompiler). This provides a way to mark these calculated properties and then have them converted into the correct form for LINQ projections. 



#### Notes:
 
1. While you can use a `[Computed]` property for simple `.Count()` or `.Any()` then we recommend you use AutoMapper's [Aggregation](https://github.com/AutoMapper/AutoMapper/wiki/Queryable-Extensions#aggregations). These is simple for those two cases and slightly quicker.
2. 







* You could add a [computed column](http://technet.microsoft.com/en-us/library/ms191250%28v=sql.105%29.aspx) to the SQL database to provide the value. Limited to columns in that table.
* 