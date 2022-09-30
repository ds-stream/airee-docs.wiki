# List of context

- [Overview](#overview)
- [Prerequisites](#Prerequisites)
- [Repositories creation](#Repositories-creation)
- [Infrastructure deployment](#Infrastructure-deployment)
- [Application deployment](#Application-deployment)
- [DAG update](#DAG-update)

# Overview

To give you the best understanding of the whole Airee infrastructure let's take a look at it from high level perspective and walk through an example of Airee workspace creation. This process touches all components used in the current solution, so you will be able to get familiar with all parts and their purpose.

![](https://github.com/ds-stream/Airee-docs/blob/main/Wiki_images/Airee%20workspace%20creation.png)

# Prerequisites

 - GCP project
 - GitHub Actions self-hosted runner hosted in the GCP project with below permissions:
   - Cloud SQL Admin
   - Kubernetes Engine Service Agent
   - Monitoring Dashboard Configuration Editor
   - Project IAM Admin
   - Secret Manager Admin
   - Service Account Admin
   - Service Account Token Creator
   - Storage Admin
 - you can set up runner using below instruction
   - https://github.com/ds-stream/runner-container/blob/gcp-runner/README.md
 - GitHub repository templates
 - GitHub Personal Access Token with below permissions:
   - repo:*
   - workflow
   - admin:public_key
 - Docker CLI


# Repositories creation

First step of the whole process is building Controller image or pulling it from public ([Docker Hub](https://hub.docker.com/)) or private repository. Controller is a containerized application used to generate Airee repositories from templates. Invocation of workspace creation command in a container started from mentioned image is followed by pulling repository templates for three parts of our tool: infrastructure, application and workspace data. These templates are used by Python's [cookiecutter](https://cookiecutter.readthedocs.io/en/1.7.2/index.html#) package to generate target repositories locally using provided parameters and push them to the GitHub remote. Under the hood Controller is also filling target remote repositories with GitHub Secrets storing credentials needed by [Flux](https://fluxcd.io/) to monitor application repository for changes in Kubernetes application manifests. First push to the infrastructure and application repositories triggers deployment process. All interactions carried out in this part are presented as <span style="color: black">**black**</span> arrows in the flowchart.

# Infrastructure deployment

Infrastructure deployment process is responsible for setting up all GCP components of Airee workspaces as well as some of the parts of Airee application, which are needed before application can start its own deployment. These parts are:
 - Flux instance, which is responsible for reflecting application state on the GKE cluster to be in line with the application repository content
- GCP Secrets
  - certificates and keys used in SSL/TLS communication
  - PostgreSQL Cloud SQL connection string
  - Airflow admin password

Process is triggered by the push to the `main` branch in the infrastructure repository (<span style="color: pink">**pink**</span> arrow in the flowchart). Deployment definition is stored as GitHub Workflow and generated with the repository from the template. GitHub Actions run the workflow code in the GitHub Actions self-hosted runner (<span style="color: green">**green**</span> arrow in the flowchart) prepared as a prerequisite. Workflow consist of below steps (most important):
- triggering application image build workflow in application repository
    - this action is triggered to speed up deployment
- running infrastructure provisioning
- checking health and output Airflow Webserver name/IP

Infrastructure deployment is conducted by the [Terraform](https://www.terraform.io/)(<span style="color: blue">**blue**</span> arrows in the flowchart), which is responsible for provisioning below GCP components:
- Google Cloud Storage
- Virtual Private Network
- Cloud SQL Postgres instance
- GKE cluster with:
  - Node pools
  - Kubernetes namespace dedicated for Airee Workspace
  - Kubernetes ConfigMap storing Postgres configuration
  - Workload Identity setup
- Flux CD setup
- Persistent disks
- DNS records
- Secret Manager secrets
- Keys and certificates for TLS (if not provided)
- Monitoring dashboard

After successful verification of Airflow Webserver's health workflow finishes.

# Application deployment

Process is triggered by the push to the `main` branch in the application repository (<span style="color: pink">**pink**</span> arrow in the flowchart). Deployment definition is stored as GitHub Workflow and generated with the repository from the template. GitHub Actions run the workflow code in the GitHub Actions self-hosted runner (<span style="color: green">**green**</span> arrow in the flowchart) prepared as a prerequisite. The main job of the workflow is to prepare an image for the application components and deploy it to the Google Container Registry (<span style="color: violet">**violet**</span> arrow in the flowchart from the runner to the GCR). Besides that, workflow injects dynamically to the image Secrets needed for communication with the Airflow Webserver and the Cloud SQL database. Content of the Workspace Data repository is also included in the image, so that Airee components can reference Airflow configuration and DAGs. Flux instance, deployed in the infrastructure part, waits for the image to be present in the GCR and then deploys Kubernetes application manifests, which is stored in the application repository.

The whole process takes several minutes and ends up with the infrastructure workflow returning healthy Webserver reference.

# DAG update

## DAGs kept on NFS

This is a default way to hold DAGs. During application installation on k8s we create PV and PVC for DAGs with size 1GB.
All Airee PODs have volume mounted under /opt/airflow/airflow_dags.
Every time DAG file is added/modified/removed in workspace_data, [add_dags.yaml](https://github.com/ds-stream/Airee-docs/wiki/GitHub-CI-CD-workflows#add_dagsyaml) is called that updates it on NFS.  

## DAGs mounted into image

Optionally we can mount DAGs files into docker application image.
This option can reduce network traffic (DAGs are scanned regularly), but every time DAG is changed scheduler and worker pods need to be restarted - because of changed image.
[add_dags.yaml](https://github.com/ds-stream/Airee-docs/wiki/GitHub-CI-CD-workflows#add_dagsyaml) is called to rebuild image which trigger [build_image_worker.yaml](https://github.com/ds-stream/Airee-docs/wiki/GitHub-CI-CD-workflows#build_image_workeryaml)