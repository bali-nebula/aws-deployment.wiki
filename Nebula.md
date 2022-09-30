<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

_**WARNING**_
_The CloudFormation templates and scripts defined in this project are specific
to the Crater Dog Technologies™ implementation of the Bali Nebula™. **They are
posted for documentation purposes only.**  They require the AWS access
permissions assigned to Crater Dog Technologies™ and will not work for other
AWS accounts._

### Prerequisites
The following AWS resources must already exist prior to setting up the websites:
 1. The top-level domain for `bali-nebula.net` must already exist and be managed
 by _AWS Route 53_.
 1. A public hosted zone for the domain must exist in _AWS Route 53_.
 1. A certificate for the domain must exist in the _AWS Certificate Manager_
 (you will need to add the ARN for the certificate to the
 `templates/bali-nebula.json` _CloudFormation_ template).
 1. The `craterdog-buckets-us-east-1` stack must exist in _AWS CloudFormation_.

### Pushing the Lambda Service Packages to AWS
The Bali Nebula™ services are implemented as AWS Lambda packages. They are
defined in the `go-bali-nebula-services` project and must be pushed to the
`craterdog-aws-us-east-1` bucket as follows:
```
$ git clone https://github.com/craterdog-bali/go-bali-nebula-services.git
Cloning into 'go-bali-nebula-services'...
remote: Enumerating objects: 203, done.
remote: Counting objects: 100% (203/203), done.
remote: Compressing objects: 100% (114/114), done.
remote: Total 2821 (delta 113), reused 146 (delta 62), pack-reused 2618
Receiving objects: 100% (2821/2821), 1.44 MiB | 2.93 MiB/s, done.
Resolving deltas: 100% (1967/1967), done.

$ cd go-bali-nebula-services

$ npm install
> node-gyp rebuild
  SOLINK_MODULE(target) Release/.node
  CXX(target) Release/obj.target/fse/fsevents.o
  SOLINK_MODULE(target) Release/fse.node
added 666 packages from 905 contributors and audited 4887 packages in 13.513s

$ grunt publish
Running "clean:build" (clean) task
  ...
Running "webpack" task
  ...
Running "exec:publish" (exec) task
  ...
Done.
```

### Creating the Bali Nebula™ Services
The following shows how to create the Bali Nebula™ services:
```
$ cd aws-bali-nebula
$ ./scripts/create-nebula

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Creating the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-bali-nebula-us-east-1/7563c210-5fdb-11ea-b57e-1230a5204572"
}

Done.
```

### Clearing the Bali Document Repository™
During testing it is sometimes necessary to remove all documents and messages
from the Bali Document Repository™.  _WARNING: This should never be done once
the Bali Nebula™ is in full production and legitimate documents are stored in
the repository._  Nevertheless, to empty the repository, run the following
script:
```
$ cd aws-bali-nebula
$ ./scripts/empty-repository

Emptying the names bucket...
Emptying the documents bucket...
Emptying the contracts bucket...
Emptying the messages bucket...

```

### Updating the Bali Nebula™ Services
When the configuration of one or more services changes or a new service has been
added to the _AWS CloudFormation_ template, the corresponding stack needs to be
updated as follows:
```
$ cd aws-bali-nebula
$ ./scripts/update-nebula

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Updating the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-bali-nebula-us-east-1/7563c210-5fdb-11ea-b57e-1230a5204572"
}

Done.
```

### Deleting the Bali Nebula™ Services
To delete the services altogether run the following script:
```
$ cd aws-bali-nebula
$ ./scripts/delete-nebula

Deleting the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-bali-nebula-us-east-1/7563c210-5fdb-11ea-b57e-1230a5204572"
}

Done.

