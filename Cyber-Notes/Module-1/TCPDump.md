## TCPDump

### What is it?

* tcpdump is a cli packet analyzer.
* Allows you to capture and inspect network traffic in real-time.

### Basic Syntax

* `tcpdump [options] [expression]`
  * **options:** modify behavior of tcpdump. Such as specifying interface to capture or output format.
  * **expression:** Defines what kind of traffic to capture.
    * This is where you put hostnames, Ip addresses, ports, etc.

#### Capturing on an Interface

* `tcpdump -i eth0`
  * Captures on eth0
* `tcpdump -D`
  * Shows a list of all available interfaces.

#### Capturing traffic to/from a specific host

* `tcpdump host <ip>`
  * This would capture all traffic from a host.

#### Capturing traffic on a specific port

* `tcpdump port 80`
  * Captures all traffic on port 80.

#### Combining filters

* `tcpdump host <ip> and port <port>`
  * Captures all traffic from ip and port.
* `tcpdump src host <ip> and \( port 80 or port 443 \)`
  * Captures all traffic from source host ip and either port 80 or 443.

## Advanced Filtering

#### Filtering by Protocol

* `tcpdump <ip | tcp | udp>`
  * Filters by specified protocol.

#### Filtering by source/destination

* `tcpdump src host <ip>`
  * Filters via source host.
* `tcpdump dst port <port>`
  * Filters by destination port.

#### Filter by Network

* `tcpdump net 192.168.1.0/24`
  * Filters by a network.

### Save/Read Captured Traffic

#### Save

* `tcpdump -w cap.pcap -i eth0`
  * Save captured traffic on eth0 to cap.pcap.

#### Read

* `tcpdump -r cap.pcap`
  * Reads the captured traffic.

## Output Formatting

* `-n` - Don't resolve hostnames.
* `-nn` - Don't resolve hostnames or ports.
* `-A` - Show packet contents in ASCII
* `-X` - Show packet contents in ASCII & HEX
* `-tttt` - Show human readable timestamps.