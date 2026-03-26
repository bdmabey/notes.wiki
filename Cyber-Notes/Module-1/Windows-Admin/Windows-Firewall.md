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

