<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
You have arrived at the Crater Dog Technologies™
[hardware security module](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM) prototype
project.  It is a working prototype of the **wearable** part of the Crater Dog Technologies™
[Wearable Identity System™](https://craterdog.com/Identity.html).  This project provides C++ code
that can be uploaded to an [Adafruit BLE nRF52 feather board](https://www.adafruit.com/product/3406)
to create the **prototype** hardware security module (code named "ArmorD™").  A hardened production
version of ArmorD™ could then be embedded in a wearable device like a ring, pendant or fob.

We are so confident that the technology behind the prototype is secure and unhackable that we have
offered a [bounty](Hacking-Challenge) to the first person that can prove that they were able to
extract the private key from the ArmorD™ prototype.

### Overview
[Public key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography) is used by
computer systems everywhere to ensure that they are "who" they claim to be and to keep the
communications with those systems confidential.  But the security of this approach depends on
preventing the private key from being stolen.  For systems that are running in a physically secure
environment like the cloud, this is no problem.  But what about mobile devices which may be lost or
stolen and with them their private keys?

ArmorD™ provides a [patented](https://patents.google.com/patent/US9853813) mechanism to protect a
private key in a way that permits a mobile device to digitally sign any reasonably sized byte
stream (<10K bytes).  This allows the user of an application running on the mobile device to safely
perform a multitude of security related tasks including:
 * _Automatically unlocking their mobile device or laptop computer_
 * _Logging the user into a website without the use of a password or two factor authentication_
 * _Authorizing a business transaction with a merchant either at a brick and mortar store or online_
 * _Signing a legal document in a way that cannot be forged or tampered with_

What makes this approach special is the fact that neither the ArmorD™ nor the mobile device
maintains the private key, so if either one of them is lost or stolen, the private key cannot be
compromised.  In fact, **the private key is never actually stored anywhere**.  And yet, the
**public** key is available to anyone and can be used to validate the digital signature that was
created using the private key.

### Cryptographic Operations
ArmorD™ provides the following simple low level cryptographic operations that can be used to
construct a multitude of higher level security applications:
 * _generateKeys_ - generates a new public-private key pair and returns the public key
 * _rotateKeys_ - replaces the existing public-private key pair with a new one and returns the
new public key
 * _eraseKeys_ - erases any existing key pair
 * _digestBytes_ - returns a SHA512 digital digest for a specified array of bytes
 * _signBytes_ - uses the private key to generate a digital signature for a specified array of
bytes and returns the signature
 * _validSignature?_ - checks to see whether or not a specified array of bytes and a digital
signature of those bytes was generated using the private key associated with a specified public
key

### In Summary
A user carrying ArmorD™ with them as a wearable device can use applications running on their mobile
device to perform many security related tasks without worrying about whether or not the private key
that is being used by the applications to digitally sign things is safe.  The private key does not
reside anywhere and therefore cannot be stolen or compromised.

To dive in deeper on the parts of the prototype that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
