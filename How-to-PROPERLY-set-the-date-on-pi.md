If you do not want to install a workaround such as htpdate on your raspberry pi, there is a way to simply configure systemd timesyncd.
I will write a small guide here, in the near future.


**Install an NTP server on your computer**

I have installed ntp on my computer , it opened a port 123 on my computer 
I can use sudo ntpdate -u localhost to query the server and get my own time and date

**Change the configuration of the pi's systemd-timesync service**

Uncomment and change the NTP server IP address in the /etc/systemd/timesyncd.conf file.

**Register the changes**

To restart the service and register the changes to the conf file located at /etc/systemd/timesyncd.conf
Systemctl daemon-reload 

Systemctl restart systemd-timesyncd.service

Then, in order to reset the sync interval to 0 : 
Timedatectl set-ntp false
Timedatectl set-ntp true 
(This is done in order to force timesync to resync with the ntp server instantly. If that is not done then the interval between two separate timesync requests will be so big that one will have to wait ages before seeing if the new config works)

To check the new configuration's status, simply type in this command : 
timedatectl timesync-status