## Installation

* If using an OS that has metasploit builtin then you won't need to install it.
* If you do need to on debian/ubuntu do:
  * `apt install metasploit-framework`
* Centos/rhel:
  * `yum install metasploit-framework`

### Version/Updating

* Access the console by doing, `msfconsole`
* `version` - displays the version of the framework and console.
* `msfupdate` - Updates the program. Won't work for OS that have metasploit builtin.

## Basics of Penetration Testing

1. Information Gathering/Reconnaissance
2. Vulnerability Analysis
3. Exploitation
4. Post Exploitation
5. Report

#### Information Gathering / Recon

* At the very beginning we start off by gathering information.
* The more we know about our target the better we will be able to target it.
* General tools used consist of:
  * nmap
  * zenmap
  * whois
  * nslookup
  * dig
  * maltego

#### Vulnerability Analysis

* Here we will analyze the potential vulnerabilities of the target further.
* Some vulnerabilities can give us complete access. Some only give additional information.
* Metasploit gives a useful database to work with.

#### Exploitation

* After the vulnerabilities have been analyzed we start to exploit them.
* Here we can use metasploit to craft what we need to exploit the target.

#### Post Exploitation

* This step is complete when we are done exploiting the target system.
* You've got access now you decide what to do.

#### Report

* After carrying out testing we give a report to improve.

## Basics of Metasploit Framework

### Modules of Metasploit

1. Exploits
2. Payloads
3. Auxiliaries
4. Encoders

#### Exploits

* The program that is used to attack the vulnerabilities on the target.
* Metasploit has a large database for exploits.
* You can search the database to find what you need.
  * There will also be information about:
    * When the exploit was discovered.
    * How they work.
    * How effective they are.

#### Payloads

* Payloads perform some tasks after the exploit runs.
* There are many different types of payloads.
  * Reverse shells
  * Bind shells
  * Many many others.

#### Auxiliaries

* These are programs that do not directly exploit a system.
* They are used to provide custom functions to metasploit.
* Some auxiliaries are:
  * sniffers
  * port scanners
  * etc

#### Encoders

* Provide tools that encrypt the codes in way to obscure the data from threat detection programs.
* It will self decrypt when run.
* Encoders are limited and anti-virus has many of their signatures.

## Components of Metasploit

1. msfconsole
2. msfdb
3. msfvenom
4. meterpreter

#### msfconsole

* This is the cli of metasploit.
* It enables you to go through all the metasploit databases and use required modules.

#### msfdb

* Metasploit gives you an option to setup a PostgreSQL database to store/access your data.

#### msfvenom

* Helps you create your own payloads.
* This is helpful to attempt to not get detected as a threat.

#### meterpreter

* This is an advanced payload that has a lot of functions built into it.
* It communicates using encrypted packets.
* It can be quite difficult to detect/trace.

## Basic Commands