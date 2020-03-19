<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _Proprietary Technology_
_The technology and source code in this project are for reference purposes only.  They are protected
by US Patents 9,853,813 and 10,439,811 with additional patents pending.  Any use of this technology
or source code without a license from Crater Dog Technologies™ will be deemed an infringement of one or
more patents.  Crater Dog Technologies™ retains full ownership of this proprietary technology.  If
you are interested in experimenting with, or licensing the technology, please contact us at
[craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Example Applications
There are many possible applications of the Crater Dog Technologies™
[Wearable Identity System™](https://craterdog.com/Identity.html).  Here are a few of the more
interesting ones:
 * [Automatically Unlock a Mobile Device or Laptop Computer](#Automatically-Unlock-a-Mobile-Device-or-Laptop-Computer)
 * [Automatically Unlock a Door](#Automatically-Unlock-a-Door)
 * [Log a Browser into a Website](#Log-a-Browser-into-a-Website)
 * [Execute a Financial Transaction with a Bank](#Execute-a-Financial-Transaction-with-a-Bank)
 * [Pay a Merchant at a Brick and Mortar Store](#Pay-a-Merchant-at-a-Brick-and-Mortar-Store)
 * [Notarize a Legal Document](#Notarize-a-Legal-Document)

#### Automatically Unlock a Mobile Device or Laptop Computer
Most people today rely on passwords, PINs, and/or
[multi-factor authentication](https://en.wikipedia.org/wiki/Multi-factor_authentication)
(aka MFA) techniques to unlock their various devices.  This approach is both time consuming and
error prone.  The passwords and PINs are easily stolen and even biometric MFA techniques like
fingerprint recognition may be [spoofed](https://srlabs.de/bites/spoofing-fingerprints/).  Using
ArmorD™ in the wearable part of the Crater Dog Technologies™ Wearable Identity System™ makes
existing authentication mechanisms obsolete:
 1. The user wakes up their mobile device or laptop computer by pressing a button or opening it.
 1. The device's operating system sends a digital signing request to the wearable device including
a login request to be signed and the mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the login request using the private key and then throws
away the private key.
 1. The wearable device returns the signed login request to the operating system of the mobile
device or laptop.
 1. The operating system downloads, from the cloud, the public certificate associated with
the wearable device and uses it to validate the digital signature on the returned login request.
 1. If the signature is valid, and the user is authorized to have access to the device, the
operating system unlocks the device.

 Notice that the user did not have to do anything to authenticate herself, it all happened
 automatically.

#### Automatically Unlock a Door
Traditional keys are quickly becoming a thing of the past.  Smart locks with electronic cards or
fobs are replacing them.  But if someone steals your electronic card or fob, they can use it as if
they were you.  The Wearable Identity System™ eliminates this problem by requiring both your mobile
device and a wearable device containing ArmorD™:
 1. The user walks up to the door to their home, car or office.
 1. Their mobile device senses the smart lock on the door and generates an access request containing
the user's identity.
 1. The mobile device then sends a digital signing request to the wearable device including
the access request to be signed and the mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the access request using the private key and then throws
away the private key.
 1. The wearable device returns the signed access request to the mobile device.
 1. The mobile device sends the signed access request to the smart lock.
 1. The smart lock downloads, from the cloud, the public certificate associated with the
user's identity and uses it to validate the digital signature on the signed access request.
 1. If the signature is valid, and the user is authorized to have access to the door, the smart lock
unlocks the door.

 Again, the user did not have to do anything to authenticate herself, it all happened automatically.

#### Log a Browser into a Website
Passwords and [multi-factor authentication](https://en.wikipedia.org/wiki/Multi-factor_authentication)
(aka MFA) are still used extensively to log a user into a website from their browser.  But passwords
and MFA devices are tedious to use and easily stolen.  Once again, the Wearable Identity System™
comes to the rescue by allowing automatic login of a browser to secure websites that are integrated
with the public certificates that are published in the cloud:
 1. The user points their browser at a secure website.
 1. Their browser generates a login request containing the user's identity.
 1. The browser then sends a digital signing request to the wearable device including
the login request to be signed and the browser's mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the login request using the private key and then throws
away the private key.
 1. The wearable device returns the signed login request to the browser.
 1. The browser sends the signed login request to the secure website.
 1. The secure website downloads, from the cloud, the public certificate associated with the
user's identity and uses it to validate the digital signature on the signed login request.
 1. If the signature is valid, and the user is authorized to have login to the website, the website
returns a valid session cookie and the user is now logged in.

 By now you are sensing a pattern, the user did not have to do anything to authenticate herself, it
 all happened automatically.

#### Execute a Financial Transaction with a Bank
Most banks now support on-line banking via their website and many also provide a mobile application
to do the same.  In either case, a user must authenticate herself prior to doing the on-line
banking.  One problem with this is if the user forgets to logout afterwards, someone else can access
their bank accounts.  A better solution is to require that each on-line transaction contain
information that allows the bank to authenticate the user prior to performing the transaction.  The
Wearable Identity System™ makes this possible:
 1. The user opens the banking application on their mobile device.
 1. The application displays the different transaction types that are possible.
 1. The user decides to transfer money from one account to another account.
 1. The mobile device then sends a digital signing request to the wearable device including the
bank transaction to be signed and the mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the bank transaction using the private key and then throws
away the private key.
 1. The wearable device returns the signed bank transaction to the mobile device.
 1. The application running on the mobile device sends the signed bank transaction to the bank.
 1. The bank downloads, from the cloud, the public certificate associated with the user's
account and uses it to validate the digital signature on the signed bank transaction.
 1. If the signature is valid, the bank performs the account transfer.

Notice that with this approach, the user never needs to login to the banking application.  Each
interaction between the application and the bank has its own digitally signed authentication built
in.

#### Pay a Merchant at a Brick and Mortar Store
Mobile payment applications like PayPal™ and ApplePay™ are beginning to gain traction.  But they
authenticate the consumer using the same old password and MFA mechanisms that have been shown to be
vulnerable to attack.  These applications also depend on traditional payment instruments like credit
and debit cards.  What if you could generate an unforgeable financial transaction with a merchant in
a way that allowed the merchant to validate the transaction without any risk of fraud? The Wearable
Identity System™ allows for just such thing:
 1. The consumer touches their mobile device to the merchant's terminal when they are ready to pay
for a product or service.
 1. The merchant's terminal sends the mobile device the bill in the form of a financial transaction.
 1. The consumer reviews and approves the transaction by pressing the "Pay" button on the mobile
device.
 1. The mobile device then sends a digital signing request to the wearable device including the
financial transaction to be signed and the mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the financial transaction using the private key and then
throws away the private key.
 1. The wearable device returns the signed financial transaction to the mobile device.
 1. The mobile device sends the signed financial transaction back to the merchant's terminal.
 1. The merchant's terminal downloads, from the cloud, the public certificate associated with
the consumer's identity and uses it to validate the digital signature on the signed financial
transaction.
 1. If the signature is valid, the merchant's terminal displays a "Transaction Complete" message and
the consumer receives her product or service.

#### Notarize a Legal Document
We occasionally need to have legal documents notarized before a Public Notary. This is time
consuming and won't actually guarantee that the notarized document can't be changed in some subtle
way **after** it was notarized.  The Wearable Identity System™ is the perfect digital replacement
for this outdated practice:
 1. An attorney sends a client an electronic version of a legal document to be notarized.
 1. After reviewing the document on her mobile device, the client presses the "Notarize" button to
initiate the notarization process.
 1. The mobile device then sends a digital signing request to the wearable device including the
legal document to be signed and the mobile key.
 1. The wearable device reconstructs the private key using the mobile key and its own wearable key.
 1. The wearable device digitally signs the legal document using the private key and then throws
away the private key.
 1. The wearable device returns the signed legal document to the mobile device.
 1. The mobile device sends the signed legal document back to the attorney.
 1. The attorney downloads, from the cloud, the public certificate associated with
the client and uses it to validate the digital signature on the signed legal document.
 1. If the signature is valid, the attorney (and anyone else at a later date) considers the
legal document to have been properly notarized by the client.

Unlike a traditional notarized document, if anything changes in either the legal document or the
digital signature, the signature will no longer match the document.  It truly represents a frozen
version of the legal document with proof that only the client could have approved it.
