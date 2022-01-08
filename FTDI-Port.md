<p>We call it FTDI Port because the most popular USB to Serial Adapters are based on FTDI chips. We recommend its adoption for ease of install and use. Those chips are there on the earliest Arduino boards and many external adapters for the wearable ones e.g. LiliPad and Arduino Pro Mini. There are plenty of those adapters out there. Most of them have a well known pinout order that we use on our board.</p>

<p>The main purpose of this port is to allow us uploading compiled code to the internal memory flash of the MCU. <br />
This is done through a bootloader. We recommend using Optiboot because of the small space it needs to run, freeing up more space in the MCU's flash memory.</p>

![FTDI Port instructions for Uploading firmware through Optiboot](https://github.com/sandrobenigno/WindRose/wiki/images/ftdi_optiboot.jpg)