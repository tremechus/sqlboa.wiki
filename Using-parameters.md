Statements can use parameter insertion.  There are several options:

**?**  
Substitute an unnamed parameter.  This is primarily to support running sql that a program would use.  
Example:

`select * from artist where artistid = ?`

**:id**  
Substitute a named parameter.  The same named parameter can be used in a statement but the value will only be prompted for once and the value shared for all occurrences of the parameter.  
Example:

`select * from artist where artistid = :123`

**\#id**  
Global parameter.  This value will be pulled from a global map that is shared by all statements.  This simplifies using the same value across multiple statements.  
Example:

`select * from artist where artistid = #123`

`select * from album where artistid = #123`

Running these two statements will prepopulate the parameter dialog with the global value.

**{replace}**  
Text substitution parameter.  This will preprocess the sql statement with the parameter value before executing it.  
Example:

`select * from album {where}`

The popup will prompt for the value of 'where', it will then replace {where} with the value of the parameter before executing the statement





