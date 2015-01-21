I believe that in any reasonably complex application the data model should be defined by the business process/data and not by how the user wants to see the data (see [Domain-Driven Design](http://dddcommunity.org/learning-ddd/what_is_ddd/) for more about this type of approach). So, for instance the name of a customer may be stored in the database as Title, FirstName, LastName to allow for different sorting, but the display to a casual user would just want the full name. 

The solution is to shape/transform the data between the lower layers, i.e. the Data Layer and the Business Layer, and the Presentation layer. We then present data classes more attuned to the Presentation Layer's need. This process is normally done in the Service Layer (see [[Architecture Overview]]) and we call these type of classes [Data Transfer Objects - DTOs](http://msdn.microsoft.com/en-us/magazine/ee236638.aspx). 

In fact if you have used ASP.NET MVC before you will have come across these type of classes already. In MVC they are often called [ViewModels](http://www.asp.net/mvc/overview/older-versions/mvc-music-store/mvc-music-store-part-3) and are normally stored in `Models` folder in your MVC application. I use the more generic term DTOs GenericServices, but ViewModels are the same as DTOs in this case.

### The problem of DTOs

As the article in the 'Data Transfer Objects - DTOs' link above says, using DTOs can be hard work. I can attest to that as I hand coded data<->DTO coping in a medium sides application and there was a lot of code and most of it was boring and repetitive! That is why I developed GenericServices.

GenericServices uses AutoMapper to to do the copying, which uses a convention-based mapping method. You can read all about that in [[DTO data copying]].