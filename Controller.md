# List of context

- [Overview](#overview)
- [Configuration](#configuration)
- [Application building](#application-building)
- [Creation of Repositories](#creation-of-repositories)


# Overview

Document contains description of Controller application which is a CLI containerized app for Airee workspace management.
Controller repository can be found [here](https://github.com/ds-stream/airee-controller). Application is written in Python and is containerized using Docker. All modules, classes, methods and functions are documented using docstrings with [Google convention](https://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings).

In the current version Controller can create Airee instance repositories on GitHub with proper configuration together with initial commits. These commits trigger initial CI/CD jobs, that set up whole Airee infrastructure and application.


# Configuration

Controller contains basic configuration with names of cookiecutter templates repositories and logging configuration.
Template repositories need to be placed in GitHub organization where Airee instance/repositories will be placed.
Configuration variables are in config.py file.

Example configuration (default):
```py
template = {
    'infra': 'airee-template-infra-gcp.git',
    'app': 'airee-template-app-gcp.git',
    'workspace_data': 'airee-template-workspace-data-gcp.git'
}

log_lvl = logging.DEBUG
ch = logging.StreamHandler()
ch.setLevel(log_lvl)
# create formatter
formatter = logging.Formatter('%(asctime)s - %(filename)s:%(lineno)s - %(funcName)s() - %(levelname)s - %(message)s')
# add formatter to ch
ch.setFormatter(formatter)
```

Template names are stored in 'template' dictionary with keys: infra, app and workspace_data.

Logging level and format are defined in variables log_lvl and formatter.

# Application building

Controller is a containerized application. Because of that, image needs to be built in the first step. Then image can be moved to the container registry or just used from local machine. Image is built on Ubuntu OS with Python3 and all requirements libraries for application are listed in requirements.txt file.

Docker file with image definition is placed in root path of Controller repository.
Image can be built using command:

```sh
docker build . -t controller
```

# Creation of Repositories

The entry point Python script of Controller Docker image contains instruction to create all three repositories - app, infra and workspace data. Repositories are created in defined order:
1. workspace data
2. app
3. infra

All repositories are created by using GitHub Python API (auth by PAT). Controller adds deploy key to empty repository. Deploy key is used to communicate with git repository by pygit2 framework. Every repository has also secret with PAT (provided to controller as a parameter) used by CI/CD jobs. Repository templates use [cookiecutter](https://cookiecutter.readthedocs.io/en/1.7.2/index.html#). Template is filled by using provided variables and application files are pushed to repositories by using deploy key.
Application repository has two additional steps. The first step is to add deploy private key from Workspace Data repository as a secret and second step is to add Workspace Data repository as a submodule to application repository.
After initial commits, initial CI/CD jobs on GitHub Actions are triggered.

## Run application

List of parameters to run application:
- -h, --help show this help message and exit  
- -t TOKEN, --token TOKEN | GitHub PAT needed to create repositories and deploy keys - <b>Required</b>  
- -w WORKSPACE, --workspace WORKSPACE | workspace name - <b>Required</b>  
- -e {prd,dev,uat}, --env {prd,dev,uat} | environment name (for future purposes) - default='dev'  
- -r {small,standard,large}, --tier {small,standard,large} | environment size (maps to VM sizes, etc.) - <b>Required</b>  
- -b BRANCH, --branch BRANCH | template repositories branch to be used, optional parameter, default = main  
- -p PROJECT, --project PROJECT | GCP project - <b>Required</b>  
- -l GHRLABELS, --ghrlabels GHRLABELS | GitHub Actions runner labels - default='airflow'  
- -g GHORG, --ghorg GHORG | GitHub organization - <b>Required</b>  
- -s TFBUCKEND, --tfbuckend TFBUCKEND | Terraform GCS bucket name to store TF state - <b>Required</b>  
- -k KEY, --key KEY | private key needed for SSL/TLS in Airflow Webserver  
- -c CERT, --cert CERT | certificate needed for SSL/TLS in Airflow Webserver  
- -d DOMAIN, --domain DOMAIN | name of domain in GCP Project  
- -z DNSZONE, --dnszone DNSZONE | name of dns-zone service in GCP Project  
- -n NFSDAGS, --nfsdags NFSDAGS {yes, no} | Flag if DAGs will be keeped on NFS, otherwise DAGs will be in image - default='yes'  
  
Additional comments to some of parameters:
- token
PAT (Personal Access Token) should have at least listed access scope:
  - repo
  - workflow
  - admin:org
  - admin:public_key
- key and cert
Key and cert parameters can be omitted, than self-signed certs are created
- domain and dns-zone.
These params can be provided only when key and cert are provided.

Example command:
 ```sh
  docker run --rm controller -t yourpersonaltokenxyz -w test123 -r small -e dev -p infra-sandbox-352609 -l gcp,airee -k key -c cert -s test-mm-terra
  ```