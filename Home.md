<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
This project is used to manage the assets that are deployed in the _Amazon Web
Services_ (AWS) cloud, including the [https://craterdog.com](https://craterdog.com)
website and the _Bali Nebula™_. The Bali Nebula™ is a secure, robust, high-level
cloud-based operating system that acts as a platform for next generation,
fraud-proof applications and services. The major components that make up the
platform are integrated into AWS using the following high-level architecture.

![Architecture](https://raw.githubusercontent.com/wiki/bali-nebula/aws-deployment/docs/images/Architecture.jpg)

The diagram shows how a Bali Nebula™ client application or service uses the
Nebula API to interact with the Bali Nebula™ service running in the AWS cloud.

_Note: The craterdog.com website and the deployed Bali Nebula™ assets are owned
by Crater Dog Technologies™. As such, the scripts and AWS templates in this
project can really only be used for the craterdog AWS account. But the code is
open source so it may be cloned and modified to fit other project needs.
Feedback to [craterdog@gmail.com](mailto:craterdog@gmail.com) from anyone
attempting this would be greatly appreciated._

### Nebula API
The Nebula API is a language specific binding to the API used to access the
Bali Nebula™ service. Currently, the only language binding available is the
_Go_ language from Google. The Nebula API delegates the tasks of document
notarization, document storage, and type code compilation to the following
three different modules that plug into the API via well defined interfaces.

#### Digital Notary with HSM
A client application cannot in general be trusted since we do not have physical
control over the security of the client hardware. Mobile phones and laptops are
easily attacked and contain applications and programs downloaded from
_who-knows-where_.

To address this limitation, a cryptographic processing should be delegated to a
separate _hardware security module_ (HSM) that does not share any memory or
processing capabilities with the client hardware. Ideally, the HSM is a separate
device that is worn by the person using the client device and communicated with
via a secure, short range bluetooth protocol.

All document notarization is handled by a Digital Notary component that
implements the Notary Interface and uses an HSM via a Crypto Interface for all
private-public key generation and all cryptographic operations using the public
and private keys. A notarized document contains a notary seal which is a digital
signature of the rest of the document. The notary seal is generated using the
private notary key and cannot be forged. The notary seal can then be verified by
any one using the corresponding public notary certifcate.

#### Remote Repository
All draft documents and notarized documents are stored in a document repository
residing in the Bali Nebula™. The client application or service uses a Remote
Repository component that implements the Storage Interface to interact with the
actual document repository provided by the Nebula Service.

#### Type Compiler
And finally, documents may contain component types defined using Bali Document
Notation™ (BDN). These component types can be compiled using the Type Compiler
that implements the Compiler Interface. The client side compilation capability
is for convenience only since any processing done on the client hardware
cannot be trusted. All type documents will need to be recompiled by the same
Type Compiler residing in the Nebula Service before being stored in its
document repository.

### Nebula Service
The Nebula Service is implemented as an AWS Lambda Function residing behind an
AWS API Gateway Handler. This turns it into a secure, scalable web service
managed by the Amazon AWS cloud. The AWS Lambda Function is also implemented
using the _Go_ language from Google. The Nebula Service delegates the tasks of
document notarization, document storage, type code compilation, and virtual
processing to the following four different modules that plug into the service
via the same well defined interfaces used by the Nebula API.

Note that since the Nebula API and the Nebula Service are separated by an HTTPS
web service interface, and communicate by sending notarized documents encoded
using Bali Document Notation™ (BDN), each can be implemented in a different
programming language. In the future, there may be additional language bindings
for the Nebula API and its associated modules.

#### Digital Notary with SSM
Since the Nebula Service is running in a physically secure, controlled
environment, the cryptographic processing can be done by a _software security
module_ (SSM) instead of an HSM. The Digital Notary functionality itself is
the same as for the Nebula API.

#### S3 Repository
The actual location of the stored documents is in AWS S3 Buckets residing in the
Amazon cloud. The S3 Repository component plugs into the Nebula Service behind
the same Storage Interface used by the Nebula API. It then interacts with the
AWS S3 Buckets via the standard AWS API. Draft documents can be saved, updated
and deleted from the S3 Repository. Notarized documents are versioned and once
saved cannot be modified or deleted. The provide an irrefutable audit trail of
all activites occurring in the Bali Nebula™.

#### Type Compiler
The Type Compiler component that is plugged into the Nebula Service is the same
compiler used by the Nebula API. It is used to verify a compiled type document
before that document is stored in the document repository. The compiler
translates the procedures defined in a type document into the corresponding
machine instructions which are then assembled into bytecodes. Both the
compiled machine instructions and the assembled bytecodes are included in the
compiled type document.

#### Virtual Machine
The machine instructions and associated bytecodes within a type document can be
executed by an instance of the Bali Virtual Machine running as a component
plugged into the Nebula Service via a well defined Machine Interface. Since the
virtual machine is running in a physically secure, controlled environment, the
results of the processing can be trusted as correct.

### In Summary
The Bali Nebula™ provides a much higher level operating system running in the
Amazon AWS cloud. This allows people and organizations to capture information
and run procedures in a secure, fraud-proof way by defining notarized documents
using Bali Document Notation™ and executing the procedures defined in those
documents in a highly scalable, highly secure fashion in the Amazon AWS cloud.

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
