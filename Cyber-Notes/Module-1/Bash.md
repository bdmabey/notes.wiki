Bash Basics / Commands:

* `$` - Signifies that you are a regular user.
* `#` - Signifies you are a user with admin privs.
* `ps` - shows processes. Also an easy way to see what shell type you are using.
* `date` - Shows the current date.
* `pwd` - Shows the current working directory.
* `ls` - lists the contents of the current directory.
* `echo` - prints a string of text, value, or variable to the terminal.
  * `-e` - enables interpretation of backslashes.
* `man` - opens up the manual for a command.
* `which` - shows the path for a command.
* `read` - reads input and stores it in a variable.

Bash Scripting:

* Bash scripts end with `.sh`.
* Bash scripts start with a `shebang`. The `shebang` tells the shell to execute via bash shell.
  * `#!/bin/bash`
* `#` - Starts a comment.
* Variables:
  * Let you store data.
  * There are no data types in Bash. It can store numbers/characters/strings/etc.
  * examples:
    * `country=Pakistan` - sets a variable named country to the value Pakistan
    * `same_country=$country` - sets a variable to the same value as `country` Note that `$` is used to access a variable
  * Naming conventions:
    * Should start with a letter or `_`
    * Can contain letters/numbers/`_`
    * Case-sensitive
    * No spaces/special characters
    * Avoid keywords
* Command Line Arguments:
  * `$1` - signals the first argument
  * `$2` - signals the second argument and so on and so forth.
* Writing/Reading Files:
  * `>` - Writes output to given file. This one overwrites.
  * `>>` - Writes to a file. This one appends.
  * `<` - Inputs given file into command.
  * `<<<` - redirects a string to the command.
* Conditional Statements:
  * `if [[condition]]` - starts off the statement.
    * Logical Operators:
      * `-a | &&` - AND
      * `-o | ||` - OR
      * `-lt` - Less Than
      * `-eq` - Equal to
      * `-ne` - Not equal to
      * `-le` - Less Than or Equal to
      * `-gt | -ge` - Greater than | Greater than or equal to
  * `then` - follows after the if statement. The following statement is then ran if the condition is true.
  * `elif` - follows a then statement if you want to test against another condition.
  * `else` - follows if you want to do a default statement if the if conditions is false.
  * `do` - specifies what to do after the else.
  * `fi` - ends the if statement block.
* Looping / Branching:
  * `while [[condition]] ; do` - Checks for the condition to be true. If it is then it will do the statements that follow it.
  * `done` - Signifies the end of the while statement.
  * `for <var> in {range}` - Executes the statements following `do` so long as the variable is in the range.
* Debugging:
  * `set -x` - Bash will print every command that it executes to the terminal preceded by a `+` sign.
  * `$?` - Used to express the exit code of a command. Can check it to see if an error occurred. 0 is success.
  * `set -e` - Exits immediately if any command in the script fails.
* Pattern Substitution
  * `${var//pattern/replacement}` 
    * takes the var and accepts the given pattern, replaces it with the replacement.
    * `//` - enables it for all occurances.
    * `/` - enables for the first occurance.
    * e.g. `1, 2, 3, 4` if sent through to remove spaces would become: `1,2,3,4`