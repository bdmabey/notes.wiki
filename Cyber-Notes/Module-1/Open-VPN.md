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

 This gets done on the device that is going to be the openvpn server.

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

# Generate client cert
./easyrsa gen-req <client> nopass
./easyrsa sign-req client <client>

# Generate DH parameters
./easyrsa gen-dh

# Generate TLS auth key
openvpn --genkey secret ta.key
```

</details>

<details>
<summary>OpenVPN Server Creation</summary>
Copy the certs to the OpenVPN server folder.

```sudo:cp
sudo cp pki/private/server.key /etc/openvpn/server/ 
sudo cp pki/issued/server.crt /etc/openvpn/server/ 
sudo cp pki/dh.pem /etc/openvpn/server/ 
sudo cp ta.key /etc/openvpn/server/ 
```

Create the server configuration

```
sudo nano /etc/openvpn/server/server.conf
```

Put the following:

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

Enable the OpenVPN service

```
sudo systemctl enable --now openvpn-server@server
```

Enable IP Forwarding

```
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
```

</details>

<details>
<summary>OpenVPN Configuration</summary>
Client setup Transfer certs to client

```
need server ca.crt
need ta.key
need client.crt
need client.key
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


<details>
<summary>Openvpn3 Client</summary>
The Server setup will be the same as above.This will be done on the server too for simplicity.

1. Create the client `.ovpn` profile.

```
# This automatically builds the complete .ovpn file
cd ~/openvpn-ca

cat > ~/client1.ovpn << EOF
client
dev tun
proto udp
remote <remote ip> 1194
resolv-retry infinite
nobind
persist-key
persist-tun
cipher AES-256-CBC
verb 3
key-direction 1

<ca>
$(cat pki/ca.crt)
</ca>

<cert>
$(cat pki/issued/client1.crt)
</cert>

<key>
$(cat pki/private/client1.key)
</key>

<tls-auth>
$(cat ta.key)
</tls-auth>
EOF
```

Change out the certificates for the client you are building.

2. Transfer the file to the client.
3. Import and Connect

```
# Import profile
openvpn3 config-import --config ~/client1.ovpn --name lab-tunnel --persistent

# Start tunnel
openvpn3 session-start --config lab-tunnel
```

</details>

