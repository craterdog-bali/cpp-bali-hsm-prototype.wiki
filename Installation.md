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
 Adafruit. Include in the order a rechargeable battery like the
 [Lithium Ion Polymer 3.7v 350mAh](https://www.adafruit.com/product/2750) which plugs into the
 board.
 1. Download and install, on your Mac or PC, the [Arduino IDE](https://www.arduino.cc/en/Main/Software).
 1. Configure the IDE by following
 [these instructions](https://learn.adafruit.com/adafruit-arduino-ide-setup/arduino-1-dot-6-x-ide).
 1. Clone this project on your computer by doing the following:
     ```
     git clone https://github.com/derknorton/cpp-bali-hsm-prototype.git
     ```
 1. Open the Arduino IDE and using the `Arduino/Preferences...` menu set the "Sketchbook location"
 to be the `cpp-bali-hsm-prototype` directory using the `Browse` button. This will make sure it can
 find your `libraries/` directory.
 1. Load the _sketch_ that is in this folder of the project using the `File/Open...` menu:
     ```
     ./cpp-bali-hsm-prototype/HSMProto/HSMProto.ino
     ```
 1. Connect your feather board to your computer using a micro USB cable.
 1. Select the board type (Adafruit Bluefruit Feather nRF52832) from the `Tools/Board` menu.
 1. Select the serial port as something like "cu.SLAB_USBtoUART" from the `Tools/Port` menu.
 1. The nRF52832 processor has an outdated bootloader. Select the "Bootloader DFU for the nRF52832"
 from the `Tools/Programmer` menu.
 1. Upload the new bootloader by selecting `Tools/Burn Bootloader` and then wait for it to finish.
 1. Then select the "Arduino as ISP" programmer from the `Tools/Programmer` menu.
 1. Click on the "check mark" button to compile the sketch, and then on the "right arrow" button to
 upload it to your board.
 1. When the code is done uploading, click on the "magnifying glass" button in the upper right
 corner to bring up the Serial Monitor. You should see it output something like the following:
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

Your HSM prototype is now ready to receive connections from an HSM proxy running on a mobile device
or laptop computer.
