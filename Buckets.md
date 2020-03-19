<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

_**WARNING**_
_The CloudFormation templates and scripts defined in this project are specific to the Crater Dog Technologies™
implementation of the Bali Nebula™. **They are posted for documentation purposes only.**  They require the AWS
access permissions assigned to Crater Dog Technologies™ and will not work for other AWS accounts._

### Creating the S3 Buckets Stack
The following shows how to create all of the S3 buckets that are needed in the AWS environment:
```
$ cd aws-bali-nebula
$ ./scripts/create-buckets

Creating the environment bucket...
{
    "Location": "/craterdog-aws-us-east-1"
}

Blocking public access to the environment bucket...

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Creating the cloudformation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-buckets-us-east-1/f76daa10-5fda-11ea-8990-12305fa4f4bd"
}

Done.
```

The first bucket `craterdog-aws-us-east-1` is created explicitly by the script to _boot strap_ the process.  It
is used to hold the latest CloudFormation templates and Lambda packages for subsequent CloudFormation stacks.
The rest of the buckets are then created by the `templates/s3-buckets.json` CloudFormation template.

Use the AWS console to watch the progress of the stack creation and its associated S3 buckets.  The
following S3 buckets should exist once the stack has been successfully created:
 * **craterdog-aws-us-east-1** - holds all CloudFormation templates and Lambda packages
 * **craterdog-logs-us-east-1** - where all AWS and service logs are stored
 * **craterdog-websites-us-east-1** - contains the content for the websites
 * **bali-nebula-names-us-east-1** - contains the named citations for the Bali Nebula™
 * **bali-nebula-drafts-us-east-1** - contains the draft documents for the Bali Nebula™
 * **bali-nebula-documents-us-east-1** - contains the committed documents for the Bali Nebula™
 * **bali-nebula-messages-us-east-1** - contains all messages being processed by the Bali Nebula™

### Emptying S3 Buckets
During testing, it is sometimes useful to be able to empty one or more buckets. Keep in mind, however, that
the Bali Nebula™ buckets are the source of record for all notarized documents, so emptying them once the
production environment is active would be a very bad idea. Nevertheless, to empty all of the Bali Nebula™
buckets, run the following script:
```
$ cd aws-bali-nebula
$ ./scripts/empty-buckets

Emptying the names bucket...
Emptying the drafts bucket...
Emptying the documents bucket...
Emptying the messages bucket...

```

Or, to empty a specific bucket, you should run the following script:
```
$ cd aws-bali-nebula
$ ./scripts/empty-bucket <bucket-name>

```

### Updating the S3 Buckets Stack
If configuration changes are needed for the current buckets, or if additional buckets need to be created, the
`templates/s3-buckets.json` template can be modified and then the `scripts/update-buckets` script can be run as
follows:
```
$ cd aws-bali-nebula
$ ./scripts/update-buckets

Pushing the latest version of the template out to S3...
{
    "ETag": "\"c21243f6ff7dcff506b95da547fba2ca\""
}

Updating the cloudformation stack...
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-buckets-us-east-1/f76daa10-5fda-11ea-8990-12305fa4f4bd"
}

Done.
```

### Deleting Unused S3 Buckets
If a bucket is no longer needed, removing it from the CloudFormation template won't actually cause it to be
deleted. You will also need to run the following script:
```
$ cd aws-bali-nebula
$ ./scripts/delete-bucket <bucket-name>

```

### Deleting the S3 Buckets Stack
If you need to start over from scratch, you will need to delete the CloudFormation stack that was used to
construct the S3 Buckets. _Note, the buckets stack should only be deleted after all other stacks have been
deleted._ Unfortunately, the buckets stack cannot be deleted unless the buckets themselves are empty or gone.
Fortunately, we have a script that handles this:
```
Deleting the environment bucket..."
Deleting the logs bucket..."
Deleting the websites bucket..."
Deleting the names bucket..."
Deleting the drafts bucket..."
Deleting the documents bucket..."
Deleting the messages bucket..."
Deleting the cloud formation stacks..."
{
    "StackId": "arn:aws:cloudformation:us-east-1:821699068808:stack/craterdog-buckets-us-east-1/f76daa10-5fda-11ea-8990-12305fa4f4bd"
}
Done."
```

