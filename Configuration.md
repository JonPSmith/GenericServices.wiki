## Configuration of GenericService
GenericServices can be configured via the static class `ServicesConfiguration`.
The following static properties or methods are available via `ServicesConfiguration`, 
e.g. `ServicesConfiguration.SqlErrorDict()`. 
Note that the default GenericServices will provide all the normal commands. 
Configuration just adds extra features, like logging.

#### List of properties/commands

- SqlErrorDict items: default is sql error codes 547 (foreign key constraint) and 2601 (index constaint)
  - `IReadOnlyDictionary<int, string> SqlErrorDict` This contains a dictionary which 
the extention method `.SaveChangesWithChecking()` (sync and Async) checks when it gets
a SQLException. This allows the developer to trap those errors and provide a user
friendly errror message instead of an exception.
  - `void ClearSqlErrorDict()` This clears the dictionary of all entries. 
Note: By default SqlErrorDict contains two error codes.
  - `void AddToSqlErrorDict(int sqlErrorNumber, string errorText)` This adds an
entry in the table. If an entry for that key exist it updates that entry.
- Logging items:  default is no logging.
  - Property `Func<string, IGenericLogger> SetLoggerMethod` Providing a method of the required 
signiture will allow logging to be accessed via `GetLogger` method (see next)
  - `IGenericLogger GetLogger( string name)` This with create a logger with the name as
given by the string. 
- Catching exceptions via RealiseSingleWithChecking
  - `RealiseSingleException RealiseSingleExceptionMethod` If you set this property to a method of
the given delegate signiture then that method is called if an exception happens when 
'.RealiseSingleWithChecking' is called inside GetDetails or GetOriginal. This can intercept 
exceptions and turn them into errors. This property is used by GenericSecurity to catch
permission errors.
