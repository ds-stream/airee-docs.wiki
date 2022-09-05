# List of context

- [Overview](#overview)
- [Configuration](#configuration)
- [Application building](#application-building)
- [Creation of Repositories](#creation-of-repositories)


# Overview

Document contains description of controller application which is a CLI containerized app for Airee workspace.
Repository of an application you can find [here](https://github.com/DsAirKube/airee-controller). Application is placed in a docker but inside is written in Python. All modules, classes, methods and functions are documented using docstrings with [Google convention](https://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings).

In current version Controller creates only Airee Instance repositories on GitHub with proper configuration together with initial commits. These commits trigger initial CICD jobs of set-up whole Airee infrastructure and application.  


# Configuration

Controller contains basic configuration with names of cookicutter templates repositories and logging configuration.
Templates repositories need to be placed in GitHub organization where Airee instance/repositories will be placed.
Configuration variables are in config.py file.

Example configuration (default):
```py
template = {
    'infra': 'template_infra_dev.git',
    'app': 'template_app_dev.git',
    'workspace_data': 'template_workspace_data_dev.git'
}

log_lvl = logging.DEBUG
ch = logging.StreamHandler()
ch.setLevel(log_lvl)
# create formatter
formatter = logging.Formatter('%(asctime)s - %(filename)s:%(lineno)s - %(funcName)s() - %(levelname)s - %(message)s')
# add formatter to ch
ch.setFormatter(formatter)
```

Templates names are positioned in 'template' dictionary with keys: infra, app and workspace_data.

Logging level and format are defined in variables log_lvl and formatter. 

# Application building

Controller is a containerized application. Because of that, image needs to be built in the first step. Then image can be moved to container registry or just used from local machine. Image is built on Ubuntu OS with Python3 and all requirements libraries for application listed in requirements.txt file.

Docker file with image definition is placed in root path of controller repository.
Image can be built by command:

```sh
docker build . -t controller
```

# Creation of Repositories

The entrypoint python script of controller docker image contains instruction to create all three repositories app, infra and workspace data. Repositories are created in defined order:
1. workspace data
2. app
3. infra

All repositories are created using github python api (auth by PAT). Controller adds deploy key to empty repository. Deploy key is used to communicate with git repository by pygit2 framework. Every repository has also secret with PAT (provided to controller as a parameter) used by CICD jobs. Based on cookiecutter template and provided variables application files are pushed to repositories using deploy key.
"app" repository has two additional steps. The first is adding deploy private key from "workspace data" as a secret and second is adding "workspace data" repository as a submodule to "app" repository. 
After initial commits, initial CICD jobs on GitHub Actions are triggered.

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

Additional comments to some of parameters:
- token
PAT (Personal Access Token) should have at least listed access scope:
  - repo
  - workflow
  - admin:org
  - admin:public_key
- key and cert
Key and cert parameters can be omitted, than self-signed certs are created
- domain and dsnzone
These params can be provided only when key and cert are provided.


Example command:
 ```sh
  docker run --rm controller -t yourpersonaltokenxyz -w test123 -r small -e dev -p infra-sandbox-352609 -l gcp,airee -k key -c cert -s test-mm-terra
  ```