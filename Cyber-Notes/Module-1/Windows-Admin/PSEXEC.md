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