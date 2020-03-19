<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Detailed Flows
The [ArmorD™ protocol](ArmorD-Protocol) was designed to appear to run synchronously even though the
underlying bluetooth protocol that it uses to receive requests is an asynchronous protocol.  To
achieve this ArmorD™ maintains a [global state](State-Machine).  If the mobile device
sends a second request without waiting for the result of the first request, an error will occur.
This is not the most efficient way to design the protocol but it makes it simpler and is sufficient
for a prototype.

#### Synchronous Client Flow
A client program running on a laptop, for instance, would likely be synchronous in nature.  It
would have a sequence flow similar to the following UML diagram.
![Synchronous Flow](docs/images/SynchronousFlow.png)
#### Asynchronous Client Flow
A client program running on a mobile device or a browser, on the other hand, would be asynchronous
in nature.  It would have a different sequence flow similar to the following UML diagram.
![Synchronous Flow](docs/images/AsynchronousFlow.png)
