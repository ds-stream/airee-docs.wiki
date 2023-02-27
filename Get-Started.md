This tutorial shows you how to setup Airee workspace on GCP in few simple steps. Let's start!

# Before you begin

Prepare:  
- GCP project for application  
- GitHub organization where project will be placed  
- on local machine:  
	- connected gcloud CLI ([help](https://cloud.google.com/sdk/gcloud/reference/auth/login)) with [permission](https://github.com/ds-stream/Airee-docs/wiki/Airee-workspace-creation-flowchart#prerequisites)
	- kubectl  
	- Docker  


# Prepare Runner

## Clone GCP runner repository

You can clone repository using this command:  

```bash
git clone --branch airee_v1.2.3 https://github.com/ds-stream/airee-runner-gcp.git
```

## Create runner

Prepare:  
- GitHub organization name  
- GitHub [PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) with at least [those](https://github.com/ds-stream/Airee-docs/wiki/Self-hosted-runner#how-to-use) permissions 
- ID of GCP project.  
- Global [unique](https://cloud.google.com/storage/docs/naming-buckets) name of GCP bucket for terraform state files.
  
Run setup script from root folder:
```bash
bash setup.sh -p <GCP_PROJECT_ID> -o <GITHUB_ORGANIZATION_NAME> -t <PERSONALTOKEN> -a gcp,airee -i 2 -b <GCP_BUCKET_NAME>
```

![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/build_runner.png)

This will take around 10-15 min, depends on local machine and network connection. Two Docker images need to be build and pushed to gcr.

# Setup Airee

## Fork templates

Fork Airee repositories templates to your GitHub organization. Keep naming, otherwise Controller configuration has to be changed.
Please fork all branches.

https://github.com/ds-stream/airee-template-infra-gcp  
https://github.com/ds-stream/airee-template-app-gcp  
https://github.com/ds-stream/airee-template-workspace-data-gcp  

## Clone Controller repository

Clone latest version

```bash
git clone --branch airee_v1.2.3 https://github.com/ds-stream/airee-controller.git
```

## Build Controller application image

Go to root folder where Docker file is placed and run command:

```bash
docker build . -t controller
```

## Create Airee workspace

Prepare:  
- GitHub organization name  
- GitHub [PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) with at least [those](https://github.com/ds-stream/airee-docs/wiki/Airee-workspace-creation-flowchart#prerequisites) permissions  
- ID of GCP project  
- Name of GCP bucket that will keep terraform state files, created/declare during runner creation.  
- Name of your first Airee workspace! 
- Current version of Airee - "airee_v1.2.3"


```bash
docker run --rm controller create -t <PERSONALTOKEN> -w <AIREE_WORKSPACE_NAME> -r small -e dev -p <GCP_PROJECT_ID> -l gcp,airee -s <GCP_BUCKET_NAME> -b airee_v1.2.3 -g <GITHUB_ORGANIZATION_NAME>
```
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/create_airee.png)

Controller creates repositories with proper configuration. Now GitHub actions are running on gcp-runner and  will setup Airee. It will take around 15 minutes.

## Start using Airee!

Check IP in GitHub action log. You can find it at https://github.com/{GITHUB_ORGANIZATION_NAME}/{AIREE_WORKSPACE_NAME}_infra_dev/actions/workflows/cicdsetup.yaml or in action tab in infrastructure repository:  
  
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/get_ip_airee.png)
  
You will need also admin password to Airflow. You can find it in Secret Manager https://console.cloud.google.com/security/secret-manager:
  
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/secret_with_adminpass.png)
  
You can log in to Airflow:
  
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/aqs_login.png)  

## Destroy

To destroy Airee follow [this](https://github.com/ds-stream/airee-docs/wiki/Guidelines-and-Tips#airee-workspace-destroy) instructions.
Runner application needs to be destroy manually. You need to delete cluster, images in gcr and service account. Please delete Airee first! Otherwise CI/CD jobs will not have where to run.