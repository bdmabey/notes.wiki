# NMAP

### Basic Scan Types

There are two basic scan types that are mostly used within nmap.

#### TCP connect() Scan \[-sT\]

* These scans are called this because of the UNIX connect() function that is used to begin a TCP connection.
* If `connect()` succeeds, a connection was made. If it does not, then a connection was not made.
* This method of scanning is very effective. It does a great job of providing a view of what ports you can and cannot access.
* The problem is that usually IDS/Firewalls are really good at detecting and logging this traffic.

#### SYN Stealth Scan \[-sS\]

* To understand this better a basis of the TCP connection process is needed.
  * When a TCP process is made between two systems, a process known as the "three way handshake" occurs.
  * This exchange involves three packets that synchronize the systems.
  * The system initiating the connection sends a TCP SYN packet.
  * The other system will respond with a TCP SYN packet of its own as well as a TCP ACK packet.
  * The initiating system then sends back a TCP ACK packet and data transfer can begin.
* SYN Stealth makes use of this procedure by looking for responses.
* If a SYN/ACK is sent back then the port is open.
* The system then sends an RST to tear down the connection before it can be established.
  * This makes it more difficult to detect and log.
* If the port is closed, an RST is sent.
* If the port is filtered, nothing will be sent.
* Using this method nmap can detect three different states. `open, filtered, closed`

### Other Scans

#### FIN, NULL, and Xmas Tree Scans \[-sF, -sN, -sX\]

* These three scans can be beneficial because of the advances in modern firewalls.
* Each scan type refers to the flag set in the TCP header.
* The FIN scan sends a FIN flag, XMAS Tree sends FIN, URG, and PUSH flags, and NULL sends no flags.
* These scans can be more difficult to detect or get logged than SYN scans.

#### Ping Scan \[-sP\]

* This scan lists the hosts that respond to ping. Helps in discovering what is online.
* Four methods exist within nmap to ping sweep.
  * ICMP Echo Request - Looks for a reply.
    * If there is no reply nmap will try a **TCP Ping**.
      * A **TCP Ping** sends either a SYN or ACK to any port. If RST, or SYN/ACK, is returned then the host is online.
* When you run as root the default is to use the ICMP/ACK methods.
  * None root will use the connect() method.
* The icmp scan type can be disabled with `-P0`

#### UDP Scan \[-sU\]

* This scan type sends a 0-byte UDP packet to each target port.
* Receipt of an ICMP Port Unreachable message signifies the port is closed, otherwise it is assumed open.
* One major problem is that a firewall could block outgoing ICMP messages.
  * This would cause false positives in the report.
* Another disadvantage is the speed of UDP scanning.
  * Most systems limit how many/often ICMP messages can be sent.

#### IP Protocol Scans \[-sO\]

* Attempts to determine what protocol is being used.
* Nmap sends a raw IP packet without any protocol header.
  * ICMP Protocol Unreachable - no protocol is in use, otherwise assumed open.

#### Idle Scanning \[-sI\]

* This is an advanced, highly stealthed technique. No packets are sent to the target from the scanning machine.
* Need to use a zombie host for this scan.
* Basically utilizes the zombie to send the packets. Based off of the IPID we can tell if a port is open or not.

#### Version Detection \[-sV\]

* Version detection collects information about the service running on an open port.
* This information can be crucial to an attack.

#### ACK Scan \[-sA\]

* Usually used to map firewall rulesets and distinguish between stateful/stateless firewalls.
* Sends a ACK packet to the host.
  * If a RST comes back the port is classified **unfiltered**.
  * If nothing comes back it is said to be filtered.
* This scan should be used in conjunction with other scans to gain more information about firewalls.

#### Window Scan, RPC Scan, List Scan \[-sW, -sR, -sL\]

* The TCP Window scan is similar to the ACK scan but can sometimes detect open ports.
* RPC Scans can be used in conjunction with any other scan type.
  * Tries to determine if an open TCP/UDP port is an RPC service.
* List Scanning simply prints a list of IPs and names without actually pinging/scanning the hosts.

## Timing and Hiding Scans

#### Timing

* Nmap adjusts timings automatically based on network speed and victim response times.
* The timing parameter is `-T`
  * `-T0` - Scan will wait about 5 minutes between each packet sent.
  * `-T5` - Will basically map as fast as possible and may lose some information.

#### Decoys

* The `-D` option allows you to specify decoys.
* This will make it seem like the decoys are doing to scan.
* It does not hide your IP but makes it one of many that are supposedly scanning the victim.

#### Turning off Ping

* `-P0` - Turns off ICMP pings.
* `-PT` - Turns on TCP ACK Pings
  * You can specify a port after.
* `-PS` - Sends TCP SYN packets.
* `-PU` - Sends UDP Pings.

#### Fragmenting

* `-f` - Splits the IP packet into tiny fragments when used with `-sS, -sF, -sX, or -sN`

### OS Fingerprinting

* `-O` - Turns on nmap os fingerprinting system.
* Used alongside `-v` you can gain information about os and TCP sequence generation.

### Outputting Logs

* `-oN` - Human readable.
* `-oX` - XML
* `-oG` - Grepable log.
* `-oA` - All 3

## NSE (nmap Scripting Engine)

* `sC` - Performs a script scan using the default set of scripts.
  * Equivalent to `--scripts=default`