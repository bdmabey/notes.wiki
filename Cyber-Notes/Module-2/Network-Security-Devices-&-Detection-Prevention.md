## Network Security Devices

### Firewalls

* Stateless
  * Inspects individual packets against ACLs.
  * Checks source/dest IP, port, protocol.
  * No awareness of connection state.
* Stateful
  * Tracks connection states.
  * Blocks unsolicited traffic.
* NGFW
  * Deep packet inspection at layer 7.
  * Can tell if it is SSH going out port 443.

### IDS/IPS

* Detection
  * Detects interesting traffic and generates alerts.
  * Can’t actively block it.
* Prevention
  * Detects and actively blocks malicious traffic.

### EDR/XDR

* Endpoint detection and response
  * Operates on the endpoint (workstation/server) rather than on the network.
  * Monitor process execution, file system changes, registry modifications, etc.
* Extended detection and response
  * Extends EDR by correlating data across endpoints.
  * XDR can help build a picture vs just one endpoint.