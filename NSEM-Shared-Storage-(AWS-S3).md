## Instructions for uploading data to CWWED using our Amazon S3 account

Install [awscli](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) via [pip](https://pip.pypa.io/en/stable/installing/).

    pip install awscli --upgrade

Create the `nsem` profile in your `~/.aws/credentials` file.  You may not have a `default` profile if you've never used the aws cli program before.  However, the `nsem` profile must be added.  You will have received the `aws_secret_key_id` and `aws_secret_access_key` separately.

    $ cat ~/.aws/credentials
    [default]
    aws_access_key_id=XXX
    aws_secret_access_key=XXX
    region=us-east-1

    [nsem]
    aws_access_key_id=XXX
    aws_secret_access_key=XXX
    region=us-east-1

Run the following command to copy data to the `cwwed-shared/nsem/` *S3* storage bucket.

    aws s3 sync /YOUR/SOURCE/DIRECTORY s3://cwwed-shared/nsem/ --profile nsem
