1. Install Wireguard (debian/ubuntu)

* `sudo apt install wireguard -y`

2. Generate public/private keys

* `wg genkey | tee privatekey | wg pubkey > publickey`

3. Generate server configuration

```
[Interface]
PrivateKey = <VM1 private key>
Address = <IP Address with mask>
ListenPort = 51820

[Peer]
PublicKey = <VM2 public key>
AllowedIPs = <VM2 IP>
```

4. Generate client configuration

```
[Interface]
PrivateKey = <VM2 private key>
Address = <IP Address with mask>
ListenPort = 51820

[Peer]
PublicKey = <VM1 public key>
Endpoint = <VM1 IP with port>
AllowedIPs = <VM1 IP>
PersistentKeepalive = 25
```

5. Start wireguard

```
# Start tunnel
sudo wg-quick up wg0

# Enable on boot
sudo systemctl enable wg-quick@wg0

# Check status
sudo wg show
```