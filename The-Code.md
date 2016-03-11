The code began with the function provided by the Adafruit documentation:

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

This was the only part of the code used that was not created specifically for this project. As previously noted, this function takes in three parameters: x and y directions and a byte whose bits correspond to button presses. In order to create a mouse, these three parameters had to be determined. In order to do this, four more functions had to be created.

To determine the values, the various inputs (push buttons and potentiometer) had to be read by the Arduino. To do so, pin values had to be set, as well as setting the pin modes to inputs for the given pins. In addition, the serial communication with the Bluefruit chip had to be set to a baud rate of 9600.

    //----------PINS---------//
    const byte rx_pin = 0;
    const byte tx_pin = 1;
    const byte left = 9;
    const byte up = 3;
    const byte right = 4;
    const byte down = 5;
    const byte left_click = 7;
    const byte right_click = 8;
    const byte dial = A0;
    const byte test_led = 13;
    //-----------------------//
    
    //----------Setup----------//
    void setup() {
      Serial.begin(9600);
      pinMode(left, INPUT);
      pinMode(up, INPUT);
      pinMode(right, INPUT);
      pinMode(down, INPUT);
      pinMode(left_click, INPUT);
      pinMode(right_click, INPUT);
      pinMode(test_led, OUTPUT);
    }
    //-------------------------//

Firstly, the direction of the mouse movement had to be determined. To do so, the Arduino reads the values of the four directional push buttons and selects whether the mouse movement (x/y) will be positive (right/down), negative (left, up) or zero:

    byte setMoveX() {
      byte x = 0;
      if (digitalRead(left) && !digitalRead(right)) x = -1;
      else if (digitalRead(right) && !digitalRead(left)) x = 1;
      else x = 0;
      return x*setMoveSpeed();
    }

    byte setMoveY() {
        byte y = 0;
      if (digitalRead(up) && !digitalRead(down)) y = -1;
      else if (digitalRead(down) && !digitalRead(up)) y = 1;
      else y = 0;
      return y*setMoveSpeed();
    }

The speed was initially set to default as 10, however eventually the speed would be made to change based on the potentiometer wired to an analog input:

    byte setMoveSpeed() {
      return analogRead(dial)/100;
    }

The value read in by the potentiometer ranges from 0-1023, so the value was divided by 100 to constrict the range of mouse speed to 0-10.

In addition, the button command byte had to be set. To set it, the Arduino reads the values of the two push buttons corresponding to the left and right buttons, and sets the bit to the corresponding value.

    byte setButtons() {
      byte buttons = 0;
      if (digitalRead(left_click)) buttons = 0x1;
      else if (digitalRead(right_click)) buttons = 0x2;
      else buttons = 0x0;
      return buttons;
    }

This code does not support more than one button press at the same time and prioritizes the left button over the right; however, it would be possible to allow multiple commands to be sent by bit shifting a high value into the corresponding bits.

Finally, the main loop command was created to control the input and output functions. The values from the input functions `setMoveX()`, `setMoveY()` and `setButtons()` are stored and, when a button is pressed, the values are sent to the Bluefruit chip.

    void loop() {
      byte move_x, move_y = 0;
      byte buttons = 0;
      
      move_x = setMoveX();
      move_y = setMoveY();
      buttons = setButtons();
  
      if (hasCommand()) {    
        mouseCommand(buttons, move_x, move_y);
      }
    }

It was necessary to only send values to the chip when buttons are pressed, as sending continuous commands led the mouse commands received by the paired device would be delayed.

In order to determine if a button as been pressed, and therefore a command needs to be sent, the `hasCommand()` function was created, which returns true if any button pin is high:

    boolean hasCommand() {
      return digitalRead(left) || digitalRead(right) || digitalRead(up) || digitalRead(down) || digitalRead(left_click) || digitalRead(right_click);
    }

### [NEXT PAGE](https://github.com/sunderrd/Bluetooth-Mouse/wiki/The-Results)