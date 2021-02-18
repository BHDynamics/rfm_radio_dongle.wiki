Having already seen an overview of the device, this section aims to provide you with a more detailed guide of how to get started with DynaLoRa-USB.

### Package Contents

You’ll get the assembled DynaLoRa-USB, a 2.54 mm 7-pin header in case you want to solder it to have an external interface, and a monopole antenna of the selected frequency.

# Quick Start

## CircuitPython

* Plug the board to a computer USB port. The Power LED should turn on.
* A disk drive unit called CIRCUITPY should appear. In addition, the RGB LED should begin to emit a slow pulsating green light.
* Open the CIRCUITPY drive and you will see a file called code.py. Just open it with your favourite code editor and start coding!
* If you want to use libraries, just put them in the lib folder inside the CIRCUITPY drive. Although you can technically use libraries in raw .py format, in order to save memory we recommend you use them cross compiled to the .mpy format using mpy-cross.

We recommend that you use Mu, a simple but functional IDE for CircuitPython with official support for DynaLoRa-USB. It integrates the serial console to check logs and access the REPL, and it also automatically recognizes the boards.

## Arduino

* Open the latest version of the Arduino IDE. You will have to download our board definitions. Don’t worry, it’s really easy!
* Open the File -> Preferences window. In the Additional Boards Manager URLs field, add the URL to the JSON containing our boards:

`https://bhdynamics.github.io/board_index/package_bhdynamics_index.json`

* Install the board definition. Go to Tools -> Board -> Boards Manager… and search for “BH Dynamics”. Select and install the package called BH Dynamics SAMD Boards.
* Plug the board to the computer USB port. If you’ve not used the Arduino Framework before or if the CircuitPython firmware is active, a CIRCUITPY disk drive will appear. You can safely ignore it, since you’re not going to use CircuitPython for now.
* In case the board has booted to CircuitPython, press the Reset button twice to enter the UF2 bootloader. The RGB LED should turn green and the blue LED should turn on.
* Then, you just have to select the board on Tools -> Board menu. Be sure you also select the right COM port (if you don’t have any other serial device plugged in your computer, it will be the only one on the list).
* Done! You can start sketching right away.

Please note that if you upload an Arduino sketch, the CircuitPython image will be erased and you will have to flash it again!

## Pin definition table

<table>
  <tr>
   <td><strong>Number</strong>
   </td>
   <td><strong>Pin name</strong>
   </td>
   <td><strong>ATSAMD Pin</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Digital</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>D0
   </td>
   <td>PA00
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>D1
   </td>
   <td>PA01
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>D2
   </td>
   <td>PA02
   </td>
   <td>Also A0
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>D3
   </td>
   <td>PA30
   </td>
   <td>SWDIO
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>D4
   </td>
   <td>PA31
   </td>
   <td>SWCLK
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>D5/BUTTON
   </td>
   <td>PA15
   </td>
   <td>USR Button
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>D6/RADIO_INT
   </td>
   <td>PA09
   </td>
   <td>Radio module interrupt
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>D7/RADIO_RESET
   </td>
   <td>PA10
   </td>
   <td>Radio module reset
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>D8/RADIO_CS
   </td>
   <td>PA11
   </td>
   <td>Radio module chip select
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>D9/SD_CS
   </td>
   <td>PA03
   </td>
   <td>SD Card chip select
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Miscellaneous</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>LED_PIN/D13
   </td>
   <td>PA27
   </td>
   <td>Blue LED
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>NEOPIXEL_PIN
   </td>
   <td>PA19
   </td>
   <td>NeoPixel RGB LED
   </td>
  </tr>
  <tr>
   <td><strong>SPI</strong>
   </td>
   <td><strong>On-Board SPI</strong>
   </td>
   <td>
   </td>
   <td>Radio & SD Card
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>SDI/MISO
   </td>
   <td>PA18
   </td>
   <td>SERCOM3.2
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>SDO/MOSI
   </td>
   <td>PA16
   </td>
   <td>SERCOM3.0
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>SCK
   </td>
   <td>PA17
   </td>
   <td>SERCOM3.1
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Analog</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>15
   </td>
   <td>A0
   </td>
   <td>PA02
   </td>
   <td>DAC
   </td>
  </tr>
  <tr>
   <td><strong>SPI1</strong>
   </td>
   <td><strong>Flash SPI</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>19
   </td>
   <td>FLASH_SDI/SDI1
   </td>
   <td>PA05
   </td>
   <td>SERCOM0.1
   </td>
  </tr>
  <tr>
   <td>20
   </td>
   <td>FLASH_SDO/SDO1
   </td>
   <td>PA04
   </td>
   <td>SERCOM0.0
   </td>
  </tr>
  <tr>
   <td>21
   </td>
   <td>FLASH_SCK/SCK1
   </td>
   <td>PA07
   </td>
   <td>SERCOM0.3
   </td>
  </tr>
  <tr>
   <td>22
   </td>
   <td>FLASH_CS/SS1
   </td>
   <td>PA06
   </td>
   <td>Digital IO, active low
   </td>
  </tr>
  <tr>
   <td><strong>Wire</strong>
   </td>
   <td><strong>Pin Header I2C</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>SDA
   </td>
   <td>PA00
   </td>
   <td>SERCOM1.0
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>SCL
   </td>
   <td>PA01
   </td>
   <td>SERCOM1.1
   </td>
  </tr>
  <tr>
   <td><strong>Serial1</strong>
   </td>
   <td><strong>Pin Header UART</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>TX
   </td>
   <td>PA00
   </td>
   <td>SERCOM1.0
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>RX
   </td>
   <td>PA01
   </td>
   <td>SERCOM1.1
   </td>
  </tr>
  <tr>
   <td><strong>SPI2</strong>
   </td>
   <td><strong>Pin Header SPI</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>SDI2/MISO2
   </td>
   <td>PA30
   </td>
   <td>SERCOM1.2
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>SDO2/MOSI2
   </td>
   <td>PA00
   </td>
   <td>SERCOM1.0
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>SCK2
   </td>
   <td>PA01
   </td>
   <td>SERCOM1.1
   </td>
  </tr>
