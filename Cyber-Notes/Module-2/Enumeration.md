### enum4linux

* Linux tool for enumerating Windows/Samba systems.
* Wraps smbclient, rpcclient, net, nmblookup
* Usage:
  * `enum4linux <host>`
    * Runs basic enumeration.
  * `enum4linux -a <host>`
    * Runs full enumeration.
  * Other flags:
    * `-U` - users
    * `-G` - Groups
    * `-S` - Shares
    * `-P` - Password Policy
    * `-o` - OS info
    * `-n` - nmblookup
  * Can pass user/password with `-u/-p`

#### WindowsEnum

* Powershell script that is run on compromised Windows Machine.
* Local enumeration after initial access.

#### JAWS (Just another windows script)

* Similar to windowsenum but more focused on privesc
* What it looks for:
  * Unquoted service paths
  * Weak service permisisons
  * AlwaysInstallElevated
  * Stored Credentials
  * Writable directories in PATH
  * Scheduled Tasks
  * Network Shares
  * Interesting files
  * WSUS misconfigurations.