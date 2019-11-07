![Logo](docs/images/CraterDogLogo.png)

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patent 9,853,813 and any use of either without a license from Crater Dog Technologies™ will
be deemed an infringement of the patent.  Crater Dog Technologies™ retains full ownership of this
proprietary technology.  If you are interested in experimenting with, or licensing the technology,
please contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Getting Started
To get started with this project you should do the following:
 1. Purchase an [Adafruit BLE nRF52 Feather Board](https://www.adafruit.com/product/3406) from
 Adafruit.  Include in the order a rechargeable battery like the
 [Lithium Ion Polymer 3.7v 350mAh](https://www.adafruit.com/product/2750) which plugs into the
 board.
 1. Download and install, on your Mac or PC, the [Arduino IDE](https://www.arduino.cc/en/Main/Software).
 1. Clone this project on your computer by doing the following:
     ```
     git clone https://github.com/derknorton/cpp-bali-hsm-prototype.git
     ```
 1. Startup the Arduino IDE and open the application preferences using the `Arduino/Preferences...`
 menu.
 1. Set the "Sketchbook location:" to your new `cpp-bali-hsm-prototype` directory using the `Browse`
 button. This will make sure it can find your `libraries/` directory.
 1. Add the following URL to the "Additional Boards Manager URLs:"
     ```
     https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
     ```
 1. Add support for the Adafruit nRF52 boards using the `Tools/Board: "..."/Boards Manager...` menu.
 1. Change the "Type" from "All" to "Contributed". Then in the "Adafruit nRF52 by Adafruit" panel
 click on the `Install` button.  The installations takes a few minutes so don't panic.
 1. Once the installation is done, restart the Arduino IDE to have access to the new board types.
 1. Now set the current board type using the `Tools/Board: "..."/Adafruit Bluefruit Feather nRF52832`
 menu.
 1. Close the default _sketch_ that is currently open in the IDE.
 1. Open the sketch for the prototype that is in this folder of the project using the `File/Open...`
 menu:
     ```
     ./cpp-bali-hsm-prototype/HSMProto/HSMProto.ino
     ```
 1. Connect your feather board to your computer using a micro USB cable.
 1. Select the board type (Adafruit Bluefruit Feather nRF52832) from the `Tools/Board` menu.
 1. Select the serial port as something like "cu.SLAB_USBtoUART" from the `Tools/Port` menu.
 1. The nRF52832 processor has an outdated bootloader.  Select the "Bootloader DFU for the nRF52832"
 from the `Tools/Programmer` menu.
 1. Upload the new bootloader by selecting `Tools/Burn Bootloader` and then wait for it to finish.
 1. Click on the "check mark" button to compile the sketch, and then on the "right arrow" button to
 upload it to your board.
 1. When the code is done uploading, click on the "magnifying glass" button in the upper right
 corner to bring up the Serial Monitor.  You may need to set the "baud rate" to "115200" so that
 the output looks right.  You should see it output something like the following:
     ```
     13:35:41.771 -> The ArmorD™ v1 Console
     13:35:41.771 -> ----------------------
     13:35:41.771 ->
     13:35:41.771 -> Initializing the hardware security module (HSM)...
     13:35:41.771 -> Checking for a button...
     13:35:46.833 -> The button is disabled.
     13:35:46.833 -> Loading the state of the HSM...
     13:35:46.833 -> Reading the state file...
     13:35:46.833 -> The current state is: 1
     13:35:46.833 -> Done.
     13:35:46.833 ->
     13:35:46.833 -> Initializing the bluetooth module...
     13:35:46.833 -> Done.
     13:35:46.833 ->
     ```

Your ArmorD™ is now ready to receive connections from an HSM proxy running on a mobile device
or laptop computer.
