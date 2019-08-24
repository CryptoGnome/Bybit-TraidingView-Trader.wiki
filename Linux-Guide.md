_Big Thanks to @John106#9528 for contributing this!_
-----------------

Upload the directory to the user folder for example: home/username/Bybit-Bot

You need to install Wine (Win emulator for Linux) to start executables. Use (No)VNC or an x-forwarder session to setup wine for the first time.

**Commands to install:**

- sudo apt-get update && sudo apt-get dist-upgrade
- sudo reboot now
- sudo dpkg --add-architecture i386
- wget -nc https://dl.winehq.org/wine-builds/winehq.key
- sudo apt-key add winehq.key && rm winehq.key
- sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
- sudo apt update
- sudo apt install --install-recommends winehq-stable
- sudo apt install winbind screen unzip

Now in your remote session open a terminal and type : winecfg The Wine Configuration screen will shown. Click on the tab Application and browse to the bybit-tv-trader.exe

You can start the bybit-tv-trader.exe to test. Right mouse click on the exe and choose Wine Windows Program loader.

Install systemd startup script for automatic restart service** Now log in as root user and add /etc/systemd/system/Bybit-Bot.service. You can do that with VI or Nano (editor). For example change username to your your own user.
Add a new file and call it Bybit-Bot.service 
Add this script to the file:

--------------
_**SCRIPT**_


#/etc/systemd/system/Bybit-Bot.service

**[Unit]**

Description=Bybit-Bot After=network.target

**[Service]**

Restart=on-failure RestartSec=5 TimeoutSec=10 WorkingDirectory=/home/username/Bybit-Bot ExecStart=/usr/bin/wine bybit-tv-trader.exe

**[Install]**

WantedBy=multi-user.target

**********************************************
Save the script and log out the root user and log in with the user.

Commands: 

Open the ByBit TV bot application with Wine
- wine bybit-tv-trader.exe

Start the log of the service
- sudo systemctl start Bybit-Bot.service

Check the service status
- sudo systemctl status Bybit-Bot.service

Log check for Diagnosis
- sudo journalctl -u Bybit-Bot.service

------------------------------------------------
## Update Instructions:

- Stop the service : #  sudo systemctl stop Bybit-Bot.service
- Delete the old folder except the files keys.py and settings.py
- Check if you have a debug.log file if not add a new debug.log file.
- Now restart the deamon : #  sudo systemctl daemon-reload
- Check the service status : # sudo systemctl status Bybit-Bot.service