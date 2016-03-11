### Elements  
- Arduino Uno
- Bluefruit EZ-Key
- 6 push buttons
- Potentiometer
- 6 10kΩ resistors

![circuit](https://raw.githubusercontent.com/sunderrd/Bluetooth-Mouse/master/Images/Schematic.png)

The Bluefruit chip is connected to the Arduino's 5V power supply and ground. The UART RX pin on the chip is connected to the TX pin on the Arduino Uno to allow for serial communication. The TX pin on the chip was disconnected from the Arduino's RX pin during testing, as the chip does not send necessary information to the Uno, and the Uno malfunctioned while uploading code while connected.

Four push buttons are arranged in a diamond shape to act as the four directional buttons to move the cursor on the screen. Two more buttons are located next to these, which act as a left and right mouse buttons. Each of the push buttons are connected to the 5V terminal, through a 10kΩ pulldown resistor to ground and to a digital I/O pin on the Arduino. Through this setup, the push button will provide the Arduino pin with 5V (high) if the button is pressed and 0V (low) otherwise.

Lastly, there is a potentiometer that is connected to 5V, ground and an analog input pin on the Arduino. This allows the Arduino to read varying inputs, based on how much the potentiometer dial is turned. The values read by the Arduino range from 0-1023. These readings are used to determine the speed that the cursor will move when the directional push buttons are pressed.

![Final product](https://github.com/sunderrd/Bluetooth-Mouse/raw/master/Images/Circuit_Picture.JPG)

### [NEXT PAGE](https://github.com/sunderrd/Bluetooth-Mouse/wiki/The-Code)