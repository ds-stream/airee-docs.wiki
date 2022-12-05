# List of context

- [Overview](#overview)
- [Azure Version](#azure-version)
  - [Diagram](#diagram)
  - [Steps to execute](#steps-to-execute)
  - [Description of the runner-statefulset.yaml file](#description-of-the-runner-statefulsetyaml-file)
  - [Description of the Dockerfile definition](#description-of-the-Dockerfile-definition)
- [GCP Version](#gcp-version)
  - [Description](#Description)
  - [How to use](#how-to-use)
  - [Initial script steps](#initial-script-steps)

# Overview
Link to GitHub repositories:  
GCP version: https://github.com/ds-stream/airee-runner-gcp  
Azure version: https://github.com/ds-stream/airee-runner-az  

Yaml files such as runner-deployment.yaml and runner-statefulset.yaml create a Kubernetes deployment/statefulset object, which generates one POD, that contains two containers. First container launches a GitHub action runner and second container runs a daemon Docker. They cooperate with each other and therefore the runner is able to run Docker containers while executing CI/CD pipelines.

Runner allows you to run selected pipelines. Predefined yaml files of the CI / CD process run their code in the runner service. The code typically triggers a Terraform run, which creates or removes the Airee application cluster infrastructure.

# Azure Version
## Diagram
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/Diagram%20runner.png)
## Steps to execute

- Create GCP service account and generate keys. 
Service account is needed to set up an Airee cluster in GCP. https://cloud.google.com/iam/docs/creating-managing-service-account-keys#creating

- Enable GCP APIs: Cloud SQL Admin API, Cloud Asset API, Cloud Storage API

- Grant "service account token creator" roles for SA. 
Creating tokens is required while creating state Terraform files in the bucket.

- Transfer the private key file to your Kubernetes cluster. 
CI/CD pipeline will use this key to configure GCP connection.

- Push the service account keys

  Pattern: `kubectl create secret generic json --from-file=key.json=./__path_to_generated_file__.json`

  Example: `kubectl create secret generic json --from-file=key.json=./key.json`

- Generate PAT token, which allows to read runner tokens automatically. Click profile on the top right corner and follow the path `/ Settings / Developer settings / Personal acces tokens / Generate new token`. Select the required permissions and save the PAT token as a secret in Kubernetes by putting the value in the token.yaml file.
`kubectl apply -f k8s-yaml-files/token.yaml`

- Build Docker image for runner
creates the Docker image

  `cd docker-image`

  Pattern: `docker build . -t __container_registry__/__container_name__`

  Example: `docker build . -t airflowkubernetesui.azurecr.io/runner-container`

- Push image to the registry
authorization with the registry via the temporary token

  _run the code below in the azzure terminal_

  Pattern: `az acr login -n __container_registry__ --expose-token`

  Example: `az acr login -n airflowkubernetesui.azurecr.io --expose-token`

  _run the code below in your local terminal_

  Pattern: `docker login __container_registry__ --username 00000000-0000-0000-0000-000000000000 --password __paste_the_token_here__`

  Example: `docker login airflowkubernetesui.azurecr.io --username 00000000-0000-0000-0000-000000000000 --password KoozhesGeorboybNiOvDupgoDracfepHahitnuppOsjajwedgeyptecTharHoosOytkungAbMymyevro`

  _push the image to the registry_

  Pattern: `docker push __container_registry__/__container_name__`

  Example: `docker push airflowkubernetesui.azurecr.io/runner-container`

- Configure the appropriate connection between your Kubernetes cluster and the Cloud Registry. Thanks to this POD has no problems to download images.

  Pattern: `az aks update -n __kubernetes_cluster_name__ -g __group_resources__ --attach-acr __container_registry__`

  Example: `az aks update -n airflow_kubernetes_ui_test -g airflow_kubernetes_ui --attach-acr airflowkubernetesui`

- Authorize kubectl

  Pattern: `az aks get-credentials --resource-group __resource_group__ --name __kubernetes_cluster_name__`

  Example: `az aks get-credentials --resource-group airflow_kubernetes_ui --name airflow_kubernetes_ui_test`

- Create the deployment 
`kubectl apply -f k8s-yaml-files/runner-deployment.yaml`

If you want to set up multiple replicas, create a StatefulSet object instead of Deployment. The runner-statefulset.yaml file creates a StatefulSet object and generates different runner name for each POD. It prevents from generating problems with replacing the runner when restarting the POD. 
`kubectl apply -f k8s-yaml-files/runner-statefulset.yaml`

## Description of the runner-statefulset.yaml file
You can find the original file [here](https://github.com/DsAirKube/runner-container/blob/main/k8s-yaml-files/runner-statefulset.yaml).  

In order to set up the runner following variables need to be filled with values.

PAT_TOKEN - GitHub token to check available runner tokens

ORGANIZATION - name of your GitHub organization

REPO_URL - link to your GitHub organization

RUNNER_LABELS - labels must match labels from CI/CD files .github/workflows/*.yaml. These labels will be visible in the runner list.

GOOGLE_APPLICATION_CREDENTIALS - path to generated SA keys
_Check example of pushing SA keys into kubernetes secrets_ [here](https://github.com/ds-stream/airee-runner-az/blob/main/k8s-yaml-files/token.yaml)

GOOGLE_IMPERSONATE_SERVICE_ACCOUNT - name of service account which is designed to set up Airee infrastructure.

replicas - number of desired and available runners

## Description of the Dockerfile definition
You can find the original file [here](https://github.com/ds-stream/airee-runner-az/blob/main/docker-image/Dockerfile).
This Dockerfile is designed to generate Docker runner image.
The generated image contains tools such as: Docker CLI, gcloud, Terraform, kubectl.
There are defined variables, few of them were described earlier. 
In order to update the version of GitHub action runner you should change the value of RUNNER_VERSION variable and rebuild the Docker image.
At the end of the Dockerfile there is `start.sh` script which contains the code, that checks the latest runner token, registers runner and starts runner process.

# GCP Version
## Description
Link to GCP Runner repo [here](https://github.com/ds-stream/airee-runner-gcp)

The GCP release includes much more automation than the original Azure release.
Most of the steps described above for Azure are automated, but you may want to read the above description for better understanding how the GCP runner code works.
The runner-container app for GCP contains bash file script which:

- Enables all services and APIs for runner and Airee
- Creates GKE cluster for runner
- Builds and publishes runner-app and Airee base images on GCR
- Sets up runner app on the cluster

The script can be run locally. Requirements:

- gcloud cli - logged as a project owner to set up infrastructure
- kubectl - for setting up app on cluster
- Docker - to build and publish images for runner-app and Airee base image  

## How to use
The script is placed in root folder ./setup.sh

To create runner prepare:
- GitHub Organization name  
- GitHub [PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) with permissions:
    - repo  
    - workflow  
    - admin:org  
    - admin:public_key  
    - admin:enterprise  
    - project  
- ID of GCP project.  
- Global [unique](https://cloud.google.com/storage/docs/naming-buckets) name of GCP bucket for terraform state files.


Parameters:

- -p {project_id} - GCP project-id - owner role needed - **Required**
- -o {gh_org} - name of GitHub Organization where GH Self-Hosted runner will be created - **Required**
- -t {gh_token} - Personal Access Token to GitHub. Token with at least two permissions: "admin:enterprise" and "admin:org" - **Required**
- -b {bucket_name} - backend bucket for Terraform state - **Required**
- -r {runner_cluster_name} - name of cluster - default "runner-cluster"
- -g {gke_region} - GKE region, default us-central1-c
- -l {gke_node_location} - GKE node location, default us-central1-c
- -n {gke_node_num} - GKE node number, default 1
- -m {gke_machine_type} - GKE node machine type, default e2-standard-2
- -s {sa_name} - GCP Service Account name, default "runner-sa"
- -a {ghr_labels} - GitHub runner labels. Provide labels separated by comma without spaces, e.g: "gcp,test,runner,airee". Default value: "gcp,airflow"
- -i {replica_num} - number of runners, default 2
- -d {deployment_name} - name of deployment

Examples of usage:

Base usage with default values

`bash setup.sh -p infra-sandbox-352609 -o DsAirKube -t PERSONALTOKEN`

Set up two runners
`bash setup.sh -p infra-sandbox-352609 -o DsAirKube -t PERSONALTOKEN -i 2`

Custom labels
`bash setup.sh -p infra-sandbox-352609 -o DsAirKube -t PERSONALTOKEN -a gcp,airee,prod`

## Initial script steps
- Sets variables base on params
- Checks if gcloud, kubectl and Docker apps are on env
- Sets default project
- Enables all services/APIs
- Creates cluster or update if exists
- Creates bucket for Terraform states files
- Creates Service Account with role grant or updates if exists
- Creates workload identity for K8s SA
- Pushes GitHub PAT to Secret Manager or updates if exists
- Authenticates Docker to GCR
- Builds runner-app and Airee base images and pushes it to GCR
- Sets up runner-app on cluster