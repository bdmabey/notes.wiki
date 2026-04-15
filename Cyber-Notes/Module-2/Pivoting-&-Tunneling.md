### Pivoting

* Pivoting is using a compromised host as a relay to reach networks or systems you can’t access directly.
* Tunneling is the mechanism.

### SSH Tunneling

* Arguably the most reliable and common pivot method.
* Can be used to setup a local/remote port forward.

### Iptables

* We could fully forward a subnet.
* We could also forward from a specific port to a specific port.

### OpenVPN

* Creates a full VPN tunnel between attack box and compromised network.

### Wireguard

* Less overhead than OpenVPN.
* Better for pivoting when performance matters.

### Chisel

* Purpose built for pivoting.
* Single binary no installation, works over HTTP/HTTPS.