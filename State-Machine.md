<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### State Machine
ArmorD™ defines a simple state machine consisting of the three possible state in which it may be at
any given time as well as the transitions between states caused by each type of request.

![State Machine](docs/images/StateMachine.png)

#### States
The three states include the following:
 * _No Key Pairs_ - There are currently no key pairs stored on ArmorD™.
 * _One Key Pair_ - A key pair has been generated and is ready to use.
 * _Two Key Pairs_ - ArmorD™ is in the middle of rotating the current key pair.

#### Request Types
The six possible request types include the following:
 * _Generate Keys_ - Generate a new key pair and return the new public key.
 * _Rotate Keys_ - Save the existing key pair, generate a new pair and return the new public key.
 * _Erase Keys_ - Erase all key pairs from ArmorD™.
 * _Digest Bytes_ - Generate and return a SHA512 digest of an array of bytes.
 * _Sign Bytes_ - Digitally sign an array of bytes using the private key and return the digital
signature.
 * _Valid Signature?_ - Return whether or not a digital signature can be validated using a public
key.

#### Key Rotation
Special attention should be paid to the concept of rotating the key pairs.  Each key pair is good
for signing about 100 byte arrays before it has "leaked" enough information to make calculating
the private key a remote possibility.  So in general, it is best to rotate the keys about every
100 signing requests.  The process of rotating the keys takes several steps:
 1. Save the existing key pair.
 1. Generate a new key pair and return the new public key to the mobile device.
 1. The mobile device embeds the new public key in a public certificate that contains a citation
to the public certificate for the previous key pair.
 1. ArmorD™ digitally signs the new public certificate using the **previous** private key.
 1. The mobile device publishes the new public certificate to the cloud.
 1. ArmorD™ forgets the previous private key.

This process ensures that each public certificate can be validated using the previous public
certificate in the chain.  It adds some complexity by requiring a third state in the state
machine (Two Key Pairs), but is well worth the added security and auditablility.  The follow
sequence diagram shows this process.
![Sequence Diagram](docs/images/RotateKeys.png)
