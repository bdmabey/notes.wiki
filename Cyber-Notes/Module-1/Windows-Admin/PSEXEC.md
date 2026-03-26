What is psexec?

* psexec is a lightweight command-line utility. It allows you to execute processes on remote windows pcs.
* It is commonly used by both administrators and attackers.

Key Characteristics

* No client software installation required.
* Full interactivity for console applications.
* Can run processes under different user accounts.
* Can target multiple computers simultaneously.
* Credentials are encrypted in transit.
* Supports copying executables to the remote system before running them.

Prerequisites

* File and Print Sharing must be enabled.
* The default Admin$ share must exist on the remote system.
  * Can be discovered with `net share`
* The account running psexec must have admin access on the remote system.
* TCP port 445 (SMB) must be accessible between the two systems.

Syntax Reference

* `\\computer[,comp2,comp3,etc | @file` - Sets the target remote computer. Can give a list.
  * `@file` - Specifies a text file that contains a target computer per line.
* `-u <user>` - Specifies a user for authentication. Use domain\\user for a domain account.
* `p <pass>` - Password for the `-u` account.
* `-s` - Run the remote process as the SYSTEM account.
* `-h` - Elevate to the account's highest available token.
* `-l` - Run as a limited user.
* `-e` - Does not load the specified user profile.
* `-i [session]` - Run interactively on the specified desktop session. Required for interactive console apps.
* `-d` - Don't wait for the process to terminate.
* `-c` - Copy the specified executable to the remote pc.
* `-f` - Force copy even if it already exists.
* `-v` - Copy only if the local file is newer.
* `-w <dir>` - Set the working directory for the remote process.
* `-n <sec>` - Connection timeout in seconds.
* `-r <service>` - Specify a custom name for the remote service.
* `-a <n,n,...>` - Set CPU affinity.
* `-x` - Display the UI on the winlogon secure desktop.
* `-priority` - Run at a different priority
  * `-low | -belownormal | -abovenormal | -high | -realtime | -background`
* `-accepteula` - Suppresses the EULA license dialog.
* `-nobanner` - Suppress the startup banner and copyright message.
* `cmd` - The program to execute on the remote system.
* `arguments` - Arguments passed to the program.

Examples

* `psexec -i \\<remotepc> cmd` - Runs an interactive cmd on the remote pc.
* `psexec \\<remotepc> ipconfig /all` - Runs ipconfig on remote system but see results locally.