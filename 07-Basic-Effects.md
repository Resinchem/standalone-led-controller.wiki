Version 0.45 adds somve very basic effects.  I do not plan on adding any additional effects beyond those supplied here (but you never know!).

### Current Effects
This table lists the effect name and a brief description.  Unless otherwise noted, the effect uses the same color as the motion detector that the effect is assigned to.

Effect Name | General Description
------------|--------------------
Solid | (Default) All LED pixels turn on at the same time
Chase | LEDs turn on sequentially, starting at the beginning of the LED strip to the end of the strip
Chase-Reverse | LEDs turn on sequentially, starting at the end of the LED strip and lighing in reverse to the starting
In-Out | LEDs light from the middle of the strip outward to the beginning and end of the strip
2-Segment | This is the only effect that uses two colors (Motion 1 color AND Motion 2 color).  One color starts at one end of the strip and the other color at the other end.  They meet and cross in the middle.

If you wish the color and effect to be the same regardless of which motion detector picks up motion, just set the color and effect to the same values for both Motion 1 and Motion 2.

### Using Only One Motion Detector
If you are using only one motion detector, the settings for Motion 2 are ignored... except for the 2-segment effect.  It will use the color settings for Motion 2 as the secondary color.

### Creating New Effects
As I mentioned elsewhere, please don't request new effects.  I have no intention of trying to duplicate the outstanding WLED firmware by Aircookie.  If you want more effects, color palettes, segments, presets, etc., I highly recommend you take a look at his firmware that is also made for the ESP8266/ESP32.

However, if you wish to add or experiment with your own effects, I've tried to document the code to assist and you can follow my basic effects as an example.  See the wiki setion on [Modifying the Code](https://github.com/Resinchem/standalone-led-controller/wiki/06-Modifying-the-Code) if you are interested.
