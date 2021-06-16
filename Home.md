<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Welcome
You have arrived at version 2 of the _Bali Nebula™_ project. This project puts in place a secure, robust
cloud-based operating system that creates a platform for next generation applications and services.

![Pyramid](docs/images/BaliPyramid.png)

The platform consists of the following layered packages:
 * [Component Framework](https://github.com/craterdog-bali/js-bali-component-framework/wiki) - a NodeJs based
   framework of elements, collections and utilities that provide a consistent set of abstractions making the
   development of NodeJS tools and services easy and robust
 * [Digital Notary](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) - a NodeJs based library
   that allows applications and services to digitally notarize (sign) documents that are formatted using
   [Bali Document Notation™ (BDN)](https://github.com/craterdog-bali/js-bali-component-framework/wiki/Document-Notation)
 * [Document Repository](https://github.com/craterdog-bali/js-bali-document-repository/wiki) - a NodeJs based
   service that manages notarized documents that are stored in the cloud
 * [Type Compiler](https://github.com/craterdog-bali/js-bali-type-compiler/wiki) - a NodeJs based library that
   compiles notarized type documents containing Bali procedures into bytecode that can run on the
   [Bali Virtual Machine™](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki)
 * [Virtual Machine](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki) - a NodeJs based virtual
   machine that handles messages that are sent to notarized documents that are instances of types that have
   been compiled using the [Bali Type Compiler™](https://github.com/craterdog-bali/js-bali-type-compiler/wiki)
 * [Nebula Services](https://github.com/craterdog-bali/js-bali-nebula-services/wiki) - AWS Lambda based services
   that implement the Bali Nebula™ including account management, the document management, and message and
   event processing

### Architecture
The major packages that make up the platform are integrated using the following high-level architecture.

![Architecture](docs/images/BaliArchitecture.png)
Client applications and services use the [Bali Nebula API™](https://github.com/craterdog-bali/js-bali-nebula-api/wiki)
package to interact with the Bali Nebula™ residing in the cloud.  The API wraps a local instance of the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) which uses a local
_hardware security module_ ([HSM](https://github.com/craterdog-bali/js-bali-hsm-proxy/wiki)) that manages the private notary key in tamper-proof hardware.  Each request
from the local application or service to the Bali Nebula™ is digitally notarized using the local
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki).  The request is then
sent to an AWS Lambda function that implements the [Bali Nebula Service™](https://github.com/craterdog-bali/js-bali-nebula-service/wiki)
in the cloud.  The service uses its own local [Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki)
to validate the notary seal on the request prior to handling the request.  The request may access the
[Bali Document Repository™](https://github.com/craterdog-bali/js-bali-document-repository/wiki)
or [Bali Virtual Machine™](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki) or both during
the request handling.  In addition, the handling of the request may generate new messages to other notarized
documents which get placed in a message bucket for processing.

