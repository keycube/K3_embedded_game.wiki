Firstly, you need to download CircuitPython for raspberry pi PICO 2 W (any other version would not work) and flash it to your Pico.
Circuit Python can be found [here](https://adafruit-circuit-python.s3.amazonaws.com/index.html?prefix=bin/raspberry_pi_pico2_w/en_US/ ) , at the moment of writing, we use the latest alpha available, which is https://adafruit-circuit-python.s3.amazonaws.com/bin/raspberry_pi_pico2_w/en_US/adafruit-circuitpython-raspberry_pi_pico2_w-en_US-10.0.0-alpha.6.uf2.
This needs to be at least the 10.x.x version in order to be compatible with some libraries.

Then for connecting the screen to the PICO, several configurations are possible with the SPI protocole, but here's one below which is working if you just want to connect your Adafruit Sharp to a raspberry PICO W (1 or 2). Some pins may be different with the non W version, since the wifi is using some pin internally so it may shift some of the others. 
If you need to connect the pins differently, please use [this guide](https://randomnerdtutorials.com/raspberry-pi-pico-w-pinout-gpios/#spi) to check which pins are working together using SPI. 

##### Raspberry Pi PICO wiring with a Adafruit Sharp screen :

| PICO pin | SHARP pin    |
| -------- | ------------ |
| Any GND  | GND          |
| 3V3_O    | VIN (3.3-5V) |
| GP9      | CS           |
| GP10     | SCLK         |
| GP11     | MOSI         |
Please refer to this [image](https://components101.com/sites/default/files/component_pin/Raspberry%20Pi-Pico-W-pinout.png) if you don't have pin label on your Pico.