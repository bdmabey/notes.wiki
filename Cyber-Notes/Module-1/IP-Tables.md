# IP Tables

## How Do iptables work?

* iptables is just a cli interface to the packet filtering tool netfilter.
* iptables filtering mechanism is split into three categories
  * Tables - simply put a table allows you to process packets in a specific way.
    * default table is the `filter` table, although there are others.
  * Chains - Attached to tables.
    * Allow you to inspect traffic at various points.
  * Targets - Decides the fate or a packet.
* When a packet arrives/leaves, iptables matches it against rules in chains one-by-one.
* When a match is found it jumps to the target and performs the action associated.
* If no match is found it does the `default policy` which by default is allow all.

#### Tables

* On modern linux devices there are typically four tables.
  * Filter
    * The default table.
    * Used to make decisions about whether a packet should be allowed to reach its destination.
  * Mangle
    * This allows you to alter packet headers.
  * NAT
    * Allows you to route packets to different hosts on NAT
    * It is often used to allow services that can't be accessed directly.
  * RAW
    * Raw table lets you work with packets before the kernel starts tracking its state.

#### Chains

* Each table is composed of a few default chains.
  * PREROUTING
    * Rule applies to packets as they arrive on the network interface.
    * Present in `nat, mangle, and raw` tables.
  * INPUT
    * Applies to packets just before they are given to the local process.
    * Present in `manle, filter` tables.
  * OUTPUT
    * Applies to packets just after they are produced by a process.
    * Present in `raw, mangle, nat, and filter` tables.
  * FORWARD
    * Applies to any packets routed through the current host.
    * Present in `mangle, filter` tables.
  * POSTROUTING
    * Applies to packets as they leave the network interface.
    * Present in `nat, mangle` tables.

![Untitled-Diagram.png](uploads/e32dc202655d3ac596df72da61233012/Untitled-Diagram.png){width="900" height="392"}

#### Targets

* Some targets are **terminating**, meaning they decide the packet's fate immediately.
  * ACCEPT - iptables accepts the packet.
  * DROP - drops the packet. To anyone trying to connect it is like your system doesn't exist.
  * REJECT - Rejects the packet. Sends out a connection reset packet for TCP, or a destination host unreachable for UDP/ICMP
* There are also **non-terminating** targets.
  * An example is a LOG target.
  * The system will keep matching until it reaches a terminating target.

## iptables examples

#### Blocking IPs

* Most common use for a firewall is blocking traffic.
* Say that you notice 8.8.8.8 trying to attack your server.
* You could simply drop all of its incoming packets.
  * `sudo iptables -t filter -A INPUT -s 8.8.8.8 -j REJECT`
    * `-t` - Lets us specify the table the rule will go into.
    * `-A` - Tells iptables to **append** it to the existing rules in the INPUT chain.
    * `-s` - Sets the source IP that should be blocked.
    * `-j` - Sets the REJECT target.
  * The `filter` table is the one used by default. So we could change it to this:
  * `sudo iptables -A INPUT -s 8.8.8.8 -j REJECT`
  * We can also block IP ranges by using CIDR notation.
  * `sudo iptables -A INPUT -s 8.8.8.0/24 -j REJECT`
* If we wanted to block output traffic:
  * `sudo iptables -A OUTPUT -d 8.8.8.8 -j DROP`
    * `-d` - Destination ip address.

#### Listing Rules

* If we want to see our rules we can specify `-L`
* It is very helpful to have line numbers: `--line-numbers`
* iptables also tries to be helpful and do a reverse dns lookup.
* Often this is unnecessary and slows down the listing
  * Stop it with `-n`
* `sudo iptables -n -L --line-numbers`

#### Deleting Rules

* To delete a rule we simply need to change the `-A` to a `-D`
* We can also delete a rule based off of its line number
  * `sudo iptables -D INPUT 2`
* When we delete rules it can change the line numbers. Be careful when deleting multiple rules. Best practice would be to delete the highest number first.
* We can delete all rules at once in a chain.
  * `sudo iptables -F INPUT`

#### Inserting/Replacing Rules

* We can insert rules with `-I`
  * `sudo iptables -I INPUT 1 -s 8.8.8.8 -j ACCEPT`
    * This would insert this rule as number 1.
* We can replace rules with `-R`
  * `sudo iptables -R INPUT 1 -s 8.8.8.8 -j DROP`

#### Protocols and modules

* It is possible to block specific protocols and modules.
* We do so by using `-p`
  * `sudo iptables -A INPUT -p tcp -j DROP`
    * This would drop all tcp traffic.
* To block ssh traffic you could do the following:
  * `sudo iptables -A INPUT -p tcp --dport 22 -j DROP`
* To block multiple ports we need to use the `multiport` module.
  * `sudo iptables -A INPUT -p tcp -m multiport 22,5901 -j DROP`

#### Connection Tracking Module

