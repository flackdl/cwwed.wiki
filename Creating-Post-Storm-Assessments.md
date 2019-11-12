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
