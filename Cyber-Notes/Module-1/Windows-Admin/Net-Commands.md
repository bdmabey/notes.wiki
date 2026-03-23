`net` commands

* These commands can be used to perform operations on Groups, users, account policies, shares, etc.
* `accounts`
  * Manages password and account lockout policies on the local computer. Displays current settings when ran. Cannot modify domain-level policies.
  * These policies only run against `net users`
  * `/forcelogoff:<minutes>` - Minutes before user is forced logoff. NO (default) prevents forced logoff.
  * `minpwlen:<length>` - Minimum password length.
  * `maxpwage:<days>` - Max password age.
  * `minpwage:<days>` - Minimum days before password change.
  * `uniquepw:<number>` - Number of unique passwords required in history.
  * `/domain` - Runs the operation against a DC instead of locally.
* `computer`
  * Adds or removes computers from a domain database. Only available for DCs.
  * `\\computername` - name of computer to be added.
  * `/add` - adds the computer.
  * `/del` - removes the computer.
* `config`
  * Displays the configuration of the Server/Workstation service. Without a subcommand it lists the configurable services.
  * `server` - Displays and allows changes to Server service settings.
    * `/Autodisconnect:<time>` - Minutes before a user's session is disconnected due to inactivity.
    * `/srvcomment:<text>` - Adds a comment for the server that is displayed in net view.
    * `/hidden:<yes|no>` - Specifies whether the server's computername displays on the listing of servers.
  * `workstation` - Displays workstation service configuration.
* `continue`
  * Reactivates a Windows service that was suspended by `net pause`.
  * `net continue <service>`
    * e.g. \`net continue "Print Spooler"
* `file`
  * Lists open shared files on a server. Displays the file ID, path, username, and number of locks.
  * `id /close` - Closes the open file and releases lock.
  * `(no options)` - Lists all open shared files.
* `group`
  * Only available on DCs.
  * Manages global groups on a DC. Without any args, displays the global groups defined on the server.
  * `groupname`
    * `/comment:<text>` - Adds/changes group comment.
    * `/add` - Add users or groups to a group
    * `/delete` - Removes users or groups from a group.
    * `/domain` - Performs the operation on the current domain's dc.
* `help`
  * Shows help for net commands.
* `helpmsg`
  * Shows help for Windows network error messages.
* `localgroup`
  * Manages local groups on the computer. This works on any computer. Without args it lists local groups.
  * Same options as the group command.
* `pause`
  * Temporarily suspends a Windows service. A paused service continues to run but doesn't accept new connections/requests.
  * `service` - service to pause.
* `print`
  * Displays/manages print jobs and print queues.
  * `net print \\computername\sharename` | `net print \\computername job# [/hold | /release | /delete]`
  * `\\computername\sharename` - The print queue to display.
  * `job#` - The job identification number in the print queue.
  * `/hold` - Holds the job in the queue.
  * `/release` - Releases a job in the queue.
  * `/delete` - Removes a job from the queue.
* `session`
  * Lists/disconnects sessions between the local computer and connected clients. Displays the computer name, username, open files, and idle time for each session.
  * `(no option)` - Lists all current sessions to the local server.
  * `\\computername` - Shows session info for only the specified computer.
  * `/delete` - Ends the session. If no computer is specified then close all sessions.
  * `/list` - Displays info in a list rather then a table.
* `share`
  * Creates/displays/deletes shared resources. Without args, shows all shared resources.
  * `sharename` - The network name of the shared resource
    * Shows more information about the resource.
    * If creating a new share then it will be the name.
      * `net share sharename=drive:path`
  * `drive:path` - The absolute path of the directory to be shared.
  * `/users:<number>` - Maximum number of simultaneous users who can access the share.
    * `/unlimited` - Allows unlimited users.
  * `/remark:<text>` - Adds descriptive comment for the share.
  * `/cache:option` - Controls offline caching.
    * `manual | automatic | no`
  * `/delete` - Removes the specified share. Doesn't delete the file.
* `start`
  * Starts a specified service.
* `stop`
  * Stops a specified service.
* `statistics`
  * Displays network statistics for the Server/Workstation service.
  * Shows data like bytes received/sent, sessions, errors, etc.
  * `server | workstation`
* `time`
  * Synchronizes the computer's clock with another.
  * Or displays the time on another computer.
  * `\\computername` - The server whose time you want to check or sync with.
  * `/domain[:name]` - Sync from the domain's time server
  * `/set` - Sync the local clock with a specified source.
  * `/querysntp` - Displays the configured NTP server.
  * `/setsntp:server` - Sets the ntp server.
* `use`
  * Connects/disconnects/displays info about shared network resources.
  * syntax:
    * \`net use \[{drive: | _}\] \[\\\\computername\\sharename_\[\\volume\]\] \[{password | \*}\] \[/user:\[domain\\\]username\] \[/savecred\] \[/smartcard\] \[/persistent:{yes | no\]\]
  * `drive:` - The drive letter to assign the shared resource.
    * `*` - Assigns the next available.
  * `\\computer\share` - The UNC path of the network share to connect to.
  * `/user:domain\username` - Specifies the credential for authenticating the connection.
  * `/savecred` - Saves the supplied cred.
  * `/persistent` - Makes connections persistent. Attempts at next logon.
  * `/delete` - disconnects the specified mapped drive or connection.
* `user`
  * Creates/modifies/deletes/displays user account information on the local computer or domain.
  * Without args displays all of the users on the computer.
  * `username` - the name of the user account.
  * `password | *` - Assigns/changes the password.
  * `/add` - Creates a new account.
  * `/delete` - Removes the specified account.
  * `/active:{yes | no}` - Enables/disables the account.
  * `/fullname:<text>` - Sets the user's full display name.
  * `/comment:<text>` - Sets a comment for the account.
  * `/expires:{date | never}` - Sets the account expiration date.
  * `/passwordchg:{yes | no}` - Controls whether the user can change their password.
  * `/passwordreq:{yes | no}` - Controls whether a password is required.
  * `/times:{times : all}` - Set allowed logon hours.
  * `/domain` - Performs the operation on a DC.
* `view`
  * Displays a list of the shared resources on a remote computer. 
  * Lists all computers in the specified workgroup/domain.
  * `(no options)` - Displays a list of computers in your current domain/workgroup.
  * `\\computername` - Lists the shared resources on the specified computer.
  * `/domain:name` - Lists computers in the specified domain.
  * `/network:nw` - Displays available servers on a NetWare network.