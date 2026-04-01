### Basics of Connections with netcat

* Traditional `nc` will work only over TCP and UDP.
* `ncat` supports SSL and IPv6
* netcat performs the tasks of both the client/server.

## Netcat usage

#### Creating a client with netcat

* `nc [options] host port`
  * This will create a connection to the host via the port specified.
  * `-n` - is an option to specify IP/numeric-only host. Bypasses DNS name resolution.
* Example:
  * ``nc -v ``example.com`` 80``
* Once connected you may not see a prompt.
  * You can still send stuff by typing and hitting enter.
* For an example we can send a HTTP request to the server.
  * We can use curl to figure out what we need to send.
  * `curl -v -I example.com`
  * We see the HEAD HTTP request.
  * We can either type that into `ncat` or we can pipe it to it.
  * ``printf "<request>" | nc ``example.com`` 80``

#### Creating a server with netcat

* `nc -lp 4000` - Starts netcat listening on port 4000
  * `-l` - listen
  * `-p` - port
  * Combined into one for simplicity
  * 