<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Hacking Challenge
We at [Crater Dog Technologies™](https://craterdog.com) want to show that the
[Wearable Identity System™](https://craterdog.com/Identity.html) approach is secure, robust and
un-hackable.  So we have setup a **$1,000.00 bounty** associated with this project.  Your challenge
is to be the **first** to extract the private key from a prototype ArmorD™ device and deliver it to
us at [craterdog@gmail.com](mailto:craterdog@gmail.com). In addition, a future consulting assignment
is possible if we like your penetration plan even if you are not successful in extracting the private key.
For an overview of the prototype project click [here](Home).

Since the ArmorD™ device is only a **prototype** instead of a hardened
[hardware security module](https://en.wikipedia.org/wiki/Hardware_security_module)
(HSM) there are specific rules you must follow while attempting this hack.

### Rules
The following rules must be strictly followed in order to qualify for the bounty payment:
1. Notify us in advance at [craterdog@gmail.com](mailto:craterdog@gmail.com) that you plan to
attempt the hack.
1. Obtain an [Adafruit BLE nRF52 feather board](https://www.adafruit.com/product/3406) either by
ordering one yourself or, if you are in the Denver/Boulder (Colorado) area, we can provide you with
a loaner which must be returned after the attempt.  _The bounty is only valid if the hack occurs
against this particular device._
1. If you obtained your own device, you must install the latest version of the C++ code from this
project using the [Arduino IDE](https://www.arduino.cc/en/main/software).  _You may not make any
modifications to the code before installing it._
1. Once you have successfully discovered the private key, notified us of the discovery, and we have
verified that it matches its corresponding public key, you must demonstrate for us in a repeatable
manner how you were able to obtain it.
1. Since the ArmorD™ device is only a prototype and not a hardened HSM, the following attack
vectors not allowed:
   * monitoring the voltages of any pins or traces on the device
   * heating or cooling the device prior to or during testing
   * damaging the device in any way
1. Note: EMF monitoring **is allowed** even though a hardened device would shield its internal
radiation from the outside.  We are curious if the software cryptography libraries we use are
vulnerable to that type of attack.

### Resources
The following resources should be useful in setting up your attack.

#### Documentation
In addition to all the security related documentation and tools available on the Internet the
following links point to useful pages within the Crater Dog Technologies™ website and GitHub
repositories:
 * [Wearable Identity System™](https://www.craterdog.com/identity.html)
 * [Detailed Overview](https://github.com/craterdog-bali/cpp-bali-hsm-prototype/wiki/docs/presos/WearableIdentitySystem-Details.pdf)
 * [ArmorD™ Source Code](https://github.com/craterdog-bali/cpp-bali-hsm-prototype/blob/master/HSMProto)
 * [HSM Source Code](https://github.com/craterdog-bali/cpp-bali-hsm-prototype/tree/master/libraries/HSM)
 * [Arduino Cryptography Library](https://rweather.github.io/arduinolibs/crypto.html)
 * [Elliptic Curve 25519](https://rweather.github.io/arduinolibs/classEd25519.html)
 * [US Patent 9,853,813](https://patents.google.com/patent/US9853813B2)
 * [US Patent 10,439,811](https://patents.google.com/patent/US10439811B2)

#### Test Clients
There are a few test clients that can be used to make requests on the ArmorD™ device, or can be
used as a template to write your own.
 * [a NodeJS based unit test](https://github.com/craterdog-bali/js-bali-hsm-proxy/blob/master/test/TestHSMProxy.js)
 * [a NodeJS based CLI](https://github.com/craterdog-bali/js-bali-hsm-proxy/blob/master/cli.js)

#### Additional Questions
We want to help make you successful in your hacking attempt.  For any additional questions or
comments, don't hesitate to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com).
