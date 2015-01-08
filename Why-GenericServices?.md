Generic Services is a .NET class library to help build a Service Layer, sometimes called the Application layer. This is an appliction layer that acts as a facard/adapter between your data service layers and your User Interface or HTTP service. Its aim is to make the creation of the service layer simple while providing robust implementations of standard database. 

## What inspired GenericServices?
This project was inspired by my experience of building complex analysis, modelling and data visualisation web applications which had both a MVC razor UI and a RESTfull API (see [Spatial Modeller](http://selectiveanalytics.com/about-us/spatial-modeller/)). In this project I found the Service Layer, plus [Data Transfer Objects - DTOs](http://msdn.microsoft.com/en-us/magazine/ee236638.aspx) is the best way to solve this mismatch. 

### Why is the service layer so useful? 
I believe that in any reasonably complex application the data model should be defined by the business process/data and not by how the user wants to see the data. By adding a service layer to shape/transform the data we keep the data model focused solely on the business needs and do not allow it to be contaminated by features that are only used for display. The problem is that the Service Layer takes a lot of work to write, especially with all the mapping from data classes to DTOs. 

However when you look at the Service Layer it is filled with lots of code that is very similar, with just different data classes. That suggested that it was a prime candidate for building some sort of library to automate as much of this as possible. I therefore researched a number of approaches to solve this and finally came up with a solution using C#'s Generic classes. The result - the GenericServices library.

## What are the key benefits of GenericServices?
Below I have listed the key features that I think GenericServices provides. They are:
* **It provides a standard interface to the database.**
GenericServices has standard commands to list, show detail, create, update and delete data in the database. These commands have a fixed interface with just the class/data changing. This means the code in the presentation layer is very standard and simple. They also provide robust error checking and feedback. 
* **It handles the complexities of mapping from the database to DTOs.**
In many cases you just have to write a class that inherits from the standard GenericDto/GenericDtoAsync class and add you properties and set one flag. GenericServices will then handle the copying/shaping of the data between the database and the presentation layer.
* **It is designed to produce efficient Entity Framework calls.**
GenericServices works with the data queries at the `IQueryable<>` level. This means they are turned into direct SQL calls to the database, thus stopping unnecessary in-memory conversion of data.
* **It provides efficient calculated parameters.**
Sometimes we might like a calculated parameter, like the sum total of all line items in an order. GenericServices, with the help of other open-source libraries, provides a simple mechanism for doing this while still retaining the efficiency of the final SQL command.
* **It supports both sync and async access.**
Since .NET 4.5 the use of async access to the database is really simple and has advantages for scalability of web sites or RESTfull services. See my article [The .NET 4.5 async/await feature in Promise and Practice](https://www.simple-talk.com/dotnet/.net-framework/the-.net-4.5-asyncawait-feature-in-promise-and-practice/) for more on that.
* **It has a whole range of extension points.**
With any library there comes a point where it doesn't quite do what you need. GenericServices assumes it can't handle every case so in DTO mode it provides virtual properties and methods that can be overridden to achieve the exact features you need.
* **It is well test and documented.**
As well as over 250 Unit Tests I have developed two sample implementations of a MVC application - one fairly simple and one on a more complex database. 


