# Hardware
For any guitar pedal, audio must be sent in, processed depending on a user's chosen settings and then output again. These user inputs (rotary encoders), user outputs (display), and audio in/out must be connected to the Raspberry Pi 5 (RPi) via the 40-pin header.

## Planning
### User Interface
Since the functionality of the pedal from the beginning was nebulous, it was important to have a configurable interface that can adapt to the features that are added. To achieve this, it was decided that a set of rotary encoders with a GUI on a display would allow for many functions on each encoder and clear communication of what the controls do.

Small screens for the Raspberry Pi are plentiful, coming in the HAT format which attaches to the 40-pin header. A small 128x32 OLED display was chosen due to its compact size, great contrast, and low price. This can attach at the top of a "stack" of boards attached to this 40-pin header.

Bourns' PEC11R-4220F-S0024 was chosen due to the low price and availability with a fine 24PPR resolution. The selected model includes detents for a pleasant tactile feel and an embedded switch giving access to more functionality.
Due to the limited number of GPIO pins available on the RPi and with each rotary encoder requiring three, an I2C I/O expander (MCP23017) was chosen to reduce the pin usage while still triggering interrupts for real-time programming. This is achieved by having the state of each of its 16 pins available over the I2C bus, requiring a two-pin connection as opposed to the nine pins before.

### Audio In/Out
Since Raspberry Pis no longer have audio jacks, audio can be sent in or out by means of HDMI or Bluetooth natively which are needlessly complicated solutions when video or wireless capabilities are not required. Alternatively, a USB audio interface can be connected which contains its own amplification for inputs and outputs but must be connected over a USB cable. 
Ultimately, it was decided that I2S audio would be used. This serial protocol is designed specifically for on-board stereo audio signals between ADCs and DACs, but using a single CODEC chip means that stereo audio in and out capabilities can be on a small PCB connected direct to the Raspberry Pi's 40-pin connector. No Cables Required!

Since CODEC packages are small and Glasgow University's PCB manufacturing is limited, the Wolfson (now Cirrus Logic) WM8960 stereo CODEC was selected as Sparkfun sells a breakout board which contains a clock and expands the necessary pins to standard 2.54mm pitch which is easy to solder and probe.

## PCB Design
### Power Architecture
### I/O Expander
### CODEC Connections

## Testing
### Audio Testing

### Screen Testing

### Encoder Testing

# Software
## Planning
## Design
## Testing