### TOUCH SCREEN - ARDUINO - PYTHON Connection

While we were working in resistive touch screen, we found some information to work whit it on arduino, we tried to do it with our Raspberry pi Board, however, the IC MCP3008  it's not able to set a HIGH, LOW or tristate state in its terminals.
That's why we draw on to use the arduino UNO board to process the resistive touch and send this information by serial port to Raspberry Pi.

The next image shows work principle for touch screen, we took it from [4-Wire-Touch-Screen-Interface](http://blog.circuits4you.com/p/4-wire-touch-screen-interface-step-3_50.html).

![Imagen 1](https://github.com/JuanCarranza97/ball-and-plate-itcg/blob/master/screen_info.png)

##How does it work?