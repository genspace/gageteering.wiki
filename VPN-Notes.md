#Set up a server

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
