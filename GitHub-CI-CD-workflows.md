# List of context

- [Overview](#overview)
- [App repo](#app-repo)
  - [build_image_web.yaml/](#build_image_web.yaml)
  - [build_image_worker.yaml](#build_image_worker.yaml)
- [Workspace repo](#workspace-repo)
  - [trigger_build_image.yaml](#trigger_build_image.yaml)
- [Infra repo](#infra-repo)
  - [trigger_build_image.yaml](#trigger_build_image.yaml)
  - [cicdsetup.yaml](#cicdsetup.yaml)
  - [cicddestroy.yaml](#cicddestroy.yaml)
# Overview
In order to automate specific tasks, the mechanism used is CI / CD GitHub Action. The tasks are performed in individual repositories. A preview of the completed tasks can be found in the Action tab. The files responsible for executing tasks are always located in .github / workflows. The files have a .yaml extension and have a special structure inside.

# App repo
There are two workflows in the application repository. They define how the images are to be built.

## build_image_web.yaml
This workflow runs when the infrastructure is created and whenever files in the app directory are modified.
Once launched, the following steps are performed:
- authorization for Google Container Registry
- definition of timestamp in YYYYmmddHHMM format
- downloading the current dags from the workspace_data repository
- checking if secrets in Google Secret Manager are already available
- creating key and certificates files
- building and pushing an image tagged with the web prefix and timestamp

After the image is built, it is applied to all pods

## build_image_worker.yaml
This workflow is triggered when changes are made to the workspace_data repository, for example after adding new dags.
Once launched, the following steps are performed:
- authorization for Google Container Registry
- definition of timestamp in YYYYmmddHHMM format
- downloading the current dags from the workspace_data repository
- creating key and certificates files
- building and pushing an image tagged with the web prefix and timestamp

After the image is built, it will be applied only to the worker's pod.

# Workspace repo
There is one workflow file here.

## trigger_build_image.yaml
This workflow runs whenever changes are made to the dags directory. The main task of this workflow is to trigger image building. Upon detection of changes, a workflow called build_image_worker.yaml is started building the image that is in the repo app.

# Infra repo
There are three workflows in this repository that are responsible for proper start and destruction of the infrastructure.

##trigger_build_image.yaml
This workflow is responsible for deciding whether the infrastructure is going to be up and running or destroyed. If the status.json file is selected "up", the workflow that starts the infrastructure defined in the cicdsetup.yaml file will be called. If the status.json file is "down", the destroy procedure defined in the cicddestroy.yaml file will be called.

## cicdsetup.yaml
When this workflow is triggered, the infrastructure will begin start.
Steps that will be performed:
- image build trigger with web prefix
- running the sync_cloud.sh script
- download the credentials to connect to the cluster
- checking if Aiflow started correctly
- displaying the ip address for the Airflow application

## cicddestroy.yaml
When this workflow is triggered, infrastructure destruction begins.
Steps that will be performed:
- running the sync_cloud.sh script
- removing all secrets with the workspace prefix in Google Secret Manager
- removing all images with the workspace name prefix in Google Container Registry