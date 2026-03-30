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
  * 