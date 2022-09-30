<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Account Management
The account management use cases allow a trusted person to manage their Bali
Nebula™ account containing monetary tokens purchased from a digital banker.
These tokens are used to pay for processing time in the Bali Nebula™ but also
may be used to purchase products and services from other trusted people in a
fraud-proof manner.
 * [Open Account](docs/images/OpenAccount.png)
 * [Purchase Tokens](docs/images/PurchaseTokens.png)
 * [Sell Tokens](docs/images/SellTokens.png)
 * [Update Account](docs/images/UpdateAccount.png)
 * [Transfer Tokens](docs/images/TransferTokens.png)
 * [Close Account](docs/images/CloseAccount.png)

### Document Management
The document management use cases allow a trusted person to maintain notarized
documents using the document repository located in the Bali Nebula™.  Documents
are versioned and may be in a draft or committed state.  Once committed that
version of the document cannot be modified or deleted.
 * [Create Draft](docs/images/CreateDraft.png)
 * [Save Draft](docs/images/SaveDraft.png)
 * [Discard Draft](docs/images/DiscardDraft.png)
 * [Commit Document](docs/images/CommitDocument.png)
 * [Retrieve Document](docs/images/RetrieveDocument.png)
 * [Checkout Document](docs/images/CheckoutDocument.png)

### Message Management
The message management use cases allow a trusted person or other process managed
by the Bali Nebula™ to post messages to other people or processes, and to
publish events of interest to any potentially interested party.  When a message
is removed from a message bag, a lease time for that message is set.  If the
message has not been accepted or rejected before the lease expires, the message
is placed back onto the bag for processing by another process.
 * [Publish Event](docs/images/PublishEvent.png)
 * [Post Message](docs/images/PostMessage.png)
 * [Retrieve Message](docs/images/RetrieveMessage.png)
 * [Accept Message](docs/images/AcceptMessage.png)
 * [Reject Message](docs/images/RejectMessage.png)
 * [Expire Lease](docs/images/ExpireLease.png)

### Process Management
The process management use cases cover how the Bali Nebula™ reacts when a new
event or message is placed into a bag.  For an event, all interested parties are
notified by a separate message being sent to each party.  For a message, if the
target of the message is a notarized document then the method of dealing with
the message is defined in the type document for the target document.
 * [Process Event](docs/images/ProcessEvent.png)
 * [Process Message](docs/images/ProcessMessage.png)
