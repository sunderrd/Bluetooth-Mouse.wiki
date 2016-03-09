### Bluefruit EZ-Key
- Created by: Adafruit  
- Cost: $19.95
- Operates at: 3-16V
- Dimensions: 23.01mm / 0.9" x 39.65mm / 1.56" x 4.25mm / 0.16"
- Weight: 4.41g

![The Chip](https://learn.adafruit.com/system/guides/images/000/000/379/medium800/1535_LRG.jpg?1448301430)  
[image from [Adafruit.com](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/sending-keys-via-serial#raw-hid-mouse-reports)]

The Bluefruit EZ-Key can connect to any bluetooth enabled device capable of receiving HID commands. The chip contains a pairing button to activate pairing with a bluetooth device. The device being connected to the EZ-Key can pair by its standard bluetooth pairing means and does not require any additional setup. Once paired, the chip will act as any standard bluetooth keyboard/mouse, including automatically pairing with the device when powered.

The chip has 12 input pins that act as keyboard/mouse commands. The pins are active-low and when connected to ground, one of twelve keys is sent to the paired device. These pins were not used for this project; rather, the chip's serial pins were connected with an Arduino Uno, which sends commands to the chip to control the signals sent via bluetooth.

Adafruit provides documentation on the device, including the given report codes for given mouse commands. It also provided the following Arduino function that outputs the mouse commands to the chip, given three parameters: an x and y direction of movement and a byte whose bits correlate to given button press inputs.

    void mouseCommand(uint8_t buttons, uint8_t x, uint8_t y) {
      Serial.write(0xFD);
      Serial.write((byte)0x00);
      Serial.write((byte)0x03);
      Serial.write(buttons);
      Serial.write(x);
      Serial.write(y);
      Serial.write((byte)0x00);
      Serial.write((byte)0x00);
      Serial.write((byte)0x00);
    }

The x and y directional parameters can be between -127 to 127. The values correlate to relative movement of the cursor on the screen, rather than absolute. This means that a value of 10 for x will move the mouse 10 units to the right of where it is currently located, not unit 10 of the screen. The button parameter is a bit mask of the different possible buttons, which bit 0 correlating to button 0 (left click), bit 1 to button 1 (right click), etc.

### [NEXT PAGE](https://github.com/sunderrd/Bluetooth-Mouse/wiki/The-Circuit)

### Sources / Additional Links:  
[Bluefruit EZ-Key](https://www.adafruit.com/products/1535)  
[Adafruit Documentation - General](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/overview)  
[Adafruit Documentation - Mouse Reports](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/sending-keys-via-serial#raw-hid-mouse-reports)  