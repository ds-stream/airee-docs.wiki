# List of context

- [Overview](#overview)
- [Airee workspace create](#Airee-workspace-create)
- [Airee workspace update](/Documentation/Guidelines-and-Tips/Airee-workspace-update)
- [Airee workspace destroy](/Documentation/Guidelines-and-Tips/Airee-workspace-destroy)
- [Airee dag update](/Documentation/Guidelines-and-Tips/Airee-dag-update)
- [Update passwords in secret manager](/Documentation/Guidelines-and-Tips/Update-passwords-in-secret-manager)
- [Register domain in GCP and generate certificates](/Documentation/Guidelines-and-Tips/Register-domain-in-GCP-and-generate-certificates)
- [Airee pause infrastructure](/Documentation/Guidelines-and-Tips/Airee-pause-infrastructure)

# Overview
Page contains list of instructions how to manage Airee workspace.
It covers useful tips how to deal with other topics like secret management.

# Airee workspace create

Document contains steps needed for automated creation single instance of Airflow.
All the information in this document should be reflected in the project.

##Requirements
- git - command line tool
- github.com  account
- permissions for https://github.com/DsAirKube  organization
- GitHub personal access token (PAT)
- docker


##Procedures
##step 1
- Clone GitHub repositorium from:
 
  https://github.com/DsAirKube/airee-controller 
- Go to:
 https://github.com/DsAirKube/airee-controller/blob/master/README.md and follow instructions in README.md file

##step 2
Go to GitHub account and check 3 new repositories:
- [ ] test123_infra_dev
- [ ] test123_app_dev
- [ ] test123_workspace_data_dev

In Actions tab you can check the progress of environment creation.
When workflows in infra and app repositories are marked as done you can go to GCP environment.
##step 3
- Log into https://console.cloud.google.com/home/dashboard?project=dsstream-airflowk8s 
- Go to GKE Cluster Product
- Choose your infrastructure: airflow-cluster-test123

In Service&Ingress Tab you can check UI link to Airflow instance.

##step 4
Click on airflow-webserver endpoint and login to Airflow with credentials: admin/admin

##step 5
Run DAGs 