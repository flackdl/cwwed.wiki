## Accessing data in CWWED's Amazon S3 account

During our development phase, it's necessary to share data between CWWED and the NSEM team.  Our Amazon S3 account will facilitate this.

### Install AWS command line tools

Install [awscli](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) via [pip](https://pip.pypa.io/en/stable/installing/).

    pip install awscli --upgrade

Configure credentials by creating the `nsem` profile in your `~/.aws/credentials` file.
    
    aws configure --profile nsem

You will be prompted for the `aws_secret_key_id` and `aws_secret_access_key` values which you should have received separately. 

You should now see something like:

    cat ~/.aws/credentials
    [nsem]
    aws_access_key_id=XXX
    aws_secret_access_key=XXX
    region=us-east-1

### Copy an entire directory to S3

Run the following command to copy all data in a directory to the `cwwed-shared/nsem/` *S3* storage bucket.

    aws s3 sync /YOUR/SOURCE/DIRECTORY s3://cwwed-shared/nsem/ --profile nsem

List files in S3 at a given path:

    aws s3 ls s3://cwwed-shared/nsem/ --profile nsem

### Copy a single file that's publicly accessible

Run the following example command to copy a single file `sandy_demo.html`:

    aws s3 cp --acl public-read sandy_demo.html s3://cwwed-shared/nsem/ --profile nsem

Then, you'd be able to access the file at https://s3.amazonaws.com/cwwed-shared/nsem/sandy_demo.html

*NOTE*: omit `--acl public-read` if you don't want the data publicly available.

### Downloading data from S3

To find exactly what you want, first list a specific directory.  For instance, list the Florence DHC data:

    aws s3 ls s3://cwwed-shared/nsem/DHC/Florence/ --profile nsem

Download an entire directory:

    aws s3 sync "s3://cwwed-shared/nsem/DHC/Florence/Mobile Mesonet" /YOUR/TARGET/DIRECTORY --profile nsem
