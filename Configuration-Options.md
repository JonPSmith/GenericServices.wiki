## Configuration of GenericService
GenericServices can be configured via the static class `GenericServicesConfig`.
The following static properties or methods are available via `GenericServicesConfig`, 
e.g. `GenericServicesConfig.SqlErrorDict()`. 
Note that the default GenericServicesConfig should be suitable for most applications. 

## List of properties/commands

### Dictionary for catching SQL errors
When writing to the database SQL validates the data in various ways defined by the database. Normally any error at this level would cause an Exception. However in GenericServices we provide a way to catch specific SQL errors that we are able to report in a useful way. Please see the section called *DbUpdateException during SaveChanges* in my Simple-Talk article [Catching Bad Data in Entity Framework](https://www.simple-talk.com/dotnet/.net-framework/catching-bad-data-in-entity-framework/).

This is implemented by having the `SaveChangesWithChecking()` method, which is used inside all the GenericService methods for committing changes to the database, catch any `SqlException` errors and checking them against the codes in the `SqlErrorDict`. If codes are present it returns the associated error message. If not then it lets the exception ripple up as normal.
- `IReadOnlyDictionary<int, string> SqlErrorDict` This contains a dictionary which 
the extention method `.SaveChangesWithChecking()` (sync and Async) checks when it gets
a SQLException. This allows the developer to trap those errors and provide a user
friendly errror message instead of an exception.
- `void ClearSqlErrorDict()` This clears the dictionary of all entries. 
- `void AddToSqlErrorDict(int sqlErrorNumber, string errorText)` This adds an
entry in the table. If an entry for that key exist it updates that entry.
Note: By default the SqlErrorDict contains two sql error codes, 547 (foreign key constraint) and 2601 (index constraint)

### Catching exceptions via RealiseSingleWithChecking
`RealiseSingleExceptionMethod` is called if an exception happens when 
'.RealiseSingleWithChecking' is called inside GetDetails or GetOriginal. This can intercept 
exceptions and turn them into errors.This property is used by GenericSecurity to catch
permission errors.
  - `RealiseSingleException RealiseSingleExceptionMethod` Set this to your method. If not given then exceptions are not caught.

### Control use of [DelegateDecompiler](https://github.com/hazzik/DelegateDecompiler)

GenericServices supports the use of DelegateDecompiler to allow calculated properties to be added to EF data classes. 

`UseDelegateDecompilerWhereNeeded` (Default true) If set to true then it will look at the TEntity class and any associated TEntity classes to see if any of its properties have the `[Computed]` attribute and will enable to use of `.DecompileAsync()` in all data reads.

If set to false then GenericServices will not check for `[Computed]` attribute in TEntity classes. However you can manually force the use of `.DecompileAsync()` by overriding the `ForceNeedDecompile` in the DTO and setting it to true.