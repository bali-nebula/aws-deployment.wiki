<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Account Management
The account management use cases allow a trusted client to manage their Bali Nebula™ account containing monetary tokens purchased from a digital banker.  These tokens are used to pay for processing time in the Bali Nebula™ but also may be used to purchase products and services from other trusted clients in a fraud-proof manner.
 * [Open Account](docs/images/Open%20Account.png)
 * [Purchase Tokens](docs/images/Purchase%20Tokens.png)
 * [Sell Tokens](docs/images/Sell%20Tokens.png)
 * [Update Account](docs/images/Update%20Account.png)
 * [Transfer Tokens](docs/images/Transfer%20Tokens.png)
 * [Close Account](docs/images/Close%20Account.png)

### Document Management
The document management use cases allow a trusted client to maintain notarized documents using the document repository located in the Bali Nebula™.  Documents are versioned and may be in a draft or committed state.  Once committed that version of the document cannot be modified or deleted.
 * [Create Draft](docs/images/Create%20Draft.png)
 * [Save Draft](docs/images/Save%20Draft.png)
 * [Discard Draft](docs/images/Discard%20Draft.png)
 * [Commit Document](docs/images/Commit%20Document.png)
 * [Retrieve Document](docs/images/Retrieve%20Document.png)
 * [Checkout Document](docs/images/Checkout%20Document.png)

### Message Management
The message management use cases allow a trusted client or other process managed by the Bali Nebula™ to post messages to other clients or processes, and to publish events of interest to any potentially interested party.  When a message is removed from a message queue, a lease time for that message is set.  If the message has not been accepted or rejected before the lease expires, the message is placed back onto the queue for processing by another process.
 * [Publish Event](docs/images/Publish%20Event.png)
 * [Post Message](docs/images/Post%20Message.png)
 * [Retrieve Message](docs/images/Retrieve%20Message.png)
 * [Accept Message](docs/images/Accept%20Message.png)
 * [Reject Message](docs/images/Reject%20Message.png)
 * [Expire Lease](docs/images/Expire%20Lease.png)

### Process Management
The process management use cases cover how the Bali Nebula™ reacts when a new event or message is placed into a queue.  For an event, all interested parties are notified by a separate message being sent to each party.  For a message, if the target of the message is a notarized document then the method of dealing with the message is defined in the type document for the target document.
 * [Process Event](docs/images/Process%20Event.png)
 * [Process Message](docs/images/Process%20Message.png)
