RaspPI Thermonitor AM2315 Sensor

RASPPI Sensor Setup Config Process:
(Follow Guide)

Install VIM
edit ~/.vimrc to have 
set no compatible
set ruler
syntax on
set tabstop=4
set expandtab

In rasps-config:
-Enable I2c
-Set it to boot to command line


On every boot:

add line to /etc/rc.local 

ln /dev/i2c-1 /dev/i2c-0


Configure it to hook onto wifi: modify /etc/wpa_supplicant/wpa_supplicant.conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev

update_config=1



network={

        ssid="RP-Dev"

        scan_ssid=1

        psk=“PW"

        mode=0

        proto=WPA2

}

Change password from default