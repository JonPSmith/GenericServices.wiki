## Configuration of GenericService
GenericServices can be configured via the static class `ServicesConfiguration`.
The following static properties or methods are available via `ServicesConfiguration`, 
e.g. `ServicesConfiguration.SqlErrorDict()`. 
Note that the default GenericServices will provide all the normal commands. 
Configuration just adds extra features, like logging.

#### List of properties/commands

### SqlErrorDict for catching SQL errors
The `SaveChangesWithChecking()` method, which is used inside all the GenericService methods for commiting changes to the database, catches `SqlException` errors and checks them against the codes in the `SqlErrorDict`. If codes are present it returns the associated error message. If not then it lets the exception ripple up.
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
