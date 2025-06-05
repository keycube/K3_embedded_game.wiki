# Initial research

## Other game projects

- [Comparison](https://picockpit.com/raspberry-pi/gaming-on-the-raspberry-pi-pico/#How_powerful_is_the_Raspberry_Pi_Pico) of Raspberry Pi Pico **1**'s specs with several retro consoles, and emulator projects made on it.
- Same [resource](https://picockpit.com/raspberry-pi/gaming-on-the-raspberry-pi-pico/#Code_for_Pimoroni_Picosystem_Pong-like_game) with MicroPython Pong example

## Screen resolutions

| Device | Resolution |
|--------|------------|
| Playdate | 400 × 240 |
| I2C OLED Display (commonly used screen for Raspberry Pi Pico projects) | 128×64 |

## Guides and tools

- [CircuitPython beginner's guide](https://learn.adafruit.com/getting-started-with-raspberry-pi-pico-circuitpython/circuitpython-programming-basics)
- [Recommended IDE](https://learn.adafruit.com/welcome-to-circuitpython/installing-mu-editor) to get Raspberry's output on the computer console. Useful to get started if screen output is not available.
- [PuTTY](https://www.putty.org) to get access to the Raspberry's REPL alone
- [Blinka + FT232H](https://learn.adafruit.com/circuitpython-on-any-computer-with-ft232h/running-circuitpython-code-without-circuitpython) to run CircuitPython on Windows and still access Raspberry's output devices such as the screen.
- [Web emulation](https://wokwi.com/projects/new/circuitpython-pi-pico) with CircuitPython Pico

## Graphical library

The graphical library used by CircuitPython is **displayio**. It handles bitmaps, which can be generated from code or loaded from the disk. It works with a hierarchy of groups system. [Documentation can be found here.](https://learn.adafruit.com/circuitpython-display-support-using-displayio/introduction)




