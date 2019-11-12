## Overview
Use the [cwwed-cli](https://github.com/CWWED/cwwed/blob/master/scripts/cwwed-cli.py) utility for interacting with CWWED, including:
- authenticate with CWWED
- create a  Covered Data snapshot for a named storm
- download a Covered Data snapshot for a named storm
- upload a Post Storm Assessment for a named storm
- list all Post Storm Assessments


## Requirements

* python3

#### Download or Git clone this repository

Download zip:

    curl -LO https://github.com/CWWED/cwwed/archive/master.zip
    unzip master.zip
    cd cwwed-master
     
Git clone:

    git clone https://github.com/CWWED/cwwed.git
    cd cwwed

#### Install dependencies

    pip install -r scripts/requirements.txt

## Authenticate
*You must have already been given the "nsem" user and password.*

    python scripts/cwwed-cli.py auth

This will prompt you for a username and password and return an API token.  You'll use this token for certain endpoints that require authentication.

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

Create and upload a PSA.  This example uses the [samples/psa-create.json](https://github.com/CWWED/cwwed/blob/master/samples/psa-create.json) for demonstration purposes.

    python scripts/cwwed-cli.py psa create samples/psa-create.json /some/psa.tgz abc123

The email address associated with this account will be emailed when it is complete.  You'll also be notified if it's validated and processed successfully.
