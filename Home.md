<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
This project puts in place a secure, robust cloud-based operating system that
creates a platform for next generation applications and services. The major
packages that make up the platform are integrated using the following high-level
architecture.

![Architecture](docs/images/NebulaArchitecture.jpg)

Client applications and services use the
[Bali Nebula Service APIs](https://github.com/craterdog-bali/go-bali-nebula-services/wiki)
to interact with the Bali Nebula™ residing in the cloud.  These APIs wraps a
local instance of the
[Bali Digital Notary™](https://github.com/craterdog-bali/go-bali-digital-notary/wiki)
which uses a local _hardware security module_
([HSM](https://github.com/craterdog-bali/go-bali-hsm-proxy/wiki)) that manages
the private notary key in tamper-proof hardware.  Each request from the local
application or service to the Bali Nebula™ is digitally notarized using the
local [Bali Digital Notary™](https://github.com/craterdog-bali/go-bali-digital-notary/wiki).
The request is then sent to an AWS Lambda function that implements the
[Bali Nebula Service™](https://github.com/craterdog-bali/go-bali-nebula-services/wiki)
in the cloud.  The services uses their own local
[Bali Digital Notary™](https://github.com/craterdog-bali/go-bali-digital-notary/wiki)
to validate the notary seal on the request prior to handling the request.  The
request may access the
[Bali Document Repository™](https://github.com/craterdog-bali/go-bali-document-repository/wiki)
or [Bali Virtual Machine™](https://github.com/craterdog-bali/go-bali-virtual-machine/wiki)
or both during the request handling.  In addition, the handling of the request
may generate new messages to other notarized documents which get placed in a
message bag for processing.

