
# 1 Flash Raspberry Image onto CM4
## 1.1 Install RPiBoot

Install RPiBoot on Windows/Linux/MacOS. See https://github.com/raspberrypi/usbboot

Under MACOS you can do simply:
``` bash
git clone --recurse-submodules --shallow-submodules --depth=1 https://github.com/raspberrypi/usbboot 

cd usbboot 
brew install libusb 
brew install pkg-config 
make sudo 
./rpiboot
```

## 1.2 Install Raspberry Pi Imager

Download and install the Raspberry Pi Imager from here: [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

## 1.3 Flash Raspberry Pi Image
---
> [!NOTE]
>  To be added ...


# 2 Configure Compute Module
---
## 2.1 Basic Configuration
---
### 2.1.1 Log into Compute Module
Make sure you can connect to the Compute Module. See [[Connect to the Robot]]. Log into the Compute Module using

```bash
ssh admin@<hostname>
```

Under MACOS, it can be necessary do to 

```bash
ssh admin@<hostname>.local
```

Enter the password you selected in the flashing stage.

You can also copy your ssh key to the Compute Module using 

```bash
ssh-copy-id admin@<hostname>
```

to prevent password queries in the future. To even simplify the log-in process more, the ssh config can also be stored in

```bash
sudo nano ~/.ssh/config
```

and then add

```bash
Host <hostname>
	HostName <hostname>
	User admin
	IdentityFile ~/.ssh/id_rsa
```

Replace `~/.ssh/id_rsa` with the public key that has been copied using `ssh-copy-id`

### 2.1.2 Update Compute Module
Run 
```bash
sudo apt-get update
```

### 2.1.3 Setup config.txt
Open up the `config.txt` with
```bash
sudo nano /boot/config.txt
```
Remove the lines
```bash
oth_mode=1
```
and
```bash
dtparam=audio-on
```

In the end of the file add
```bash
dtoverlay=dwc2
dtoverlay=uart5
dtoverlay=googlevoicehat-soundcard  # for sound
```
If using an external antenna, also add
```bash
dtparam=ant2
```

## 2.2 Setup Networking
---
### 2.2.1 Add USB-Networking to cmdline.txt
Open `cmdline.txt` with
```bash
sudo nano /boot/cmdline.txt
```
Add the following after `rootwait`
```bash
modules-load=dwc2,g_ether
```
to enable RNDIS USB to Ethernet networking.

### 2.2.2 Enable Virtual Access Point
Install `hostapd` and `dnsmasq` libraries using
``` bash
sudo apt install hostapd dnsmasq -y
```
Create or edit `/etc/network/interfaces.d/wlan0_ap`
```bash
sudo nano /etc/network/interfaces.d/wlan0_ap
```
and add
``` bash
auto wlan0_ap
iface wlan0_ap inet static
    address 192.168.50.1
    netmask 255.255.255.0
```

Create `/etc/hostapd/hostapd.conf` with

```
sudo nano /etc/hostapd/hostapd.conf
```
and add
```bash
interface=wlan0_ap
ssid=<hostname>_ap
hw_mode=g
channel=6
auth_algs=1
wmm_enabled=0
wpa=2
wpa_passphrase=bilbobeutlin
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
```
with. `<hostname>` being the robot's name.

Then point to this in `/etc/default/hostapd`:

```bash
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

Backup the default config and create a new one:

```bash
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
sudo nano /etc/dnsmasq.conf
```
Add:
```
interface=wlan0_ap
dhcp-range=192.168.50.10,192.168.50.100,255.255.255.0,24h
```

Add this to the bottom of `/etc/dhcpcd.conf`
```bash
sudo nano /etc/dhcpcd.conf
```

```bash
interface wlan0_ap
    static ip_address=192.168.50.1/24
    nohook wpa_supplicant
```

Enable Services
```bash
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl enable dnsmasq
```

Create `/etc/systemd/system/wlan0_ap.service`

```bash
sudo nano /etc/systemd/system/wlan0_ap.service
```

```bash
[Unit]
Description=Create virtual interface for AP
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/iw dev wlan0 interface add wlan0_ap type __ap
ExecStartPost=/sbin/ip link set wlan0_ap up

[Install]
WantedBy=multi-user.target
```

Enable it

``` bash
sudo systemctl enable wlan0_ap.service
```

### 2.2.3 Disable WIFI Powersave
Edit the `/etc/rc.local` file with
```bash
sudo nano /etc/rc.local
```
Before the `exit 0` line add
```bash
/sbin/iwconfig wlan0 power off
```
## 2.3 Install Micropython and Hardware

Run
```bash
sudo apt-get install python3-distutils -y 
sudo apt-get install pip -y 
sudo apt install --upgrade python3-setuptools -y
```

Then run
```bash
pip3 install --upgrade adafruit-python-shell 
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py 
sudo -E env PATH=$PATH python3 raspi-blinka.py
```
and follow the installer. The Compute Module will reboot after that.

## 2.4 Python Libraries

Run the following to install all necessary python libraries
```bash
pip3 install orjson evdev h5py cobs pygame dacite adafruit-circuitpython-ssd1306 luma.oled gtts pydub pyttsx3 edge_tts qmt
```

## 2.5 Create Necessary Folders

```bash
cd ~
mkdir robot
mkdir robot/config
mkdir robot/software
mkdir robot/control
mkdir robot/experiments
mkdir robot/venv
mkdir robot/logs
mkdir robot/utils
mkdir robot/calibration
```
## 2.6 Install Additional Packages

Run
```bash
sudo apt-get install git -y
```

```bash
sudo apt-get install graphviz -y
```

```bash
sudo apt install ffmpeg -y
```

## 2.7 Configure Sound System

Open `asound.conf` with
```bash
sudo nano /etc/asound.conf
```
and add
```bash
pcm.!default {
    type asym
    playback.pcm {
        type dmix
        ipc_key 1024
        slave {
            pcm "hw:0,0"   # Replace with your card and device
            rate 48000     # Use your device's native rate
        }
    }
    capture.pcm {
        type dsnoop
        ipc_key 1025
        slave {
            pcm "hw:0,0"
            rate 48000
        }
    }
}

ctl.!default {
    type hw
    card 0
}
```

Run
```bash
sudo apt-get install sox libsox-fmt-mp3
```

Add a zero sound to startup to disable popping sound when playing a new sound. Open `crontab` with
```bash
crontab -e
```
and add at the end of the file
```bash
@reboot sleep 30 && nohup play -n synth 0 sine 0 repeat > /dev/null 2>&1 &
```

## 2.8 Enable Startup Script

Open `crontab` with
```bash
crontab -e
```
and add to the end of the file
```bash
@reboot sleep 5 && /usr/bin/python3 /home/admin/robot/software/robot/applications/startup.py &
```
## 2.9 Optional Steps

### 2.9.1 Fish Shell

Install fish shell with
```bash
sudo apt install fish -y
```
Add a custom `ipinfo` command with
```bash
nano nano ~/.config/fish/config.fish
```
and add
```bash
alias ipinfo="ip -br -c a"
set fish_greeting ''
```
To enable it immediately run
```bash
source ~/.config/fish/config.fish
```

**Optional**: Remove SSH greetings:
```bash
sudo rm -r /etc/motd
```

### 2.9.2 Enable Camera

Install an older numpy version to use OpenCV
```bash
pip3 install --upgrade numpy==1.22.4
```

Install necessary libraries
```bash
sudo apt-get install libgl1 libcap-dev python3 python3-pip python3-picamera2  python3-dev python3-libcamera python3-kms++ -y
```

Add the camera to `config.txt` with
```bash
sudo nano /boot/config.txt
```
and add
```bash
dtoverlay=<camera>,cam1
```
with `<camera>` being the installed camera:

| Camera Version                                           | Overlay Command         |
| -------------------------------------------------------- | ----------------------- |
| v3 (new Raspberry Pi Camera v3, normal and wide version) | `dtoverlay=imx708,cam1` |
| v2 (Raspberry Pi Camera v2)                              | `dtoverlay=imx219,cam1` |
| v1 (and most of non-official Raspberry Pi cameras)       | `dtoverlay=ov5647,cam1` |
