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

![ssh-tunnels.png](uploads/a53d0d36f81c7c0c05bf56dfda4402eb/ssh-tunnels.png){width="900" height="573"}

#### Local Forwarding

* Local forward is used to forward a port from the client machine to the server.
* On your machine the SSH client will start listening on a local port.
* Any traffic sent to this port will be forwarded to the `remote_ip:remote_port` on the machine you are SSH-ed into.
* Typical uses include:
  * Tunneling sessions and file transfers through jump servers.
  * Connecting to a service on an internal network from the outside.
  * Connecting to a remote file share over the internet.
* `ssh -L <Local Port>:<Target>:<Target Port> <user>@<host>`
  * For example, `ssh -L 8080:192.168.1.101:80 user@192.168.1.101`
    * This will allow me to port the local 8080 port to port 80 on the remote system.
    * If there were a default nginx service running I can access it on the local machine on `http://localhost:8080`
    * This gives the benefit of encrypting that traffic as well.

#### Remote Forwarding

* Reverse of local forwarding.
* You want to expose a local service to the outside world.
* You run this command on the client that you want to expose the local service.
* You target the ssh server that is available.
* `ssh -R <remote port>:<local address>:<local port> <user>@<host>`
  * For example, `ssh -R 8080:localhost:80 kali@192.168.1.103`
    * This would make localhost:80 available via 192.168.1.103:8080.
  * By default the remote port forwarding tunnel will bind to the [localhost](http://localhost) of the remote server.
  * If you want any machine on the network to be able to reach the client then you need to edit the ssh server.
    * Need to add `GatewayPorts yes` to `/etc/ssh/sshd_config`

#### SSH Jump Host

* Jump Hosts are employed as an alternative to SSH Tunneling.
* Allows you to access internal machines through a gateway.
* The idea is to use proxycommand to automatically execute the `ssh` command on remote host to jump to the next host and forward all traffic.
* Prerequisites
  * SSH access to the gateway machine and internal one.
  * Gateway machine has netcat installed.

```
# On client machine create Hosts in ssh config.

vim .ssh/config

Host <jump-server>
  HostName <IP>
  user <Username>
  IdentityFile <If applicable>

Host <Host to Jump to>
  HostName <IP>
  User <user>
  ProxyJump <Jump-server>

Can also be done in cli.
ssh -J <jump-server> <endpoint>
```

### Non-Standard Port

* `-p` - Specifies what port to connect to.
* On the server side we need to change the port is listens to.
  * `sudo nano /etc/ssh/sshd_config`
  * Change to `Port <123>`