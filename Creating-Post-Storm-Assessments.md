## Overview
Use the [cwwed-cli](https://github.com/CWWED/cwwed/blob/master/scripts/cwwed-cli.py) utility for interacting with CWWED, including:
- creating a  Covered Data snapshot for a named storm
- listing Covered Data snapshots for a named storm
- downloading a Covered Data snapshot for a named storm
- uploading a Post Storm Assessment for a named storm
- listing all Post Storm Assessments
- uploading intermediate data for a named storm

See [flowchart](https://app.diagrams.net/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=CWWED%2FNSEM%20workflow#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1ppDEkcKhGVHfPLwRUYLljJCqrGtjFvnu%26export%3Ddownload).

## Requirements

* python3

#### Git clone this repository

Git clone:

    git clone https://github.com/CWWED/cwwed.git
    cd cwwed


*NOTE, you can alternatively download this repository as a zip*:

    curl -LO https://github.com/CWWED/cwwed/archive/master.zip
    unzip master.zip
    cd cwwed-master
     

#### Install dependencies

    pip install -r scripts/requirements.txt

## CWWED API Authentication

*NOTE*: Certain API resources require an API Token.  You must have already been given this API Token separately.

## AWS S3 Authentication

Any interaction with AWS S3 requires the `aws_access_key_id` and `aws_secret_access_key` values which should have been given to you separately.  The `cwwed-cli.py` script first tries using the "nsem" profile in a [credentials file](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html#configuring-credentials), then falls back to trying environment variables.

To use the credentials file, you would add something like the following to `~/.aws/credentials`:

    [nsem]
    aws_access_key_id=XXXX
    aws_secret_access_key=XXXX
    region=us-east-1

To use environment variables, you'd export the AWS variables before running the `cwwed-cli.py` script:

    export AWS_ACCESS_KEY_ID=XXXX AWS_SECRET_ACCESS_KEY=XXXX
    python scripts/cwwed-cli.py [...]

## Search Storms

Search for the storm you want to interact with and retrieve it's `id`.  For instance, search for hurricane *sandy*:
    
    python scripts/cwwed-cli.py named-storms search --name sandy

## Create Covered Data Snapshot

Create a snapshot of the covered data for a particular storm.  Use the storm's `id` as an argument in addition to the API token.  For example (let's say storm=1, token=abc123):

    python scripts/cwwed-cli.py covered-data-snapshots create --storm-id 1 --api-token abc123

This will return the snapshot `id` and bundle the covered data snapshot on the server which will take a few minutes. The email address associated with this account will be emailed when it is complete.

## Download Covered Data Snapshot

Once a snapshot has been created, you can download it by supplying the snapshot `id` (let's say snapshot id=2):

    python scripts/cwwed-cli.py covered-data-snapshots download --snapshot-id 2

This will download to your current directory but you can include `--output-dir` to specify something different:

    python scripts/cwwed-cli.py covered-data-snapshots download --snapshot-id 2 --output-dir /PATH/TO/DOWNLOAD/
    
## Create Post Storm Assessment

Create and upload a PSA by supplying the `body`, `file` and api token using the `cwwed-cli.py` utility.  This example uses the [samples/psa-create.json](https://github.com/CWWED/cwwed/blob/master/samples/psa-create.json) as the `body` for demonstration purposes which defines the PSA datasets.  The sample [psa.tgz](https://cwwed-archives.s3.amazonaws.com/NSEM/sandy-psa-demo.tgz) is also available for download.

#### body
```json
{
  "named_storm": 1,
  "path": "alpha/NSEM/upload/psa.tgz",
  "dates": [
    "2012-10-29T13:00:00",
    "2012-10-29T14:00:00"
  ],
  "manifest": {
    "datasets": [
      {
        "path": "water-demo-minimal.nc",
        "variables": [
          "water_level",
          "water_level_max",
          "wave_height"
        ],
        "structured": false,
        "topology_name": "element"
      }
      {
        "path": "wind-demo-minimal.nc",
        "variables": [
          "wind_speed",
          "wind_direction"
        ]
      }
    ]
  }
}
```

Field descriptions:
- *named_storm*: `id` of the named storm
- *path*:  S3 object path to the tar+gzipped psa file (must be `NSEM/upload` or `alpha/NSEM/upload`)
- *dates*: list of dates for time-series in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format
- *manifest*:
  - *datasets*: list of 
    - *path*: dataset path in archive
    - *variables*: list of variables included in dataset. You can find the list of all the valid variables at https://alpha.cwwed-staging.com/api/psa-options/
    - *structured*: whether the dataset is a structured grid or an unstructured / triangulated grid (defaults to `true`)
    - *topology_name*: name of triangulation variable (defaults to `element` if *structured* is `false`)

Create psa: 

    python scripts/cwwed-cli.py post-storm-assessments create --body samples/psa-create.json --file /PATH/TO/psa.tgz --api-token abc123

The email address associated with this account will be emailed when it is complete.  You'll also be notified if it's validated and processed successfully.

### Validation

When a new PSA is submitted, the following steps occur: 
- PSA is downloaded from S3 into CWWED and extracted
- PSA is validated against:
  - [CF Conventions](http://cfconventions.org/)
  - [UGrid Conventions](https://github.com/ugrid-conventions/ugrid-conventions)
  - Known ingest [variables](https://alpha.cwwed-staging.com/api/psa-options/)
  - Temporal range
- If validated, the PSA is automatically ingested in CWWED and will be visible on https://alpha.cwwed-staging.com/.  Emails will be sent out during each phase of the process (to the "nsem" user in CWWED).