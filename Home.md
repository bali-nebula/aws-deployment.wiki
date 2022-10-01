<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
This project deploys a secure, robust cloud-based operating system as a
platform for next generation, fraud-proof applications and services. The major
components that make up the platform are integrated within the _Amazon Web
Services_ (AWS) cloud using the following high-level architecture.

![Architecture](docs/images/Architecture.jpg)

The diagram shows how a Bali Nebula™ client application or service uses the
Nebula API to interact with the Bali Nebula™ service running in the AWS cloud.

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
and private keys.

#### Remote Repository
All draft documents and notarized documents are stored in a document repository
residing in the Bali Nebula™. The client application or service uses a Remote
Repository component that implements the Storage Interface to interact with the
document repository provided by the Nebula Service.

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

#### S3 Repository

#### Type Compiler

#### Virtual Machine
