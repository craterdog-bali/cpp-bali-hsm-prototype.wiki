<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Binary Protocol
ArmorD™ implements a binary request protocol that runs on top of the bluetooth low energy (BLE)
transport protocol.  The binary protocol supports a small set of request types.  Each request has
the following form:
```
[ T ][ N ][  s1  ][     arg 1     ][  s2  ][     arg 2     ]...[  sN  ][     arg N     ]
```

The byte fields are as follows:
 * **T**: request type (1 byte)
 * **N**: the number of arguments (1 byte)
 * **s1**: the size of first argument (2 bytes)
 * **arg 1**: the first argument (s1 bytes)
 * **s2**: the size of second argument (2 bytes)
 * **arg 2**: the second argument (s2 bytes)
 * **⋮**
 * **sN**: the size of Nth argument (2 bytes)
 * **arg N**: the Nth argument (sN bytes)

#### Additional Blocks
A request can consist of a maximum of 10,000 bytes.  The first two bytes make up the _header_ which
defines the type of request and how many arguments are included with it.  The rest of the bytes
define the _arguments_ that are passed with the request.

If the total size `S` of the request exceeds 512 bytes, the request must be broken up into an
additional `K` 512 byte blocks that are each sent separately before sending the actual request
block:
```
[0][K][((S - 2) modulo 510) + 2 bytes]
[0][J][510 bytes]
[0][I][510 bytes]
  ⋮
[0][2][510 bytes]
[0][1][510 bytes]
[T][N][510 bytes]
```

Each additional block has a request type of `0` with the second byte in the header being the block
number.  The blocks are sent in **reverse** order, the last part of the total request is sent first
and the first part of the total request is sent last.  The request is then assembled in order by
ArmorD™:
```
[request][block 1][block 2]...[block I][block J][block K]
```

The reasoning behind this ordering is that ArmorD™ need not care about the content of the additional
blocks until the request itself has been received.

#### Generate Keys
This request type tells ArmorD™ to generate a new public-private key pair.  It is only valid if no
keys yet exist and it returns the new public key.  The request has the form:
```
[0x01][0x01][0x0020][32 bytes]
```
 * **Request Type**: `0x01`
 * **Number of Arguments**: `0x01`
 * **Size of Argument 1**: `0x0020` (2 bytes)
 * **Argument 1**: `[a new random secret key of 32 bytes]`

The response from this request type has one of the following forms:
 * **Successful**:`[the new public key of 32 bytes]`
 * **Failed**:`0xFF`

#### Rotate Keys
This request type tells ArmorD™ to save a copy of the existing public-private key pair and then
generate a new public-private key pair.  It is only valid exactly one public-private key pair exists
and it returns the new public key.  The request has the form:
```
[0x02][0x02][0x0020][32 bytes][0x0020][32 bytes]
```
 * **Request Type**: `0x02`
 * **Number of Arguments**: `0x02`
 * **Size of Argument 1**: `0x0020` (2 bytes)
 * **Argument 1**: `[the existing secret key of 32 bytes]`
 * **Size of Argument 2**: `0x0020` (2 bytes)
 * **Argument 2**: `[a new random secret key of 32 bytes]`

The response from this request type has one of the following forms:
 * **Successful**:`[the new public key of 32 bytes]`
 * **Failed**:`0xFF`

#### Erase Keys
This request type tells ArmorD™ to erase from its memory all public-private key pairs.  It is valid
when the board is in any state.  The request has the form:
```
[0x03][0x00]
```
 * **Request Type**: `0x03`
 * **Number of Arguments**: `0x00`

The response from this request type has one of the following forms:
 * **Successful**:`0x00` (`false`) or `0x01` (`true`)
 * **Failed**:`0xFF`

#### Digest Bytes
This request type tells ArmorD™ to generate a SHA512 digest of a byte array.  It is not valid when
two public-private key pairs exist, and it returns the digest.  The request has the form:
```
[0x04][0x01][0xnnnn][N bytes]
```
 * **Request Type**: `0x04`
 * **Number of Arguments**: `0x01`
 * **Size of Argument 1**: `0xnnnn` (2 bytes)
 * **Argument 1**: `[a byte array of N bytes]`

The response from this request type has one of the following forms:
 * **Successful**:`[the digest of 64 bytes]`
 * **Failed**:`0xFF`

#### Sign Bytes
This request type tells ArmorD™ to digitally sign a byte array using the current, or if one
exists, previous private key.  It is only valid when at least one public-private key pair exists,
and it returns the digital signature.  The request has the form:
```
[0x05][0x02][0x0020][32 bytes][0xnnnn][N bytes]
```
 * **Request Type**: `0x05`
 * **Number of Arguments**: `0x02`
 * **Size of Argument 1**: `0x0020` (2 bytes)
 * **Argument 1**: `[the previous or current secret key of 32 bytes]`
 * **Size of Argument 2**: `0xnnnn` (2 bytes)
 * **Argument 2**: `[a byte array of N bytes]`

The response from this request type has one of the following forms:
 * **Successful**:`[the digital signature of 64 bytes]`
 * **Failed**:`0xFF`

#### Valid Signature?
This request type tells ArmorD™ to determine whether or not a digital signature and a byte array
can be validated using a public key.  It is not valid when two public-private key pairs exist.  The
request has the form:
```
[0x06][0x03][0x0020][32 bytes][0x0040][64 bytes][0xnnnn][N bytes]
```
 * **Request Type**: `0x06`
 * **Number of Arguments**: `0x03`
 * **Size of Argument 3**: `0x0020` (2 bytes)
 * **Argument 1**: `[a public key of 32 bytes]`
 * **Size of Argument 2**: `0x0040` (2 bytes)
 * **Argument 2**: `[a digital signature of 64 bytes]`
 * **Size of Argument 1**: `0xnnnn` (2 bytes)
 * **Argument 3**: `[a byte array of N bytes]`

The response from this request type has one of the following forms:
 * **Successful**:`0x00` (`false`) or `0x01` (`true`)
 * **Failed**:`0xFF`
