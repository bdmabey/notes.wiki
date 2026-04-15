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

## Detection Prevention

### Living off the land (LOLBins)

* Use legitimate system binaries instead of bringing your own tools.
* lolbas-project.github.io - catalogs every windows binary that can be abused in this way.
* [gtfobins.github.](http://gtfobins.github.com)io - Does the same but for linux.

### Obfuscation & Encoding

* Transform a payload so they don’t match a known signature.

### Encrypted / Tunneled Communication

* Hide C2 traffic inside legitimate-looking encrypted channels.
* HTTPS C2 on port 443 is difficult to distinguish from legitimate traffic.

### Process Injection & Hollowing

* Inject malicious code into legitimate processes so it runs under a trusted name & PID.