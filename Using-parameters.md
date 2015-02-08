Statements can use parameter insertion.  There are several options:

**?**  
Substitute an unnamed parameter.  This is primarily to support running sql that a program would use.  
Example:

`select * from artist where artistid = ?`

**:id**  
Substitute a named parameter.  The parameter will look up previous values used for this name in the current sheet.  
Example:

`select * from artist where artistid = :123`

`select * from album where artistid = :123`

In this case the parameter will use the param map associated with the current sheet, other sheets can and will have independent values for the same parameter name.

**\#id**  
Global parameter.  This value will be pulled from a global map that is shared by all sheets.  This simplifies using the same value across multiple sheets.  
Example:

`select * from artist where artistid = #123`

`select * from album where artistid = #123`

In this case the param lookup will use the global param map that spans all sheets

**{replace}**  
Text substitution parameter.  This will preprocess the sql statement with the parameter value before executing it.  
Example:

`select * from album {where}`

The popup will prompt for the value of 'where', it will then replace {where} with the value of the parameter before executing the statement





