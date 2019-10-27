![Logo](docs/images/CraterDogLogo.png)

### Welcome
You have arrived at the _Bali Nebula™_ hardware security module (HSM) prototype project. This
project provides experimental software that can be uploaded to an
[Adafruit BLE nRF52 Feather Board](https://www.adafruit.com/product/3406). The code implements
the peripheral side of the security protocol defined in the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary) project.
Specifically, it can be used with the
[HSM proxy module](https://github.com/craterdog-bali/js-bali-digital-notary/blob/master/src/v1/HSM.js)
running on nodeJS.

The HSM provides a [patented](https://drive.google.com/file/d/10BSo-pTP0SoFiKVQawyTkBsPfAf6GxEK/view)
way to protect a private key that can be used by a mobile device to digitally notarize (sign)
any document. This allows the user of the mobile device to safely perform a multitude of sensitive
tasks including:
 * _Automatically unlocking their mobile device or laptop_
 * _Logging the user into a web site without the use of a password or two factor authentication_
 * _Authorizing a business transaction with a merchant either at a brick and mortar store or online_
 * _Signing a legal contract in a way that cannot be forged or tampered with_

What makes this HSM special is the fact that neither the HSM nor the mobile device maintains the
private key, so if either one of them is lost or stolen, the private key cannot be compromised.
This technology is the property of Crater Dog Technologies™ and is protected by the patent
mentioned above. If you are interested in experimenting with, or licensing the technology, contact
us at [craterdog@gmail.com](mailto:craterdog@gmail.com)

### Cryptographic Operations
The HSM provides the following simple low level cryptographic operations:
 * **generateKeys** - generates a new public-private key pair and returns the public key
 * **rotateKeys** - replaces the existing public-private key pair with a new one and returns the new public key
 * **eraseKeys** - erases any existing key pair
 * **digestBytes** - returns a SHA512 digital digest for a specified array of bytes
 * **signBytes** - uses the private key to generate a digital signature for a specified array of bytes and returns the signature
 * **validSignature?** - checks to see whether or not a specified array of bytes and a digital signature of those bytes was generated using the private key associated with a specified public key

### In Summary
The Bali Component Framework™ is a bit like [JSON](https://www.json.org/) on steroids. It supports
a much richer set of primitive elements and collection classes (20 types in all) compared with
JSON's five total types. And just as JavaScript extends JSON to support functions, the Bali
Component Framework™ provides a rich set of procedural constructs that make managing the components
in the cloud simple and secure.

To dive in deeper on the parts of the framework that interest you most, click on links listed in
the side bar in the upper right corner [↗️](#Welcome) of this page.
