### Bluefruit EZ-Key
- Created by: Adafruit  
- Cost: $19.95
- details

The Bluefruit EZ-Key can connect to any bluetooth enabled device capable of receiving HID commands. To connect with a device,

The chip has 12 input pins that act as keyboard/mouse commands. The pins are active-low and when connected to ground, one of twelve keys is sent to the paired device. These pins were not used for this project; rather, the chip's serial pins were connected with an Arduino Uno, which sends commands to the chip to control the signals sent via bluetooth.