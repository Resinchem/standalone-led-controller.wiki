If you wish to change the controller pins used, increase the number of maximum LEDs, use an ESP32 or simply improve upon the firmware, you can simply download the source code and modify to fit your needs.

The code and comments should be pretty self-explanatory.  However, one note is that serial output is disabled by default.  To re-enable serial monitor output, simply change set the ```#define serial_debug``` value to 1.

Assure you have installed all the libraries indicated by the ```#includes``` at the top of the code.  This code has been successfully tested on the Wemos D1 Mini and the NodeMCU ESP8266 versions.  If you use a different board, you may need to update the libraries accordingly.

If you make significant improvements to the firmware (especially the ability to update setting without resetting or a way to install a compiled .bin OTA), feel free to share by submitting a PR. Please reserve submitting issues to true bugs or errors in functionality.  While you can submit feature requests, please realize that my C++/Arduino skills are somewhat limited, as is my time to dedicate to this particular project.  I will consider feature requests and attempt to implement as time allows. 

The biggest features I'd like to add (these are already on my list as mentioned elsewhere, so you do not need to submit a request):

* ~~Ability to change options without a full reset/onboard process~~ **Completed in v0.30**
* ~~Ability to select a .bin file from a web interface and update OTA~~ **Completed in v0.40**
* Brightness limiter based on the entered amps of the power supply
* Possible addition of some very basic effects (but I do not want to try to recreate [WLED](https://kno.wled.ge/), so don't ask!)