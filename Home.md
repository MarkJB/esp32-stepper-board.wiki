The esp32-stepper-board is designed primarily to control a hanging v plotter but could potentially drive other types of drawing machine (spherebot/eggbot/plotter) or even a CNC with the appropriate software.

This is an early prototype and work is mainly being done in the DEVKITC branch. This prototype is to enable firmware and software development.

Once we have working software/firmware I will start work on a non devkitc board.

### ## # Fixes and changes required for the v0.1 DEVKITC boards

* U4 (ESP-DEVKITC) Silkscreen is the wrong way round. There is no square 'pin1' but there is a silkscreen circle around the 3.3v pin. Also the DEVKITC USB port should be at the top of the board (contrary to what the PCB silkscreen shows). Ideally the ESP32 antenna should be at the top of the board and this has been fixed in v0.2.

* U4 (ESP-DEVKITc) **PIN37** (GPIO23) is connected to GND - needs rerouting to RENC_SW (Rotary encoder switch). Cut ground connections around pad (both sides) and add jumper wire to pin 3 (middle pin) on the rotary encode socket.
Before:
![Top of board](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_TOP.jpg)
![Bottom of board](https://raw.githubusercontent.com/wiki/MarkJB/esp32-stepper-board/images/GPIO23_BTM.jpg)

* U4 (ESP-DEVKITc) **PIN35** (GPIO1/TX) is connected to RENC_SW (Rotary encoder switch) - cut track and leave floating.

* U4 (ESP-DEVKITc) **PIN34** (GPIO3/RX) - Not connected - doesn't need re-routing

* U4 (ESP-DEVKITc) **PIN33** (GPIO21) is not connected - needs a link soldering to C/Z_DIR

* U4 (ESP-DEVKITc) **PIN32** (GND) is connected to C/Z_DIR - cut track and leave floating.