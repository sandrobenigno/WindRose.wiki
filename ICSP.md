<p>To program the board for the first time by adding a bootloader, there is an ICSP (In Circuit Serial Programming) port available. <br />
This can be done by softwares like AVRDUDE or Microchip Studio through a hardware like USBASP or AVRISP.</p>

This port also exposes some useful pins:
* MOSI is the digital pin ~D11 (wich is PWM capable).
* MISO is the digital pin D12.
* SCK is the digital pin D13.

![ICSP programming port.](https://github.com/sandrobenigno/WindRose/wiki/images/icsp.jpg)