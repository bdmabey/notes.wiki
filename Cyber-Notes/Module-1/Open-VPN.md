Installation on Debian/Ubuntu

1. Install the openvpn repository key.

```
sudo mkdir -p /etc/apt/keyrings && curl -fsSL https://packages.openvpn.net/packages-repo.gpg | sudo tee /etc/apt/keyrings/openvpn.asc
```

2. Obtain the linux distribution-specific information and save it to DISTRO

```
DISTRO=$(lsb_release -c -s)
```

3. Install the proper repository:

```
echo "deb [signed-by=/etc/apt/keyrings/openvpn.asc] https://packages.openvpn.net/openvpn3/debian $DISTRO main" | sudo tee /etc/apt/sources.list.d/openvpn-packages.list
```

4. Fetch the latest package information

```
sudo apt update
```

5. Install the OpenVPN 3 package

```
sudo apt install openvpn3
```

<details>
<summary>CA Cert Generation</summary>

Setup the OpenVPN Server

* With openvpn and easy-rsa installed

```
make-cadir ~/openvpn-ca
cd ~/openvpn-ca

#init pki
./easyrsa init-pki

# Build CA
./easyrsa build-ca

# Generate server cert
./easyrsa gen-req server nopass
./easyrsa sign-req server server

# Generate DH parameters
./easyrsa gen-dh

# Generate TLS auth key
openvpn --genkey secret ta.key

ON other device install openvpn/easy-rsa
make-cadir
init-pki
gen-req <entityname>
copy .req over to CA server
./easy-rsa import-req <path-to-req> <name>
./easy-rsa sign-req client <name>
Give crt and ca.crt to requestor.
```

Copy certs to OpenVPN directory

```
sudo cp pki/ca.crt /etc/openvpn/server/ 
sudo cp pki/private/server.key /etc/openvpn/server/ 
sudo cp pki/issued/server.crt /etc/openvpn/server/ 
sudo cp pki/dh.pem /etc/openvpn/server/ 
sudo cp ta.key /etc/openvpn/server/
```

</details>

<details>
<summary>OpenVPN Configuration</summary>

Create server config

```
sudo nano /etc/openvpn/server/server.conf
```

```
port 1194
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
tls-auth ta.key 0
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist /var/log/openvpn/ipp.txt
keepalive 10 120
cipher AES-256-CBC
persist-key
persist-tun
status /var/log/openvpn/openvpn-status.log
verb 3
```

Enable the Openvpn service

```
sudo systemctl enable --now openvpn-server@server
```

Enable IP forwarding

```
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
```

Client setup Transfer certs to client

```
need server ca.crt
need ta.key
need client.crt
```

Create client config

```
sudo nano /etc/openvpn/client/client.conf
```

```
client
dev tun
proto udp
remote 192.168.1.100 1194   # VM1 IP
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
cert client1.crt
key client1.key
tls-auth ta.key 1
cipher AES-256-CBC
verb 3
```

Copy certs to Openvpn directory

```
sudo cp ~/ca.crt /etc/openvpn/client/
sudo cp ~/client1.crt /etc/openvpn/client/
sudo cp ~/client1.key /etc/openvpn/client/
sudo cp ~/ta.key /etc/openvpn/client/
```

Start client

```
sudo systemctl enable --now openvpn-client@client
```

</details>

