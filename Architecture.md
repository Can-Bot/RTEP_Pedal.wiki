# Hardware Architecture
![Hardware USB flow diagram](https://github.com/Can-Bot/RTEP_Pedal/blob/main/images/Hardware/HW_USBflow.png)
Since the CODEC does not yet function reliably, a USB sound card is connected to the RPi for audio in and out using USB Audio. Attached to the top of the Pi is the harmoniser HAT PCB which contains the currently unused CODEC and audio connectors as well as the encoders for control of the GUI. The GUI is displayed on a separate OLED display HAT attached to the top of the harmoniser HAT.

# Software Architecture