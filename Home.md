The esp32-stepper-board is designed primarily to control a hanging v plotter but could potentially drive other types of drawing machine (spherebot/eggbot/plotter) or even a CNC with the appropriate software.

This is an early prototype and work is mainly being done in the DEVKITC branch. This prototype is to enable firmware and software development.

Once we have working software/firmware I will start work on a non devkitc board.

Fixes and changes required for the v0.1 DEVKITC boards

U4 (ESP-DEVKITC) Silkscreen is the wrong way round. There is no square 'pin1' but there is a silkscreen circle around the 3.3v pin. Also the DEVKITC USB port should be at the top of the board (contrary to what the PCB silkscreen shows). Ideally the ESP32 antenna should be at the top of the board and this has been fixed in v0.2.

U4 (ESP-DEVKITc) GPIO25 (PIN37)

U4 (ESP-DEVKITc) GPIO? (PIN35)(TX)

U4 (ESP-DEVKITc) GPIO? (PIN34)(RX)

U4 (ESP-DEVKITc) GPIO21 (PIN33)

U4 (ESP-DEVKITc) GND (PIN32)