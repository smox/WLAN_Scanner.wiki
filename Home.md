Welcome to the WLAN_Scanner wiki!

This is a small script to determine the signal strength of your wlan device.

Before you can start your measurements, you have to connect to the WLAN network you want to monitor.

After that you can start the script without options.
Without any options, the script will do 20 measurents in an interval of 0.5 seconds.

The default interface is wlan0. If you use an distribution with Systemd, the device name can be different.
In this case, please use the -a option to change the device name.
You can find out what device name your os is using if you type iwconfig.

If you have any questions please feel free to ask.
I also appreciate feature or bug requests.


best regards,
sm0x
