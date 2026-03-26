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

