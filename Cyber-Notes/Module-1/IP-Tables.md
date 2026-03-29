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

![Untitled-Diagram.png](uploads/e32dc202655d3ac596df72da61233012/Untitled-Diagram.png){width=900 height=392}

#### Targets

