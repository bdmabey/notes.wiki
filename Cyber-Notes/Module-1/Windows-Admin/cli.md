Windows CLI Commands

* `powershell start cmd -v runAs` - Run the command prompt as an Admin. 
  * This will open another command prompt as an admin.
* `driverquery` - Lists all installed driver.
  * This will display all drivers. It will even show ones that you won't find in device manager.
* `cd` - Changes directory.
* `systeminfo` - Shows pc's details.
  * This will show more information than what is in the GUI.
* `set` - Shows the pc's environment variables.
* `prompt` - Changes the default text shown before entering commands.
  * `$G` - Add this if you want to see the carrot at the end.
* `clip` - Copies an item to the clipboard.
  * For example, `dir | clip` copies all the content of the present working directory to the clipboard.
* `assoc` - Lists programs and the extensions they are associated with.
* `title` - Changes the title of the cmd window.
* `fc` - Compares two similar files.
  * Quick command to see the differences between files.
  * `fc <file-1> <file-2>`
* `cipher` - Wipes free space and encrypts data.
  * On a pc deleted files remain accessible to you. They are technically not deleted under the hood.
  * This command will wipe the drive clean and encrypt such files.
* `netstat -an` - Shows open ports, ip addresses, and states.
* `color` - Changes the text color of command prompt.
  * `color attr` - Enter to see what colors you can change to.
* `ipconfig` - Shows information about ip addresses and connections.
  * `/release` - Releases ip.
  * `/renew` - Requests ip.
  * `/all` - Shows all ip info.
* `sfc` - System file checker.
  * This command scans your computer for corrupt files and repairs them.
* `powercfg` - Controls configurable power settings.
  * You can use this command with its several extensions to show information about the power state of your pc.
  * `powercfg /engergy` - Generate battery health report.
* `dir` - Lists items in a directory.
* `del` - Deletes a file.
* `attrib +h +s <folder_name>` - hides a folder.
  * `attrib -h -s -r <folder_name>` - shows the folder.
* `start website-address` - goes to the website from the command line.
* `tree` - Shows the tree of the current drive/specified drive.
* `ver` - Shows the version of the OS.
* `tasklist` - Shows open programs
* `taskkill` - Terminates a running task.
  * `taskkill /IM "task.exe" /F`
* `date` - Shows/changes the current date.
* `time` - Shows/changes the current time.
* `vol` - Shows the serial number/label info of the current drive.
* `dism` - Runs the deployment image service management tool.
* `mkdir` - Creates a folder.
* `rmdir` - Deletes a folder.
* `more` - Shows more info or content of a file.
* `move` - Moves a file/folder to specified location.
* `ren` - Renames a file.
* `cls` - Same as clear on linux.
* `exit` - Exits the command line.
* `shutdown` - Shuts down/restarts/hibernates/sleeps the computer.
  * `/r` - restart
  * `/h` - hibernate
  * `/s` - shutdown