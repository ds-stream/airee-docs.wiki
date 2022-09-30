# List of context

- [Airee repos structure](#airee-repos-structure)
- [App repo](#app-repo)
  - [app/](#app)
  - [yamles/](#yamles)
  - [yamles/airflow_mode_config](#yamlesairflow_mode_config) 
  - [Flux](#flux)


- [Workspace repo](#workspace-repo)
- [Infra repo](#infra-repo)
  - [service/](#service)
  - [storage/](#storage)

# Airee repos structure
There are three types of repositories: **app, infra, workspace**. 
Repos structure is shown below:
![](https://github.com/ds-stream/Airee-docs/blob/main/Wiki_images/Airee%20repositories%20structure.png)
- App repo contains Airflow yaml files, Flux configuration, Dockerfile use to build Airflow image and gcp_main.sh script, that applies Kubernetes yamls.
- Infra repo contains Terraform files with components required to build the whole infrastructure and to configure Kubernetes Cluster.
- Workspace repo contains DAG files.

Each of these repos is templated by [cookiecutter](https://cookiecutter.readthedocs.io/en/stable/). Therefore in every repo there is cookiecutter.json file. This file defines the values, that are used to fill in wildcards.

# [App repo](https://github.com/DsAirKube/template_app_dev)
App repo stores Airflow yaml files to get Airflow alive. There is [Flux](https://fluxcd.io/) also, which is application to compare Kubernetes yamls state with GitHub repository and to apply changes to the Cluster.

Responsible for applying yamls to the Cluster is **.github/workflows**. It stores GitHub workflow files. Description [here](https://dev.azure.com/AirKube/AirKube/_wiki/wikis/AirKube.wiki/77/GitHub-CI-CD-workflows).
 
## app/
App folder contains two files:  **airflow.cfg** and **requirements.txt**.

**airflow.cfg** is a configuration file, that stores the Airflow configuration like paths, DAG concurrency, backend links etc. 

**requirements.txt** stores additional packages, that will be install during Dockerfile execution. It can be blank.

## yamles/
yamles folder contains Kubernetes manifests that brings Airflow to life. List of yamls: 

- airflow_nfs_pvc.yaml

Creates pvc for NFS disk.
- airflow_nfsserver_deployment.yaml

Deploys NFS server to manage GCP disk. It is NFS file system -there are no ReadWriteMany systems for GCP.
- airflow_pod_template.yaml

Template pod definition in case of Kubernetes Executor in Airflow.
- airflow_redis_deployment.yaml

Redis Deployment for managing task queue in Airflow.
- airflow_roles.yaml

Grant Airflow specific roles in Kubernetes.
- airflow_scheduler_deployment.yaml

Airflow Scheduler deployment manifest.
- airflow_secret.yaml

Airflow secrets for backend etc.
- airflow_service.yaml

Exposes Airflow webserver to external IP.
- airflow_webserver_deployment.yaml

Airflow Webserver deployment manifest.
- airflow_worker_deployment.yaml

Airflow Worker deployment manifest.
- kustomization.yaml

Definition with yamls Flux has to maintain.
- pgbouncer.yaml

Connector to the PostgreSQL database in GCP.



## yamles/airflow_mode_config
This directory stores configuration files with resources information passed to the Kubernetes deployments (worker, webserver, scheduler) when cookiecutter templating.


## Flux
Directory contains [Flux](https://fluxcd.io/) configuration files. List of yamls:
- airee-autoupdate.yaml
- airee-gcr-sync.yaml
- airee-image-policy.yaml
- airee-image-scaning.yaml
- airee-kustomization.yaml
- airee-source.yaml

Flux documentation [here](https://github.com/ds-stream/Airee-docs/wiki/Flux).

# [Workspace repo](https://github.com/DsAirKube/template_workspace_data_dev)
This repository stores DAG’s files, that are used in Airflow image build.  There is also **.github/workflows** directory, that stores GitHub workflow files. Description [here](https://dev.azure.com/AirKube/AirKube/_wiki/wikis/AirKube.wiki/77/GitHub-CI-CD-workflows).

# [Infra repo](https://github.com/DsAirKube/template_infra_dev)
This repository stores Terraform files, that create whole infrastructure. Each of Terraform file has comments and links to the official documentation.
Responsible for deploying infrastructure is .github/workflows. It stores GitHub workflow files. Description [here](https://dev.azure.com/AirKube/AirKube/_wiki/wikis/AirKube.wiki/77/GitHub-CI-CD-workflows).

![](https://github.com/ds-stream/Airee-docs/blob/main/Wiki_images/Airee%20Infra_repo.png)

There are also two files: **destroy_infra.sh** and **sync_cloud.sh**.

**destroy_infra.sh** is use to destroy the whole infrastructure in correct order

**sync_cloud.sh** is use to monitor infrastructure's state (up/down). More information [here](https://dev.azure.com/AirKube/AirKube/_wiki/wikis/AirKube.wiki/74/Self-hosted-runner).


## service/
This directory contains :

- backend.tf

Responsible for connection to the GCP bucket
- dashboard.tpl

This dashboard monitors Cluster and brings information about status, health etc.
- infrastructure.tf

Terraform file responsible for deploying the whole infrastructure in GCP e.g. VPC, Database, Database User, Cluster, Nodepools, Secrets in Secrets Manager
- kube_docker_registry_config.json

- kubernetes.tf

Terraform file with GitHub and Flux resources. It also contains some of the Kubernetes resources (namespace, configmap).
- outputs.tf

Output with connection string to the Cluster.
- provider.tf

List of providers with proper version.
- variables.tf


## storage/

This directory contains: 
- main.tf

This file is responsible for creating the bucket in GCP.
- variables.tf
