## Netstat

* Older tool that is part of nettools.
* Useful flags:
  * `-a` - All connections, listening + established.
  * `-t` - TCP only
  * `-u` - UDP only
  * `-l` - Listening only
  * `-n` - Show IPs instead of hostnames
  * `-p` - Show process/PID using port
  * `-e` - Extended information
  * `-r` - Routing table
  * `-s` - Statistics per protocol

Output Breakdown

```
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address      Foreign Address    State       PID/Program
tcp        0      0 0.0.0.0:22         0.0.0.0:*          LISTEN      1234/sshd
tcp        0      0 0.0.0.0:80         0.0.0.0:*          LISTEN      5678/nginx
tcp        0      0 192.168.1.101:22   192.168.1.103:4521 ESTABLISHED 9012/sshd
tcp        0      0 127.0.0.1:4444     0.0.0.0:*          LISTEN      3456/ncat
udp        0      0 0.0.0.0:51820      0.0.0.0:*                      7890/wireguard

Proto - Protocol
Recv-Q - Data received
Send-Q - Data sent
Local Address - Shows IP and port on this machine
Foreign Address - Shows IP/port on remote machine
State - Shows connection state
  - Listen - Waiting for incoming connection
  - Established - Active connection
  - Time_wait - Connection closing, waiting for timeout
  - Close_wait - Remote end closed, waiting for local close
  - syn_sent - Attempting to connect.
  - Syn_recv - Received connection request.
PID/Program - Shows process ID and name of program using the port.
```

## SS

* Mostly the same flags.
* Typically faster and more detailed than netstat.