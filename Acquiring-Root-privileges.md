* Connect over UART. 
* Login with any of the known accounts
* use [vi](https://en.wikipedia.org/wiki/Vi#Interface) to edit /root/mameload.sh. 
* Add a new line at the top, containing: 
```echo -e "pass\npass" | passwd root ```
* Reboot the device. 
* Select and start any game to cause [mameload.sh](https://mameload.sh/) to run, exit the game, and cycle power. 

Even though the file is in \root, its permissions are set so any user can edit it. And since it runs at whenever you start a game, it's an easy way to reset the root password to a known value - "pass". After it has run once, you can edit the file again to remove the added line.

You can now  login with username root, password pass
Credits: BerryBerrySneaky