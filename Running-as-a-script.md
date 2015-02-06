To execute an entire sheet as a script select the sheet and press CTL-R.

This will ignore whitespace as statement separators and send the entire sheet content as the statement.

This is particularly useful when used in combination with single statement execution of inner statements as seen in the following example.

In this case, with the cursor on the inner statement, pressing CTRL-ENTER executes just the 'select * from artist' because it is surrounded by whitespace.  Pressing CTRL-R (anywhere in the sheet) executes the entire content which in this case executes the 'select count()' statement.

![](https://github.com/tremechus/sqlboa/blob/gh-pages/images/executescript.gif)