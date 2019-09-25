# Setup

## Install Arduino IDE

https://www.arduino.cc/en/main/software

## Install Node

```
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install nodejs
node -v
```
## Install Node Red

```
sudo npm install -g --unsafe-perm node-red
sudo ufw allow 1880
node-red
```

# Usage

https://flows.nodered.org/?num_pages=1

node-red-contrib-ui: {ip}:1880/{end-point} | {ip}:1880/ui