If you wish to change the controller pins used, increase the number of maximum LEDs, use an ESP32 or simply improve upon the firmware, you can simply download the source code and modify to fit your needs.

The code and comments should be pretty self-explanatory.  However, one note is that serial output is disabled by default.  To re-enable serial monitor output, simply change set the ```#define serial_debug``` value to 1.

Assure you have installed the ESP8266 boards and all the libraries indicated by the ```#includes``` at the top of the code.  This code has been successfully tested on the Wemos D1 Mini and the NodeMCU ESP8266 versions.  If you use a different board, you may need to update the libraries accordingly.

If you make significant improvements to the firmware or found a unique use, feel free to share in the discussions. Please reserve submitting issues to true bugs or errors in functionality.  While you can submit feature requests in the disccusion area, please realize that my time is somewhat limited and has to be shared with other projects and tasks.  I will consider feature requests and attempt to implement as time allows. 

The biggest features I'd like to add (these are already on my list, so you do not need to submit a request):

* ~~Ability to change options without a full reset/onboard process~~ **Completed in v0.30**
* ~~Ability to select a .bin file from a web interface and update OTA~~ **Completed in v0.40**
* Brightness limiter based on the entered amps of the power supply
* ~~Possible addition of some very basic effects~~ (but I do not want to try to recreate [WLED](https://kno.wled.ge/), so don't ask!) **Completed in v0.45**
* Support for ESP32 boards
* Replace depreciated SPIFFS with LittleFS
* Provide option or version to use ToF sensors, based on distance, instead of PIR sensors