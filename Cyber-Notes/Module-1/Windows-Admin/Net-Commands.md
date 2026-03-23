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
* 