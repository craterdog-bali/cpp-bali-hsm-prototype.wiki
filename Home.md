![Logo](docs/images/CraterDogLogo.png)

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patent 9,853,813 and any use of either without a license from Crater Dog Technologies™ will
be deemed an infringement of the patent.  Crater Dog Technologies™ retains full ownership of this
proprietary technology.  If you are interested in experimenting with, or licensing the technology,
please contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
You have arrived at the Bali Nebula™ _hardware security module_ (HSM) prototype project.  It is a
working prototype of the **wearable** part of the Crater Dog Technologies™
[Wearable Identity System](https://craterdog.com/Identity.html).  This project provides a C++
implementation of a **prototype** hardware security module (HSM) that can be uploaded to an
[Adafruit BLE nRF52 Feather Board](https://www.adafruit.com/product/3406).  The HSM would be
embedded in a wearable device like a ring, pendant or fob.

### Overview
The HSM provides a [patented](https://patents.google.com/patent/US9853813) way to protect a private
key that can be used by a mobile device to digitally sign any byte stream. This allows the
user of applications running on the mobile device to safely perform a multitude of security
sensitive tasks including:
 * _Automatically unlocking their mobile device or laptop_
 * _Logging the user into a web site without the use of a password or two factor authentication_
 * _Authorizing a business transaction with a merchant either at a brick and mortar store or online_
 * _Signing a legal contract in a way that cannot be forged or tampered with_

What makes this HSM special is the fact that neither the HSM nor the mobile device maintains the
private key, so if either one of them is lost or stolen, the private key cannot be compromised.

### Cryptographic Operations
The HSM provides the following simple low level cryptographic operations that can be used to
construct a multitude of higher level security applications:
 * **generateKeys** - generates a new public-private key pair and returns the public key
 * **rotateKeys** - replaces the existing public-private key pair with a new one and returns the new
public key
 * **eraseKeys** - erases any existing key pair
 * **digestBytes** - returns a SHA512 digital digest for a specified array of bytes
 * **signBytes** - uses the private key to generate a digital signature for a specified array of
bytes and returns the signature
 * **validSignature?** - checks to see whether or not a specified array of bytes and a digital
 signature of those bytes was generated using the private key associated with a specified public key

### In Summary
A user carrying with them the HSM as a wearable device can use applications running on her mobile
device to perform many security related tasks without worrying about whether or not the private key
that is being used by the applications to digitally sign things is safe.  The private key does not
reside anywhere and therefore cannot be stolen.

To dive in deeper on the parts of the prototype that interest you most, click on links listed in
the side bar in the upper right corner [↗️](#Welcome) of this page.
