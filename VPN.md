## Create VM

You can use the smaller Ubuntu server ($5/month) on Digital Ocean. Login once it has created and you receive the credentials.

```
Droplet Name: vpn
IP Address: 0.0.0.0
Username: abcd
Password: abcd1234
```

## Logging In Securely

Using the DigitalOcean web interface, go to "console". Log in with the temporary password and change it to something else.

Make note of the host key fingerprints:

This one-liner takes all of the keys in /etc/ssh and runs them through a tool called "ssh-keygen". This tool is for generating (hence the name) but also

```
for f in /etc/ssh/ssh_host_*_key; do ssh-keygen -l -f "$f"; done
```

## Get a Domain name for the Server (Optional)

Pass

### Logging In Via SSH

Using "ssh", connect to the server.

```
ssh root@<ip-address>
```

Look at the host key fingerprint and see if it matches the one you got before. If it does, accept.

## Update and Install Useful Utilities

```
apt update && apt -y upgrade
```

On linux machines we will be using tools which help us see what's going on inside the machine in real time.

* nmap - Used to scan a network to see what machines are on it. Also scan individual machines and see what ports are open.

* netcat - run this to connect a "raw tcp" session and send data over. You can also open a port and listen for other machines trying to connect on that port.

* wireshark

* iptraf

* htop - See what's running

* git

* curl - A web browser you use on the command line. Enter the name of a website and it downloads it. You can also send get put post and delete requests, the way your web-browser does when you fill out a form or use a complicated web-app.

* dmesg - Use with the "-w" option to watch what the machine's kernel is doing.

* systemctl

* ?????? - Monitor an arbitrary file or directory for changes.

* avahi - browse

Some of these tools don't come with the distribution so you'll have to install them.

Check to see what all is installed. Good for troubleshooting.
```
apt list --installed
```

## Install and Configure VPN Server Software

We'll [this](https://github.com/Nyr/openvpn-install) program. Why do we trust this?

* Reviewed by Hak5

* Has 10000+ stars on GitHub
    
Once connected to the vpn by ssh

```
wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh
```

We need to edit the server.conf in order to enable ["client-to-client"](https://serverfault.com/questions/570316/how-can-multiple-clients-of-an-openvpn-server-find-each-other). Make a separate “username_connects_to_vpn.ovpn” per user.

To monitor who is connected use this code:

```
sudo watch -n 1 tail /etc/openvpn/server/openvpn-status.log
```

## Installation

### On Ubuntu

```
# Ubuntu Client (GUI)
sudo apt install network-manager-openvpn-gnome

# Ubuntu CMD
sudo apt -y install openvpn
```

Reboot. In the drop-down, it’s not “VPN”. It’s “Edit Connections…” Anyway, it’s documented somewhere, and kind of self-explanatory. Test with:

```
ip a
```

This should display an new device “tun0” or something similar. The address will be in the 10.8.0.0/24 range.

Assuming you’ve gotten the client.ovpn file in a secure manner:

```
sudo openvpn --config ./client.ovpn &
```

Note, using openvpn manually like this doesn’t route all traffic through the new "tun0" interface. I.e., if you test with "curl ipinfo.io" you will still see your address as in your physical location. This method is, however, what we need to make all the connected clients visible to one another.

## On Windows 10 Client

Downloaded the "Windows 10 Installer (NSIS)" from [here](https://openvpn.net/community-downloads/). Using the .ovpn config file. The first time you run the OpenVPN GUI, it tells you where to put the .ovpn file. (I believe it's c:\Users\username\OpenVPN\config.)

Once you are on this vpn, you should be able to ping (or nmap) other computers in the lab, which are connected to my raspberry pi.

## On a Raspberry Pi

A Raspberry Pi uses 2 WiFi network interface devices to create a vpn tunnel.
Disable ipv6.

Set up a Raspberry Pi as a WiFi access point and also a VPN client. This [link](https://gist.github.com/superjamie/ac55b6d2c080582a3e64) uses PIA (a commercial vpn service as the vpn.

The instructions from the link above make a one-network-card raspi vpn client. This does not make a 2-network-card vpn client, dhcp server and wifi access point. Pursue this and this tutorial instead. Or install network-manager, and then craft your own nmcli commands. Nmcli also has an interactive mode. There’s also nmtui, a curses-based ui, but it doesn’t control all the settings.

The instructions create a vpn client which starts *and* connects on boot. This is because there is a “sudo systemctl enable openvpn@client” command. Where “client” is the name which was specified when making a client .ovpn file, using Nyr’s script.

Notes: 

* /etc/openvpn/server/openvpn-status.log takes a little while to list and delist clients.

* [A WiFi Repeater](http://hawksites.newpaltz.edu/myerse/2018/07/11/raspberry-pi-relay/comment-page-1/)

* [Network Manager nmcli nmtui](https://gist.github.com/AugustoCiuffoletti/e9287365d031da9b3003023fdd9e10a3)

```
# apt: install NetworkManager package
apt -y install network-manager network-manager-openvpn
# apt: purge conflicting package
apt -y purge openresolv dhcpcd5
```

Use by running:

```
sudo nmtui
```

* Add WiFi client and WiFi AP.

* Connect to openvpn the normal way

* Get ovpn file from the Nyr server: `sudo openvpn --config your_ovpnfile.ovpn`