</table>

The SD card reader is connected to the main, on-board SPI bus (the same one as the radio module!).

The above definitions are the default ones included in the provided CircuitPython build and Arduino core , but you can use the pins as any supported peripheral. In order to know what peripherals are supported on each pin, refer to the datasheet of the microcontrollers, I/O Multiplexing and Considerations section. You can also refer to the excellent Adafruit documentation in that regard!

### Power
DynaLoRa USB has a simple power supply scheme. It takes power from the USB port (5V) and converts it to 3.3V thanks to a DC/DC buck converter. Those 3.3V are used to power everything on the board, and are also present on the pin header to supply external power to any peripheral you want to connect. It is designed to supply up to 1A of continuous current, so you have plenty of power!

### Buttons
The board has two buttons: one labeled as USR, which is connected to D5 pin (PA15) with a pull-up resistor that can be used for anything you like (for example, triggering a radio message); and the other labeled as RST, which pulls the nRESET  line of the ATSAMD21 low, resetting the board.

If you press the reset button twice, the board will enter bootloader mode. A disk drive unit called DYLORABOOT will appear on your PC, where you can just drag and drop the .uf2 firmware files without the hassle of needing an external programmer.

## Getting started with CircuitPython
It’s time to get your first program running on DynaLoRa-USB! We’re assuming you will be using Windows, but the procedure on other operating systems is basically the same.

The first time you plug the board to the computer, Windows will automatically install the USB drivers. When the process is finished (it should take no more than 30 seconds), you will have a new USB device in the form of a 4 MB disk drive called CIRCUITPY, and a Virtual COM Port available:


