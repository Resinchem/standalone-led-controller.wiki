The following describes the process to follow immediately after firmware installation, or anytime the board is reset to change the WiFi or device name.

### Joining the AP Hotspot
When the board is powered up for the first time after installation, or the reset command has been issued, the board will broadcast a local access point called MotionLED_AP (prior to v0.46, this AP was called ESPxxxxxx where xxxxxx is a series of letters/numbers based board's MAC address).

![11_Onboarding](https://github.com/Resinchem/standalone-led-controller/assets/55962781/488c8185-a0d4-48b6-9536-7a8d8c5dde9c)

Use your phone, tablet or laptop to connect to this local MotionLED_AP.  If asked if you want to stay connected to this network, select YES.  Your device may also prompt you to log into this network, which will open a browser and take you to inital setup page.  If this doesn't happen, open a browser and enter 192.168.4.1 in the browser's address bar.

### The Settings and Option Screens

![12_Onboarding](https://github.com/Resinchem/standalone-led-controller/assets/55962781/4f8d2c42-d6fd-40a1-8676-f0398ddf967a)

The first step is to join the controller to your WiFi network.  Select the first option (Configure WiFi) which will perform a scan of all wifi networks in the area.  This could take up to 30-60 seconds, so be patient.  

![13_Onboarding](https://github.com/Resinchem/standalone-led-controller/assets/55962781/562963e1-a7d1-45da-9b60-0eb8853ea479)

All visible WiFi networks will displayed.  Simply tap the desired network or manually enter your WiFi's name (SSID), then enter the WiFi password.

Now scroll down and enter the following options. All fields are **required**. All values, *except for device name* may be changed later via the web interface.  The options and valid values are described below:

![14_Onboarding](https://github.com/Resinchem/standalone-led-controller/assets/55962781/5915504f-7605-47c8-894c-eecef67d4d3c)

Option | Valid Values | Description
-------|--------------|------------
Device Name| a-z, A-Z, 0-9, _ and -|Enter a unique name for your device. 24 characters max, no spaces! This will be used for the WiFi and OTA host names along with differentiating multiple MotionLED devices if you have more than one.  See additional notes below.
Number of PIRs| 1-2 | The number of motion detectors used in your build. Must be 1 or 2.
Number of LEDs | 1-600 | The total number of LED pixels in your install.  Currently limited to 600 max.
LED on time | 1-n | The total time, in seconds, that you wish the lights to remain on after motion detection _clears_ before they turn off again.
LED Brightness | 1-255 | The brightness level of the LEDs.  Note that very low values may not be detectable and they may appear off.
LED RGB | 0-255 | These are the combination of red, green and blue values for your LEDs. 

*Additional Notes*

**Device Name**: (v0.46 and later) This provides a unique identifier for each device on your network if you install more than one. It will be shown at the top of the web setting page to assist in knowing which device you are using.  In addition, this name will be used for the WiFi hostname which can help you identify the device in your router to obtain the IP address.  Not all routers will recognize this setting.  And some routers may or may not recognize a host name with an underscore or dash.  For the best compatibility, use just a combination of letters and numbers. The device name **_cannot_** be changed after this step.  If you wish to change the device name at a later time, you will need to reset the board via the web interface and complete this onboarding process again. 


**LED on time**: Note that the LED on time is the number of seconds that the LEDs will remain lit after the motion detection clears and resets to no motion.  This could be anywhere from 5-30+ seconds depending on the motion detector (the ones used in this project reset after approximately 5 seconds).  The LEDs will remain on for the number of seconds entered **_after_** the detector reports no motion and resets, not from the actual time when the LEDs first turn on.

**LED RGB**: For the LED Red, Green and Blue values, at least one must be greater than zero (or the lights will not illuminate).  If you wish the lights to be white, enter 255 for all three values.  For something like pure green, you would enter R:0 G:255 B:0.  If you need assistance with selecting a color, search for RGB color wheel.  On these sites, you can click a color wheel for desired color and they will give you the corresponding (R)ed, (G)reen and (B)lue values for that color.

After you have entered all values, tap the save button.  Your values are written to the controller and the following screen will display if successful:

![SETUP-PICTURE04_cropped](https://user-images.githubusercontent.com/55962781/145701362-e5ca9581-3a1a-4703-8520-807c2fe5c251.jpg)

At this point, the controller will reboot and attempt to join your wifi network.  If successful, the LEDs will turn on briefly in blue, followed by alternating red/green (indicating OTA updates are active) and then turn off until motion is detected. If it fails, it will once again broadcast the MotionLED_AP network.  Rejoin this network, carefully check that your wifi network password was entered correctly and try again.

You may need to use your router or other options to find the IP address of the controller once it is on your wifi (you can use the device name if your router recognizes it or the MAC address to assist if your captured it during the installation). If you need to later join a different wifi network or change the device name, you can use the IP address to access the web interface and reset the controller and then onboard the device again as described on this page.  See [Using the Web Interface](https://github.com/Resinchem/standalone-led-controller/wiki/04-Using-the-Web-Interface) in the wiki.