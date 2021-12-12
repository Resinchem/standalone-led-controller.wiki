**Please follow these steps carefully for a successful install.**

#### Requirements
* A Wemos D1 Mini or other ESP8266-based development board, such as a NodeMCU.  ESP32 boards should work, but you will need to update the libraries in the source code and then compile your own binary.  Honestly, an ESP32 is overkill for this project.
* A USB-to-micro USB data cable
* Flashing software suitable for your computer's operating system
* A downloaded copy of the latest .bin file from this repository's releases (e.g. standalone_led_x.xx_ESP8266.bin)

For flashing, I recommend either:
[NodeMCU PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher) (Windows or Mac)
[ESPHome Flasher](https://github.com/esphome/esphome-flasher) (Windows, Mac, Linux)

Neither of the above require installation.  Just go to the releases, download the executable file for your operating system and launch.

#### Installation Steps
Launch the flashing software (NodeMCU PyFlasher shown here, but both are nearly identical except NodeMCU PyFlasher has a few extra options).  Do not plug in the controller yet.

At the top of the window, drop down the box to see if any COM ports are listed.  Note the ones that are listed.

![INSTALL-PICTURE01](https://user-images.githubusercontent.com/55962781/145665415-f7862ca2-b0c9-4626-91dc-0ba07d20ca00.jpg)

Now use the USB-to-micro USB cable to connect the ESP8266 board to your computer.  Click the refresh/reload button next to the COM port in the flashing software and drop down the list again.  A new COM port should have appeared.  If so, select it.  If not, try unplugging and plugging in the USB cable again.  If a COM port still does not appear, you may need to install a USB-to-TTL driver on your machine.

Once the proper COM port is selected, load the standalone_led_x.xx_ESP8266.bin file you download from this repository as the firmware.  Then select the other options as shown below:

![INSTALL-_PICTURE02](https://user-images.githubusercontent.com/55962781/145665423-258b6fe9-212f-48c8-8ef4-d78ef605b503.jpg)

To summarize these settings (these are not present if using ESPHome Flasher):
Baud: 115200
Flash mode: Dual I/O (DIO)
Erase Flash: YES

Click the install button and watch the output window.  The MAC address of the board will be shown and you may want to record this as it could assist you in identifying the IP address of the controller once it is added to your WiFi network. 

![INSTALL-PICTURE03](https://user-images.githubusercontent.com/55962781/145665435-52ad26b7-86a3-45ed-88d6-908688cab547.jpg)

When the installation is complete, you will need to unplug and plug the USB cable back in to reset the board and remove it from bootloader (upload) mode.  You can now proceed with completing the WiFi onboarding and setting other options.  See the [First Time Setup](https://github.com/Resinchem/standalone-led-controller/wiki/03-First-Time-Setup) section of the wiki.