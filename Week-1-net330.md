password = badpassword


how to change password for catalyst 3750? how to reset?

[cisco reference](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)

download putty https://putty.org/index.html
connect usba cable to computer and serial to console port on switch
Change COM1 to COM3 or whatever it shows up as in devices with telnet
unplug switch and hold down mode button for ~15 seconds and the led SYST will be flashing
in console

flash_init Initializing Flash...
load_helper not needed for 3750, Loads helper files and extended commands from flash memory so that you can view directory contents or manipulate configuration files
dir flash: shows directory of all the files saved inside the network switch's internal memory
rename flash:config.text flash:config.old file exists 5a. delete existing config 5b. delete flash:config.old
rename flash:config.text flash:config.old hides the old config from the switch
boot factory boot, default config
n no
en english
rename flash:config.old flash:config.text enter
copy flash:config.text system:running-config enter
configure terminal

Sw1(config)#enable secret <new_secret_password>



!--- To overwrite existing enable password

Sw1(config)#enable password <new_enable_password>


!--- To overwrite existing vty password

Sw1(config)#line vty 0 15
Sw1(config-line)#password <new_vty_password>

Sw1(config-line)#login


!--- To overwrite existing console password

Sw1(config-line)#line con 0
Sw1(config-line)#password <new_console_password> 
exit config-line with exit
write memory