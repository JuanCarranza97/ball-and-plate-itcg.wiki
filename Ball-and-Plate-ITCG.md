# TOUCH SCREEN - ARDUINO - PYTHON Connection

While we were working in resistive touch screen, we found some information to work whit it on arduino, we tried to do it with our Raspberry pi Board, however, the IC MCP3008  it's not able to set a HIGH, LOW or tristate state in its terminals.
That's why we draw on to use the arduino UNO board to process the resistive touch and send this information by serial port to Raspberry Pi.

The next image shows work principle for touch screen, we took it from [4-Wire-Touch-Screen-Interface](http://blog.circuits4you.com/p/4-wire-touch-screen-interface-step-3_50.html).

![Touch Screen work Principle](https://github.com/JuanCarranza97/ball-and-plate-itcg/blob/master/serial_conection/arduino_extension/conections.PNG)

## How to test it?
For this we make an [arduino code](https://github.com/JuanCarranza97/ball-and-plate-itcg/tree/master/serial_conection/arduino_extension/arduino_code), where we did and take it by entering some commands by arduino serial port.

These are the available commands, an example and a little explication about them:
* sX,T - Get touch screen data X times each T (in milliseconds) with filter and counterout
   * Example: s10,100 (Get 10 touch screen positions applying the filter and counterout each 100 milliseconds)
* wX,T - Get touch screen data X times each T (in milliseconds) without filter and counterout
   * Example: s10,100 (Get 10 touch screen position each 100 milliseconds)
* aX,D - Get A0-A1 analogInput X times each T (in milliseconds)
   * Example: a11,250 (Get 11 A0-A1 analog read each 250 milliseconds)

![Imagen 1](https://github.com/JuanCarranza97/ball-and-plate-itcg/blob/master/screen_info.png)

##How does it work?