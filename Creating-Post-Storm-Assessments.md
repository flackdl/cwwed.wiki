## Overview
Use the [cwwed-cli](https://github.com/CWWED/cwwed/blob/master/scripts/cwwed-cli.py) utility for interacting with CWWED, including:
- creating a  Covered Data snapshot for a named storm
- listing Covered Data snapshots for a named storm
- downloading a Covered Data snapshot for a named storm
- uploading a Post Storm Assessment for a named storm
- listing all Post Storm Assessments
- uploading intermediate data for a named storm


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
    
    python scripts/cwwed-cli.py storm search sandy

## Create Covered Data Snapshot

Create a snapshot of the covered data for a particular storm.  Use the storm's `id` as an argument in addition to the API token.  For example (let's say storm=1, token=abc123):

    python scripts/cwwed-cli.py cd create 1 abc123

This will return the snapshot `id` and bundle the covered data snapshot on the server which will take a few minutes. The email address associated with this account will be emailed when it is complete.

## Download Covered Data Snapshot

Once a snapshot has been created, you can download it by supplying the snapshot `id` (let's say snapshot id=2):

    python scripts/cwwed-cli.py cd download 2

This will download to your current directory but you can include `--output-dir` to specify something different:

    python scripts/cwwed-cli.py cd download --output-dir /other/path/ 2
    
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
        "path": "sandy-wind-demo.nc",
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

Create psa: 

    python scripts/cwwed-cli.py psa create samples/psa-create.json /some/psa.tgz abc123

The email address associated with this account will be emailed when it is complete.  You'll also be notified if it's validated and processed successfully.

### Validation

When a new PSA is submitted, the following steps occur: 
- PSA is downloaded from S3 into CWWED and extracted
- PSA is validated against:
  - [CF Conventions](http://cfconventions.org/)
  - Known ingest variables
  - NaNs
  - Grids **TODO**
  - Temporal range
- If validated, the PSA is automatically ingested in CWWED and will be visible on https://alpha.cwwed-staging.com/.  Emails will be sent out during each phase of the process (to the "nsem" user in CWWED).


![alt text](data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" width="831px" height="831px" viewBox="-0.5 -0.5 831 831"><defs/><g><rect x="0" y="0" width="830" height="830" fill="#e3e3e3" stroke="#000000" pointer-events="all"/><path d="M 233.33 210 L 283.63 210" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 288.88 210 L 281.88 213.5 L 283.63 210 L 281.88 206.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="63.33" y="170" width="170" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 168px; height: 1px; padding-top: 210px; margin-left: 64px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">Download Covered Data Snapshot from CWWED (S3)</div></div></div></foreignObject><text x="148" y="214" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">Download Covered Data Snapsh...</text></switch></g><path d="M 440 210 L 493.63 210" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 498.88 210 L 491.88 213.5 L 493.63 210 L 491.88 206.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="290" y="170" width="150" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 148px; height: 1px; padding-top: 210px; margin-left: 291px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">NSEM creates<br />PSA output</div></div></div></foreignObject><text x="365" y="214" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">NSEM creates...</text></switch></g><path d="M 620 210 L 663.63 210" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 668.88 210 L 661.88 213.5 L 663.63 210 L 661.88 206.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="500" y="170" width="120" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 118px; height: 1px; padding-top: 210px; margin-left: 501px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">NSEM creates PSA entry in CWWED &amp; uploads PSA output to CWWED (S3)</div></div></div></foreignObject><text x="560" y="214" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">NSEM creates PSA ent...</text></switch></g><rect x="63.33" y="30" width="700" height="140" fill="none" stroke="none" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe flex-start; width: 692px; height: 1px; padding-top: 20px; margin-left: 68px;"><div style="box-sizing: border-box; font-size: 0; text-align: left; max-height: 150px; overflow: hidden; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; "><h1>Submitting a Post Storm Assessment (PSA)</h1><div>Using cwwed-cli.py:</div><p></p><ul><li>Download a Covered Data Snapshot for a particular storm</li><li>Run NSEM models and create a PSA</li><li>Upload PSA to CWWED (S3)</li><li>CWWED extracts, validates, ingests and publishes</li></ul><p></p></div></div></div></foreignObject><text x="68" y="32" fill="#000000" font-family="Helvetica" font-size="12px">Submitting a Post Storm Assessment (PSA)...</text></switch></g><path d="M 163.33 340 L 223.63 340" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 228.88 340 L 221.88 343.5 L 223.63 340 L 221.88 336.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><path d="M 113.33 390 L 113.33 423.63" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 113.33 428.88 L 109.83 421.88 L 113.33 423.63 L 116.83 421.88 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><path d="M 113.33 290 L 163.33 340 L 113.33 390 L 63.33 340 Z" fill="#ffffff" stroke="#000000" stroke-width="2" stroke-miterlimit="10" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 98px; height: 1px; padding-top: 340px; margin-left: 64px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">CWWED Validated<br />PSA?</div></div></div></foreignObject><text x="113" y="344" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">CWWED Validated...</text></switch></g><path d="M 730 250 L 730 270.06 L 113.29 270.06 L 113.32 283.63" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 113.33 288.88 L 109.82 281.89 L 113.32 283.63 L 116.82 281.88 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="670" y="170" width="120" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 118px; height: 1px; padding-top: 210px; margin-left: 671px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">CWWED downloads and extracts PSA from S3</div></div></div></foreignObject><text x="730" y="214" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">CWWED downloads and...</text></switch></g><rect x="230" y="300" width="150" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 148px; height: 1px; padding-top: 340px; margin-left: 231px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">Mark PSA as <b>invalid</b> and send email to "nsem" user</div></div></div></foreignObject><text x="305" y="344" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">Mark PSA as invalid and s...</text></switch></g><rect x="170" y="310" width="40" height="20" fill="none" stroke="none" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 38px; height: 1px; padding-top: 320px; margin-left: 171px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">No</div></div></div></foreignObject><text x="190" y="324" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">No</text></switch></g><path d="M 188.33 470 L 233.63 470" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 238.88 470 L 231.88 473.5 L 233.63 470 L 231.88 466.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="38.33" y="430" width="150" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 148px; height: 1px; padding-top: 470px; margin-left: 39px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">Mark PSA as <b>valid</b> and send email to "nsem" user</div></div></div></foreignObject><text x="113" y="474" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">Mark PSA as valid and sen...</text></switch></g><rect x="70.33" y="396" width="40" height="20" fill="none" stroke="none" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 38px; height: 1px; padding-top: 406px; margin-left: 71px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">Yes</div></div></div></foreignObject><text x="90" y="410" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">Yes</text></switch></g><path d="M 390 470 L 453.63 470" fill="none" stroke="#000000" stroke-miterlimit="10" pointer-events="stroke"/><path d="M 458.88 470 L 451.88 473.5 L 453.63 470 L 451.88 466.5 Z" fill="#000000" stroke="#000000" stroke-miterlimit="10" pointer-events="all"/><rect x="240" y="430" width="150" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 148px; height: 1px; padding-top: 470px; margin-left: 241px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">CWWED processes PSA and automatically makes available on website</div></div></div></foreignObject><text x="315" y="474" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">CWWED processes PSA and a...</text></switch></g><rect x="460" y="430" width="150" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 148px; height: 1px; padding-top: 470px; margin-left: 461px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">CWWED downloads and extracts Covered Data Snapshot and makes accessible in OPeNDAP</div></div></div></foreignObject><text x="535" y="474" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">CWWED downloads and extra...</text></switch></g><rect x="38.33" y="535" width="700" height="120" fill="none" stroke="none" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe flex-start; width: 692px; height: 1px; padding-top: 525px; margin-left: 43px;"><div style="box-sizing: border-box; font-size: 0; text-align: left; max-height: 130px; overflow: hidden; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; "><h1>Submitting PSA Intermediate Data</h1><p></p><div>Using cwwed-cli.py:</div><div><ul><li>Upload PSA Intermediate Data to CWWED (S3 Glacier)</li></ul></div><p></p></div></div></div></foreignObject><text x="43" y="537" fill="#000000" font-family="Helvetica" font-size="12px">Submitting PSA Intermediate Data...</text></switch></g><rect x="40" y="655" width="170" height="80" rx="12" ry="12" fill="#ffffff" stroke="#000000" pointer-events="all"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject style="overflow: visible; text-align: left;" pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 168px; height: 1px; padding-top: 695px; margin-left: 41px;"><div style="box-sizing: border-box; font-size: 0; text-align: center; "><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: #000000; line-height: 1.2; pointer-events: all; white-space: normal; word-wrap: normal; ">NSEM uploads PSA Intermediate data to CWWED (S3 Glacier)</div></div></div></foreignObject><text x="125" y="699" fill="#000000" font-family="Helvetica" font-size="12px" text-anchor="middle">NSEM uploads PSA Intermediat...</text></switch></g></g><switch><g requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"/><a transform="translate(0,-5)" xlink:href="https://desk.draw.io/support/solutions/articles/16000042487" target="_blank"><text text-anchor="middle" font-size="10px" x="50%" y="100%">Viewer does not support full SVG 1.1</text></a></switch></svg> "title")