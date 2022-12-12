<img src="https://craterdog.com/images/CraterDog.png" width="50%">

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
 1. The top-level domains must already exist and be managed by _AWS Route 53_.
 1. A public hosted zone for each domain must exist in _AWS Route 53_.
 1. Certificates for each domain must exist in the _AWS Certificate Manager_
 (you will need to add the ARN for the certificate for each domain to the
 `templates/craterdog-websites.json` _CloudFormation_ template).
 1. The `craterdog-buckets-us-east-1` stack must exist in _AWS CloudFormation_.

### Creating the Crater Dog Technologies™ Websites
The following shows how to create the websites associated with Crater Dog
Technologies™:
```
$ cd aws-bali-nebula
$ ./scripts/create-websites

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Creating the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-websites-us-east-1/205e1010-6871-11ea-b1f7-0e36ce6a2c7c"
}

Done.
```

### Pushing Content to the Crater Dog Technologies™ Websites
Now use the _AWS Console_ to copy the ID for the newly created _CloudFront_
distribution.  Pass that ID into the script that pushes out the content as
follows:
```
$ cd aws-bali-nebula
$ ./scripts/push-content <ID>

Pushing out the latest style sheets to S3...
  styles/CraterDog.css
  ...

Pushing out the latest web pages to S3...
  Home.html
  ...

Pushing out the latest javascript to S3...
  ...

Pushing out the latest JPEG images to S3...
  docs/images/HorseheadNebula.jpg
  ...

Pushing out the latest PNG images to S3...
  docs/images/CraterDog.jpg
  ...

Pushing out the latest ICO images to S3...
  favicon.ico
  ...

Invalidating the CloudFront cache...
{
    "Location": "https://cloudfront.amazonaws.com/2019-03-26/distribution/E37KOEM9DSQC57/invalidation/IS8H546932QK",
    "Invalidation": {
        "Id": "IS8H546932QK",
        "Status": "InProgress",
        "CreateTime": "2020-03-19T23:31:42.845Z",
        "InvalidationBatch": {
            "Paths": {
                "Quantity": 41,
                "Items": [
                    "/styles/CraterDog.css",
                    ...
                ]
            },
            "CallerReference": "cli-1584660701-611161"
        }
    }
}
```

### Updating the Crater Dog Technologies™ Websites
When the configuration of one or more websites changes or a new website has
been added to the _AWS CloudFormation_ template, the corresponding stack needs
to be updated as follows:
```
$ cd aws-bali-nebula
$ ./scripts/update-websites

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Updating the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-websites-us-east-1/205e1010-6871-11ea-b1f7-0e36ce6a2c7c"
}

Done.
```

### Deleting the Crater Dog Technologies™ Websites
To delete the websites altogether run the following script:
```
$ cd aws-bali-nebula
$ ./scripts/delete-websites

Emptying the websites bucket...
Emptying the logs bucket...
Deleting the cloud formation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-websites-us-east-1/205e1010-6871-11ea-b1f7-0e36ce6a2c7c"
}

Done.

