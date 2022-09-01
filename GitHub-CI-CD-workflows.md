# List of context

- [Overview](#overview)
- [App repo](#app-repo)
  - [build_image_web.yaml/](#build_image_webyaml)
  - [build_image_worker.yaml](#build_image_workeryaml)
- [Workspace repo](#workspace-repo)
  - [trigger_build_image.yaml](#trigger_build_imageyaml)
- [Infra repo](#infra-repo)
  - [trigger_build_image.yaml](#trigger_build_imageyaml)
  - [cicdsetup.yaml](#cicdsetupyaml)
  - [cicddestroy.yaml](#cicddestroyyaml)
# Overview
In order to automate deployment and changes to Airflow instances Airee provides automated CI/CD leveraging GitHub Actions. Each of three repositories have own CI/CD process generated from template repositories. A preview of the completed tasks can be found in the Action tab. The files responsible for executing tasks are always located in .github / workflows.

# App repo
There are two workflows in the Application repository. They define how the images are to be built.

## build_image_web.yaml
This workflow runs when the infrastructure is created and whenever files in the app directory are modified.
Once launched, the following steps are performed:
- authorization for Google Container Registry
- definition of timestamp in YYYYmmddHHMM format
- downloading the current dags from the Workspace Data repository
- checking if secrets in Google Secret Manager are already available
- creating key and certificates files
- building and pushing an image tagged with the web prefix and timestamp

After the image is build and pushed to GCR, it is applied to all pods by Flux.

## build_image_worker.yaml
This workflow is triggered when changes are made to the Workspace Data repository, for example after adding new dags.
Once launched, the following steps are performed:
- authorization for Google Container Registry
- definition of timestamp in YYYYmmddHHMM format
- downloading the current dags from the Workspace Data repository
- creating key and certificates files
- building and pushing an image tagged with the web prefix and timestamp

After the image is build and pushed to GCR, it will be applied only to the worker's pod, so that there will be no downtime in the Airflow UI.

# Workspace repo - THIS NOT REFLECTS WHAT IS STORED IN THE WORKSPACE REPO
There is one workflow file here.

## trigger_build_image.yaml
This workflow runs whenever changes are made to the dags directory. The main task of this workflow is to trigger image building. Upon detection of changes, a workflow called build_image_worker.yaml is started building the image that is in the repo app.

# Infra repo - DESCRIBE PAUSE
There are three workflows in this repository that are responsible for proper start and destruction of the infrastructure.

##trigger_build_image.yaml
This workflow is responsible for deciding whether the infrastructure is going to be up and running or destroyed. If the status.json file is selected "up", the workflow that starts the infrastructure defined in the cicdsetup.yaml file will be called. If the status.json file is "down", the destroy procedure defined in the cicddestroy.yaml file will be called.

## cicdsetup.yaml
When this workflow is triggered, the infrastructure will begin start.
Steps that will be performed:
- image build trigger with web prefix
- running the sync_cloud.sh script, which builds infrastructure using Terraform
- download the credentials to connect to the cluster
- checking if Airflow started correctly
- displaying the ip address for the Airflow application

## cicddestroy.yaml
When this workflow is triggered, infrastructure destruction begins.
Steps that will be performed:
- running the sync_cloud.sh script
- removing all secrets with the workspace prefix in Google Secret Manager
- removing all images with the workspace name prefix in Google Container Registry
