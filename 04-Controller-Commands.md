If you know the IP address of the controller (if not, use your router to find it), you can issue commands to the controller to reboot, reset or put it in over-the-air update mode.  For all commands, you will enter the IP address of the controller followed by /command in this format:

my.controller.ip.address/command

For the examples here, a sample IP address of 192.168.1.244 will be used.  Just substitute your controller's IP address.

### Rebooting the Controller

If you need to reboot the controller for any reason, such as unresponsiveness, you can reboot it as long as it is still on your wifi network with the following command:

** 192.168.1.244/restart ** (remember to substitute your controller's IP address)

The following page will be displayed if the command is successful:

![COMMANDS-PICTURE01](https://user-images.githubusercontent.com/55962781/145665330-b6d36c12-42e4-4df1-9454-05dbc5658177.jpg)

The web page will not update after this message, but the LEDs will light in blue for 1-2 seconds and then turn off to indicate that the reboot has completed.  If the message is not displayed and the page times out, try unplugging and plugging the controller in again to reset it.

### Resetting the Controller (changing options)

If you need to change any of the options (wifi, color, brightness, time on, etc.), currently you must reset the controller and repeat the onboarding process, including joining the controller's AP, as described on the Setup and Options page of the wiki.  Issue the following command to change any setting:

** 192.168.1.244/reset ** (substitute your IP address)

There is no confirmation step as the reset command is issued immediately, but the following page is shown if the reset succeeds:

![COMMANDS-PICTURE02](https://user-images.githubusercontent.com/55962781/145665343-8882967e-8e5a-46ef-a9bb-e3bf869cd8f7.jpg)

It is hoped that future versions will allow you to reset some options, like colors, time and brightness without a complete reset of the controller.  Currently, a reset is the only way to change these.

### Performing an OTA Update

After the initial installation process, you can apply later updates or new versions over-the-air, without removing the controller from its installed location or connecting it to a computer.  Currently, however, this method only works using the Arudino IDE (or other platform that supports compiling/uploading such as PlatformIO) and the source code.  See the wiki Updates section for more details.  But to place the controller in OTA mode, issue the following command:

** 192.168.1.244/otaupdate ** (substitute your controller's IP address)

Once the controller is in OTA mode and ready to accept an update, the following page will be returned:

![COMMANDS-PICTURE03](https://user-images.githubusercontent.com/55962781/145665365-ccbd591c-d16c-407b-bb14-bf30554e53a4.jpg)

If the upload does not begin in approximately 20 seconds, the controller will revert to normal operation (but the web page does not change).  If you did not start the update in time, simply reissue the /otaupdate command again.