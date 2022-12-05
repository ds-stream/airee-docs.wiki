# What is Airee? 
Airee - Airflow as a Service.
It is an automated solution to deploy Airflow on the cloud. It makes deployment of Kubernetes Cluster with Airflow application quick and easy.
Airee boosts effectiveness and lets users focus on building data workflows not provisioning infrastructure or implementing CI/CD.

# Features
Airee covers the entire process of Airflow deployment - from design and installation, to Airflow implementation, testing and debugging:

- Airee deploys Airflow instance on Google Cloud Platform or on-premises infrastructure using Kubernetes.
- Airee offers predefined environment setups according to number of running tasks.
- Airee supports secret management using GCP Secret Manager and TLS communication.
- Strong point is continuous integration and delivery processes supported by GitHub Actions, Terraform and Flux.
- Airee provides a setup of GitHub Actions runner deployed on Google Kubernetes Engine
- Airee provides local Airflow environment for development purposes.
- Solution is transparent, users are granted access to GitHub code for infrastructure, application and DAGs templates.
- Airee supports various Airflow executors including CeleryExecutor, KubernetesExecutor and CeleryKubernetesExecutor.
- Platform takes into account cloud cost-effectiveness and provides option to pause infrastructure if it is unused.
- Airee is an open-sourced project, users can develop customization suited for their business case.
- Platform is created and maintained by DSStream, team of over 100 experienced engineers working with people from Fortune 500 companies

# Use case
## First time user
If you are looking for orchestration tool and you found Airflow, then Airee helps you with deployment of infrastructure in cloud or on premise on Kubernetes Cluster, it covers configuration and secure connections between components.
It is cost effective and open to customization. Airee will spin up your Airflow instance in the cloud and manage changes with automated CI/CD.

## Heavy user with need for custom features
If you are a heavy Airflow user, you have your own plugins and operators, you need tailor made deployment with company policies integration, you can benefit from Airee with CI/CD features and ready to use deployment. As a team maintaining Airee we can also support you with development of custom features - just create an issue or a PR in this repository for general requests or in particular repository for detailed changes.

## Running Airflow at a scale
When you work in a data driven organization and you need more and more reports and analysis to be delivered each day at exact hour, you can use Airee as a platform for provisioning Airflow instances in a unified way.
Airee delivers ready to use Terraform recipes for Kubernetes Custer deployment and prepared CI/CD definitions for GitHub Action.
You can transform our containerized Controller into a REST API that spins up Airflow instances on demand.

# Architecture
You like complicated schemas or you are visual learner and you do not find text description intriguing? Take a look on our architecture below and dive deeper into what is going on under the hood [here](https://github.com/ds-stream/airee-docs/wiki/Airee-workspace-creation-flowchart).
![](https://github.com/ds-stream/airee-docs/blob/main/Wiki_images/Airee%20workspace%20creation.png)

# Documentation
Documentation of a product can be found in the [Wiki](https://github.com/ds-stream/airee-docs/wiki) section of the repository. Below you can find links to repositories of Airee components:

- [Controller](https://github.com/ds-stream/airee-controller)
- [Infrastructure template](https://github.com/ds-stream/airee-template-infra-gcp)
- [Application template](https://github.com/ds-stream/airee-template-app-gcp)
- [Workspace data template](https://github.com/ds-stream/airee-template-workspace-data-gcp)
- [Airee local](https://github.com/ds-stream/airee_local)
- [GitHub Actions self-hosted GKE runner](https://github.com/ds-stream/airee-runner-gcp)

# Internal Roadmap
![](https://github.com/ds-stream/Airee-docs/blob/main/Wiki_images/roadmap.PNG)

# Need help?
Please contact DS Stream and our team of Airflow DevOps and Data Engineers will help to meet your needs - hello@dsstream.com.