![circuitpy-img](https://i.postimg.cc/MZ0j5TRv/circuitpy-img.png)
![comport-img](https://i.postimg.cc/qvqhpxF3/comport-img.png)

If you open the CIRCUITPY drive, you will find, among others, a file called code.py. That’s the main source code file, where you have to put your CircuitPython code. You can just open the file with your favourite text editor (NotePad++, VS Code, Sublime, etc.) and begin writing code; when you save the file the board will automatically begin execution. If you open a serial console on the right port (such as Termite), you will see CircuitPython’s output there.

Anyway, a more convenient way of writing CircuitPython code exists. The open-source, user-friendly [Mu Editor](https://codewith.mu/) has native CircuitPython support and has an integrated serial terminal, which makes it the ideal choice for developing with these boards.

**Important note: the build you can download from Mu's website is an old build that does not include the latest features, among them DynaLoRa-USB support. For now, until a new build is released, you'll have to use the latest nightly build. [Scroll to the bottom of this page](https://github.com/mu-editor/mu/tree/master/package), select your operating system and download the latest executable.**

![mu-example](https://i.postimg.cc/90S3ZVWV/mu-example.png)

If not, you just need to click the Mode button and select CircuitPython. It will automatically recognize any connected CircuitPython device.

Then, you just need to click Load to open the code.py file present in the CIRCUITPY drive and start coding. Open the Serial console with the corresponding button to access the output of the board and the command line (REPL).

For more details about CircuitPython and what to do next, please refer to the [Adafruit's documentation page](https://learn.adafruit.com/welcome-to-circuitpython/what-is-circuitpython). There you can find things like how to install libraries, common REPL commands, etc.

Please note that, before unplugging the USB cable, **it is necessary to eject the CIRCUITPY drive**. Operating with an SPI flash like the one the OBC and the EPS carry is not the same as working with a real USB drive. Because of that, it’s more susceptible to corruption and I/O errors, rendering your device unusable in the worst case.

### What do I do if things go wrong?

While tinkering with the board, sometimes the worst happens, the flash memory gets corrupted and you lose access to the CIRCUITPY drive. You may still boot into the UF2 bootloader and load firmware, but CircuitPython won’t work because the flash is stuck.

Luckily, you can easily fix this doing a flash mass erase. You can do it in a few different ways:

* If you have access to the REPL (i.e, CircuitPython is working but just without access to the CIRCUITPY drive) through Mu or any serial terminal, just type:

`>>> import storage`<br>
`>>> storage.erase_filesystem()`
 
The flash will be erased and the CIRCUITPY drive should appear again after a reset.
 
* If you don’t have access to the REPL, you can write a small Arduino program that performs the erase. To ease things, we provide a .uf2 file that you can just drag to the bootloader’s DYLORABOOT drive (press the reset button twice and it should appear). Here is the GitHub link to the source .ino file and the precompiled .uf2 binary:
 
SOON
 
* If that does not work because the flash is truly corrupted or damaged, you can replace it with a soldering iron. You can get those flash chips (GD25Q32CNIGR) from Mouser or LCSC for cheap.
 
Lastly, if things go REALLY wrong, the bootloader itself gets corrupted and the board doesn’t boot anymore, you can flash it again using a J-Link programmer. We recommend using the official J-Link Mini EDU, which is small, reliable and cheap for non-commercial use (under 20€). You can find the latest version on our Github, both in its own repository (source code) and in the Arduino Core port, which provides compiled binaries.
 
## Getting started with Arduino

If you don’t want to use CircuitPython, you can program the board using the Arduino Framework.

The first time you plug the board to the computer, Windows will automatically install the USB drivers. When the process is finished (it should take no more than 30 seconds), you will have a new USB device in the form of a 4 MB disk drive called CIRCUITPY, and a Virtual COM Port available. Since we won’t be using CircuitPython, you can safely ignore it, but we recommend entering the bootloader so the Arduino IDE gets the correct COM port. To do that, just press the reset button twice and you will see a new disk drive named OBCBOOT. The RGB LED will turn on green.

Before starting writing code, you will need to install the BH Dynamics Arduino core and board definitions to your IDE. It’s as easy as following these steps (note that I'm using the newest Arduino Pro IDE, hence the dark colors and aesthetic differences, but the procedure is the same):

* Start the Arduino IDE. Select File -> Preferences:
* In the “Additional Boards Manager URLs” text box, paste the URL where we store the files:

`https://bhdynamics.github.io/board_index/package_bhdynamics_index.json`

**Important note: we have updated the board link.** The previous one was `https://bhdynamics.github.io/board_index/package_dynossat_index.json` that NO LONGER WORKS. Please use the new one!

![arduino-boards-link](https://i.postimg.cc/3x2rxBWY/arduino-link-boards.jpg)

* Go to Tools->Board->Boards Manager. Search for "BH Dynamics" and install the packages:

![bhdynamics-arduino-boards](https://i.postimg.cc/hjZQ1r9N/arduino-board-manager.jpg)

* It’s done! You just have to select the board on Tools->Boards and the right COM port and start writing Arduino code. DynaLoRa-USB should be fully compatible with any SAMD21-based Arduino library (practically any Adafruit and Arduino Zero libraries).

**Please note that uploading Arduino programs will delete CircuitPython from the board** (but it won’t erase the SPI flash contents, so your Python code should be safe for later). To recover it, just enter the bootloader (remember, press reset twice) and drag and drop the CircuitPython .uf2 image file to the DYLORABOOT drive.