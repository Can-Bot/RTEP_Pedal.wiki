# Signalsmith Stretch
https://github.com/Signalsmith-Audio/signalsmith-stretch

The basis for the pitch shifting used in this project.

# libgpiod
https://github.com/brgl/libgpiod

C library for GPIO handling.

# libgpiod Event Demo
https://github.com/berndporr/libgpiod_event_demo/tree/main

Example Code by Bernd Porr to implement a non-blocking interrupt handler from a Raspberry Pi GPIO pin.

# IIR1
https://github.com/berndporr/iir1

High performance, real-time, C++ filter library based on the IIR architecture.

# Waveshare OLED Display
https://www.waveshare.com/wiki/2.23inch_OLED_HAT

This display was chosen due to its small size, OLED technology, and low cost. The "SSD1305" demo code was tested then adapted into the `SSD1305.cpp` and `.h` in [`/code/src/ui`](https://github.com/Can-Bot/RTEP_Pedal/tree/main/code/src/ui).

# SparkFun WM8960 Stereo Audio CODEC Breakout
https://www.sparkfun.com/sparkfun-audio-codec-breakout-wm8960.html
https://github.com/sparkfun/SparkFun_Audio_Codec_Breakout_WM8960

The SparkFun WM8960 Stereo Audio CODEC Breakout provides an easy to use method to include a stereo audio CODEC in a project where PCB fabrication or assembly is limited. The schematic and hookup guide were useful for debugging.

https://github.com/raspberrypi/linux/blob/rpi-6.12.y/arch/arm/boot/dts/overlays/wm8960-soundcard-overlay.dts

The built-in WM8960 overlay for Raspbian was used for the CODEC which enabled I2S in and out, however hardware issues on our end meant that usable audio was not generated.

# Acknowledgments
Thank you to the technicians of JWSE at Glasgow University for their assistance with ordering parts and fabricating PCBs.
