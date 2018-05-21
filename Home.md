The esp32-stepper-board is designed primarily to control a hanging v plotter but could potentially drive other types of drawing machine (spherebot/eggbot/plotter) or even a CNC with the appropriate software.

This is an early prototype and work is mainly being done in the DEVKITC branch. This prototype is to enable firmware and software development.

Once we have working software/firmware I will start work on a non devkitc board.

### Fixes and changes required for the v0.1 DEVKITC boards

**Note:** To cut tracks, use a sharp scalpel. Set the blade on the track to cut and press the blade into the track. Move the blade half a millimeter away from the first cut and make another. While pressing the blade push it towards the first cut slightly to lift up the copper track. Remove loose copper and you should have a visible disconnect in the track. Check it is no longer electrically connected with a multimeter. Avoid damaging other tracks.

* U4 (ESP-DEVKITC) Silkscreen is the wrong way round. There is no square 'pin1' but there is a silkscreen circle around the 3.3v pin. Also the DEVKITC USB port should be at the top of the board (contrary to what the PCB silkscreen shows). Ideally the ESP32 antenna should be at the top of the board and this has been fixed in v0.2.

* U4 (ESP-DEVKITc) **PIN37** (GPIO23) is connected to GND - needs rerouting to RENC_SW (Rotary encoder switch). Cut ground connections around pad (both sides) and add link wire to pin 3 (middle pin) on the rotary encode socket.

Before:

**Top of board**
![Top of board](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_TOP.jpg)

**Bottom of board**
![Bottom of board](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_BTM.jpg)

After:

**Top of board**
![Top of board cut](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_TOP_CUT.jpg)

**Bottom of board**
![Bottom of board cut](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_BTM_CUT.jpg)

![Bottom of board link wire](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO1-RENC_SW_LINK.jpg)

* U4 (ESP-DEVKITc) **PIN35** (GPIO1/TX) is connected to RENC_SW (Rotary encoder switch) - cut track and leave floating.

Before:

![GPIO1 connected to Rotary encoder switch](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO1_TX_RENC_SW.jpg)

After:

![GPIO1 track cut (leave floating)](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO1_TX_CUT.jpg)

* U4 (ESP-DEVKITc) **PIN34** (GPIO3/RX) - Not connected - doesn't need re-routing

* U4 (ESP-DEVKITc) **PIN33** (GPIO21) is not connected - needs a link soldering to C/Z_DIR.
Link wire details to follow.

* U4 (ESP-DEVKITc) **PIN32** (GND) is connected to C/Z_DIR - cut track and leave floating.

Before:

![C/Z_DIR track before cutting](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/CZ_DIR.jpg)

After:

![C/Z_DIR track cut (leave floating)](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/CZ_DIR_CUT.jpg)
** Power track mod (incorrect track width used, add link wire to increase current carrying capacity)
![Bottom of board power track additional link wire](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/PWR_MOD.jpg)