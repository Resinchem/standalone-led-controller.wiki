The following describes the process to follow immediately after firmware installation, or anytime the board is reset to change options.

### Joining the ESP AP
When the board is powered up for the first time after installation, or the reset command has been issued, the board will broadcast a local access point called ESPxxxxxx (where xxxxxx represents the last seven characters of the board's MAC address).

![SETUP-PICTURE01](https://user-images.githubusercontent.com/55962781/145665266-89b79f19-7c4a-45dd-99bf-6ff6ae0a1096.jpg)

Use your phone, tablet or laptop to connect to this local AP.  If asked if you want to stay connected to this network, select YES.  Your device may also prompt you to log into this network, which will open a browser and take you to inital setup page.  If this doesn't happen, open a browser and enter 192.168.4.1 in the browser's address bar.

### The Settings and Option Screens

![SETUP-PICTURE02_cropped](https://user-images.githubusercontent.com/55962781/145701412-c4397461-624b-40fc-9c93-5b057ed9c919.jpg)

The first step is to join the controller to your wifi network.  You may select the first option (Configure Wifi) which will perform a scan of all wifi networks in the area.  This could take up to 30-60 seconds, so be patient.  If you want to skip the scan and enter your wifi SSID manually, select the second option (Configure Wifi no scan). 

![SETUP-PICTURE03](https://user-images.githubusercontent.com/55962781/145665297-1a36492b-7783-4f49-aa84-2919afb4a426.jpg)

If you selected the scan option, all visible wifi networks will displayed.  Simply tap the desired network.  Otherwise, manually enter your wifi's name (SSID), then enter the wifi password.

Now enter the following options.  If you need to changes these options later, you can issue a reset command to update the values:

Option | Valid Values | Description
-------|--------------|------------
Number of PIRs| 1-2 | The number of motion detectors used in your build. Must be 1 or 2.
Number of LEDs | 1-600 | The total number of LED pixels in your install.  Currently limited to 600 max.
LED on time | 1-n | The total time, in seconds, that you wish the lights to remain on after motion detection _clears_ before they turn off again.
LED Brightness | 1-255 | The brightness level of the LEDs.  Note that very low values may not be detectable and they may appear off.
LED RGB | 0-255 | These are the combination of red, green and blue values for your LEDs. 

Note that the LED on time is the number of seconds that the LEDs will remain lit after the motion detection clears and resets to no motion.  This could be anywhere from 5-30+ seconds depending on the motion detector (the ones used in this project reset after approximately 5 seconds).  The LEDs will remain on for the number of seconds entered **_after_** the detector reports no motion and resets, not from the actual time when the LEDs first turn on.

For the LED Red, Green and Blue values, at least one must be greater than zero (or the lights will not illuminate).  If you wish the lights to be white, enter 255 for all three values.  For something like pure green, you would enter R:0 G:255 B:0.  If you need assistance with selecting a color, search for RGB color wheel.  On these sites, you can click a color wheel for desired color and they will give you the corresponding (R)ed, (G)reen and (B)lue values for that color.

After you have entered all values, tap the save button.  Your values are written to the controller and the following screen will display if successful:

![SETUP-PICTURE04_cropped](https://user-images.githubusercontent.com/55962781/145701362-e5ca9581-3a1a-4703-8520-807c2fe5c251.jpg)

At this point, the controller will reboot and attempt to join your wifi network.  If it fails, it will once again broadcast the ESPxxxxxx network.  Rejoin this network, carefully check that your wifi network password was entered correctly and try again.

You may need to use your router or other options to find the IP address of the controller once it is on your wifi (you can use the MAC address to assist if your captured it during the installation). If you need to later join a different wifi network or change any of the options, you can use the IP address to access the web interface and reset the controller and return to the above form.  See [Using the Web Interface](https://github.com/Resinchem/standalone-led-controller/wiki/04-Using-the-Web-Interface) in the wiki.