* If you block IPs on the input chain you can't access services on those hosts.
* This is because the packets returning to you are being dropped/rejected.
* We can use the connection tracking module to fix this.
* The `conntrack` module has the following states:
  * NEW - Represents the first packet of a connection.
  * ESTABLISHED - Used for packets with an existing connection. Should have received a reply from the other host.
  * RELATED - These connections are related to another ESTABLISHED connection.
  * INVALID - Doesn't have a proper state.
  * UNTRACKED - Any packets exempted from conntrack.
  * DNAT - Represents packets whose destination address was changed by rules in the nat table.
  * SNAT - Represents packets whose source address was changed.
* Usually to fix the above issue you need to place the rule at the very top.
  * `sudo iptables -A INPUT -m conntrack --cstate RELATED,ESTABLISHED -j ACCEPT`

#### Changing the Default Policy

* By default all chains accept all traffic.
* We can change this with `-P`
  * `sudo iptables -P INPUT DROP`
  * Changes the INPUT chain to drop by default.

#### Selecting Interfaces

* Since iptables matches packets to every rule in a chain things can get really slow.
* One example would be NGINX/PHP stack. NGINX communicates with PHP over loopback.
  * We can ACCEPT by default everything on `lo`
  * `sudo -A INPUT -i lo -j ACCEPT`
* `-i` - Signifies the input interface.
* `-o` - Signifies the output interface.
  * `sudo iptables -A OUTPUT -o wlan0 -d 8.8.8.8 -j DROP`
    * This would block 8.8.8.8 when you are on wifi.

#### Negating Conditions

* Within iptables there also lays the ability to negate portions of the command.
* `sudo iptables -A INPUT -p tcp -m multiport ! --dports 22,80,443 -j DROP`
  * This would input a rule that drops all TCP traffic except for traffic going through ports 22, 80, and 443.

#### Blocking invalid TCP packets with TCP module

* Within the TCP module there is a flag, `--tcp-flags` that you can use to check individual TCP flags.
* This command takes in a `MASK` and a set of `compared flags`
* The `mask` sets the flags that should be checked.
* `compared flags` selects the flags that should be set in the packet.
* To block Christmas tree packets:
  * `sudo iptables -A INPUT -p tcp -m tcp --tcp-flags ALL FIN,PSH,URG -j DROP`

#### Limiting Packets

* `sudo iptables -A INPUT -p icmp -m limit --limit 1/sec --limit-burst 1 -j ACCEPT`
  * This would accept ICMP at a rate of 1/sec.
  * This rule would trigger after 1 packet.
  * After limit goes over it will move on to the following rules.
    * Very important to either have default drop or a drop rule for the traffic specified.

#### Per IP Packet: Recent Module

* `sudo iptables -A INPUT -p tcp -m tcp --dport 22 -m conntrack --ctstate NEW -m recent --set --name SSHLIMIT --rsource`
  * This will add the source IP to the list that the recent modue maintains. If the IP is already on this list then the entry for this IP is updated.
* `sudo iptables -A INPUT -p tcp -m tcp --dport 22 -m conntrack --ctstate NEW -m recent --set --name SSHLIMIT --update --seconds 180 --hitcount 5 --name SSH --rsource -j DROP`
  * This line checks whether the counter for that IP has hit 5 within 180 seconds.
  * If it has we drop the packet.

#### Owner Module

* It is possible to block traffic per user.
* `sudo iptables -A OUTPUT -d 8.8.8.8 -m owner --uid-owner bobby -j DROP`
  * This would drop bobby's traffic to 8.8.8.8.
* Owner only works on OUTPUT and POSTROUTING chains

#### Custom Chains

* Making a custom chain is handy for complex processing.
* `sudo iptables -N ssh-rules`
  * This creates a new chain named `ssh-rules`
* We can add rules to this chain. We can do pretty much anything here. Custom chains lack a default policy so ensure you add one.

```
iptables -A ssh-rules -s 18.130.0.0/16 -j ACCEPT
iptables -A ssh-rules -s 18.11.0.0/16 -j ACCEPT
iptables -A ssh-rules -j DROP
```

* Adds some rules to our new chain. Has a default drop at the end.
* Now we need to add it to a chain.
* `sudo iptables -A INPUT -p tcp -m tcp --dport 22 -j ssh-rules`
  * Sends any tcp traffic on port 22 to the ssh-rules chain.

#### Logging Packets

* All of the above has worked with **terminating** targets.
* Logging packets is **non-terminating**.
* It logs packets based off of the rule, the location of the log depends on the distribution.
  * Usually in `/var/log/syslog` or `/var/log/messages`
* Simply use `-j LOG` to log the packets.
* You can add a prefix to make searching the logs easier
  * `--log-prefix=iptables:`

#### iptables-save & iptables-restore

* You can save iptables by using: `iptables-save > <file>`
  * This makes it easy to backup your rules.
* You can restore via `iptables-restore < <file>` 
  * This makes it easy to restore.
  * Also makes it possible to edit your rules in a file and then restore them

#### Preserving iptables across reboots

* By default iptables is not persistent.
* On RHEL/CentOS you can install `iptables-services`
* On Ubuntu/Debian you can install `iptables-persistent`