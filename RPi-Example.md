1. Install latest version of Minibian (or your favourite flavour of Raspbian)

2. Change locale, timezone etc:

`sudo raspi-config`

3. Undertake some mandatory configuration changes including password resets:
	Change root PW

`passwd root`

Add new user account (not root). Nb. Minibian does not have 'pi' user by default. This is not necessary for Raspbian distro's.

`adduser pi`

Add user to sudoers file:

`adduser pi sudo`

Change hostname:

`nano /etc/hostname`

4. Reset passwords for pi and root:
```
passwd pi
passwd root
```

5. Install pynx584 for interfacing with alarm: 

`sudo pip3 install pynx584`

Nb. You can upgrade pynx584 by running: sudo pip3 install pynx584 --upgrade

6. Insert your USB to serial device and give permission to the USB device for the pi user account:

`sudo usermod -a -G dialout pi`

Nb. If the usb-to-serial device is not detected, you may need to run:

`apt-get install firmware-linux-free`

7. Run pynx584_server at startup by modifying /etc/rc.local
This do not function on newer rpi versions, use systemd services instead.
`sudo nano /etc/rc.local`

Add the following line (or similar):

`sudo su - pi -c '/usr/local/bin/nx584_server --config /home/pi/config.ini --serial /dev/ttyUSB0 --baudrate 9600 --listen 192.168.1.100 --port 5007 --log /home/pi/nx584.log'`

Nb. This will log output to /home/pi/nx584.log. Make sure log file exists, and that pi user has access to it:

`sudo chown pi /home/pi/nx584.log`