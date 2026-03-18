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