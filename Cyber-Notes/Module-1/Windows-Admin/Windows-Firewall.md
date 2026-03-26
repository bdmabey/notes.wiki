Configuring Windows Firewall with CLI commands

* Two ways to edit with CLI
  * Command-prompt: `netsh advfirewall`
  * PowerShell: `NetSecurity`
* Windows Firewall is a host-based stateful firewall built into windows.
* It filters inbound and outbound traffic based on rules.
* Supports three network profiles:
  * Domain
  * Private
  * Public

Firewall Profiles

| Profile | When Active | Typical Use |
|---------|-------------|-------------|
| Domain | Connected to a network where a domain controller is reachable. | Corporate LAN with AD |
| Private | User explicitly marks the network as trusted/private. | Home network / Small Office |
| Public | Default for unkown/untrusted networks. | Coffee shop, hotel |

* Rules can be configured per profile.
* You can also have a network adapter set to a different profile.

Configuring Windows Firewall Default Behavior

* Enable the Firewall
  * `netsh advfirewall set allprofiles state on`
    * Turns on all profiles
  * `netsh advfirewall set domainprofile state on`
    * Turns on only the Domain profile.
* Disable the Firewall
  * `netsh advfirewall set allprofiles state off`
* Set default inbound/outbound actions
  * `netsh advfirewall set <profiles> firewallpolicy blockinbound,allowoutbound`
    * Default behavior of windows firewall. Can change it based on need.
* Disable User Notifications
  * `netsh advfirewall set <profiles> settings inboundusernotification <disable | enable>`
    * Prevents/Enables the popup notification when a program is blocked from receiving inbound connections.
* Allow Unicast Response to Multicast/Broadcast
  * `netsh advfirewall set <profiles> settings unicastresponsetomulticast <enable | disable>`
* Configure Logging
  * `netsh advfirewall set <profiles> logging filename <location>`
    * Set the firewall log path. Logs dropped packets and successful connections.

Creating Firewall Rules

* Allow inbound traffic by program
  * `netsh advfirewall firewall add rule name="<name>" dir=in program=tlntsvr.exe remoteip=localsubnet action=allow`
    * This would allow telnet server to receive connections from the local subnet.
* Block outbound traffic by program and port
  * `netsh advfirewall firewall add rule name="<name>" dir=out program=telnet.exe protocol=tcp localport=23 action=block`
    * This would block outgoing Telnet on TCP port 23.
* Create a rule in a Group Policy Object
  * `netsh advfirewall set store gpo=<gpo_name>`
  * `netsh advfirewall firewall add rule name=<name> dir=<in | out> protocol=tcp localport=23 action=block`

Modify Existing Rules

* Change a rule property
  * `netsh advfirewall firewall set rule name=<name> new remoteip=<ip>`

There are so many other commands that can be done within `netsh advfirewall`

I won't put every single option here as it would just take too long but above is a good idea of how to do a few simple things.