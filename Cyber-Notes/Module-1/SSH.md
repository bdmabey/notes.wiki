## What is SSH?

* SSH is a software package that enables secure system administration and file transfers over insecure networks.
* The SSH protocol uses encryption to secure the connection between the client and the server.
* All user auth, commands, output, and file transfers are encrypted to protect against attack.
  * SFTP is how to file transfer over the SSH protocol.

## SSH Tunneling

* SSH Tunneling (aka SSH port forwarding) is a method of transporting arbitrary network data over and encrypted SSH connection.
  * It can be used to add encryption to legacy applications.
  * It can also be used to implement VPNs and access intranet services across firewalls.
* SSH Tunneling can provide a way for TCP/IP traffic to be ported over SSH.
* It also creates a risk as it can create a method for attacks to hide data exfiltration and command channels.

## SSH Tunneling Setup

##### Local Forwarding

* Local forward is used to forward a port from the client machine to the server.
* Typical uses include:
  * Tunneling sessions and file transfers through jump servers.
  * Connecting to a service on an internal network from the outside.
  * Connecting to a remote file share over the internet.
* `ssh -L <Local Port>:<Target>:<Target Port> <user>@<host>`
  * For example, `ssh -L 8080:192.168.1.101:80 user@192.168.1.101`
    * This will allow me to port the local 8080 port to port 80 on the remote system.
    * If there were a default nginx service running I can access it on the local machine on `http://localhost:8080` 
    * This gives the benefit of encrypting that traffic as well.
* ![ssh-tunnels.png](uploads/a53d0d36f81c7c0c05bf56dfda4402eb/ssh-tunnels.png){width=900 height=573}