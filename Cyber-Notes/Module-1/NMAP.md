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

* 