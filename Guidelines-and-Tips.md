# List of context

- [Overview](#overview)
- [Airee workspace create](#Airee-workspace-create)
- [Airee workspace update](#Airee-workspace-update)
- [Airee workspace destroy](#Airee-workspace-destroy)
- [Airee dag update](#Airee-dag-update)
- [Update passwords in secret manager](#Update-passwords-in-secret-manager)
- [Register domain in GCP and generate certificates](#Register-domain-in-GCP-and-generate-certificates)
- [Airee pause infrastructure](#Airee-pause-infrastructure)

# Overview
Page contains list of instructions how to manage Airee workspace.
It covers useful tips how to deal with other topics like secret management.

# Airee workspace create

Steps needed for automated creation single instance of Airflow.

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

#Airee workspace update

Steps needed for scaling infrastructure of Airflow instance up or down.

## Procedures
In order to scale up/down infrastructure you need to perform commits in two repositories:
- [ ]  w_infra_dev 
- [ ]  w_app_dev

w - name of workspace

Airee lets users to choose one of the following infrastructures sizes:
- [ ] small-worker count =2
- [ ] standard-worker count=4
- [ ] large-worker count=8

Task concurrency on default =32  

**Example** 

Scaling up infrastructure from small size to standard:
##step 1
- Clone repositorium w_infra_dev with the command:
 

  `git clone repo w_infra_dev`


- Go to service file and edit variables.tf

change from:
```
variable "worker_nodepool" {
  type = map(any)
  default = {
    name         = "worker"
    taint        = "worker"
    node_count   = 1 <-
    machine_type = "custom-4-8192"
    
  }
}
```

 to


```
variable "worker_nodepool" {
  type = map(any)
  default = {
    name         = "worker"
    taint        = "worker"
    node_count   = 2 <-
    machine_type = "custom-4-8192"
    
  }
}
```
- Save your changes and create a commit with commands:

```

git add .
git commit -m 'Scale to standard env size'
git push
```

##step 2

- Clone repositorium w_app_dev with the command:


  `git clone repo w_app_dev`


- Go to yamles file and edit airflow_worker_deployment.yaml

change from:

```
metadata:
  namespace: airflow
  name: worker-deployment
spec:
  replicas: 2 <-
```


to

```
metadata:
  namespace: airflow
  name: worker-deployment
spec:
  replicas: 4 <-
```


- Save your changes.

##step 3

- Go to app file and edit airflow.cfg

change from:

```
parallelism = 32
max_active_tasks_per_dag = 16
dag_concurrency = 16
max_active_runs_per_dag = 16
max_queued_runs_per_dag = 16
```

to

```
parallelism = 64
max_active_tasks_per_dag = 32
dag_concurrency = 32
max_active_runs_per_dag = 32
max_queued_runs_per_dag = 32
```


- Save you changes and create commit with commands:

```
git pull
git add .
git commit -m 'Scale to standard env size'
git push
```
##step 4
Go to GitHub and check Actions tab for both repositories.
When workflows in Actions tab are finished check changes on GCP cluster.

##step 5
Login to GCP.
Go to Kubernetes Cluster.
Check your cluster if all changes to workloads are applied.

# Airee workspace destroy

Steps needed to destroy Airflow workspace.


## Procedures
 
##step 1
Go to file status.json in w_infra_dev repositorium
w-workspace name
##step 2
- [ ] Change content of the file status.json from:
```
{
  "status": "up"
}
```
to:
```
{
  "status": "down"
}
```

- [ ] Save your work and create git commit with commands:


```
git pull
git add .
git commit -m 'Change in status from up to down'
git push
```

Your workspace had been destroyed.

# Airee dag update

Steps needed to update DAGs in Airflow.


## Procedures
 
##step 1
Clone GitHub repositorium  w_workspace_data_dev with the command:

`git clone w_workspace_data_dev`

##step 2
- [ ] Modify DAG code or add another DAG.

- [ ] Save your work and create git commit with commands:


```
git pull
git add .
git commit -m 'Change of Dag parameter'
git push
```

##step 3
Check on GitHub Actions tab in w_app_dev repositorium, if image was successfully build and pushed to GCP.

##step 4
Go to Airflow web page and check your changes.

# Update passwords in secret manager

Steps needed for manual changing passwords in working infrastructure of Airflow.

##Procedures
##step 1
- On GCP from Google Cloud Console go to Security and then to your Secret Manager https://console.cloud.google.com/security/secret-manager
- Choose Secret where your password is kept.
- Press New Version tab and input new secret value or import it directly from the file. 
- Check the box 'Disable all past versions'.
- Press Add New Version.

##step 2
Updating password in image.

- Go to GitHub repositorium w_app_dev
w-name of workspace
- Pick Action tab and in Workflows choose Build image webserver.
- On the right side press Run workflows. After few minutes your new password is ready to use.

# Register domain in GCP and generate certificates

Steps needed to register domain in GCP and for generating SSL certificates. 

## Procedures
- ###Register domain in GCP

To register domain follow steps from Google Cloud official documentation: https://cloud.google.com/domains/docs/register-domain#console

- ###Generate certificates for the registered domain
###step 1
Create file **.env** with the content: 
```
#Country Name (2 letter code) [AU]:
#State or Province Name (full name) [Some-State]:
#Locality Name (eg, city) []:
#Organization Name (eg, company) [Internet Widgets Pty Ltd]:
#Organizational Unit Name (eg, section) []:
#Common Name (e.g. server FQDN or YOUR name) []:
#Email Address []:

CountryName="US"
StateOrProvinceName="California"
LocalityName="LA"
OrganizationName="Org Name"
OrganizationalUnitName="Org Unit"
CommonName=""
EmailAddress=""
```
###step 2
Fill in content with your values.
###step 3
Create file **gen.txt** with the content: 
```
set -euo pipefail
source .env

Help()
{
   # Display Help
   echo "To generate cert & key use command as follow:."
   echo
   echo "./gen.sh "
   echo 
   echo
}

while getopts 'hd:' OPTION; do
  case "$OPTION" in
    h)
      echo "To generate cert & key use command as follow:."
      echo
      echo "./gen.sh "
      echo 
      echo
      ;;
    d)
      domainname="$OPTARG"
      ;;
  esac
done

mkdir -p ./Certs
# Generate random password for generate priv key and pem file
rnd=`openssl rand -base64 32`

subj="/C=$CountryName/ST=$StateOrProvinceName/L=$LocalityName/O=$OrganizationName/CN=$CommonName"

# 1. Generate private key
openssl genrsa -passout pass:$rnd -des3 -out ./Certs/private.key 2048

# 2. Generate root certificate
openssl req -x509 -new -nodes -passin pass:$rnd -subj "$subj" -key ./Certs/private.key -sha256 -days 825 -out ./Certs/$domainname.pem


# 3. Generate a private key
openssl genrsa -out ./Certs/key.key 2048

# 4. Create a certificate-signing request
openssl req -new -subj "$subj" -key ./Certs/key.key -out ./Certs/csr.csr

# 5. Create a config file for the extensions
>./Certs/extensions.ext cat <<-EOF
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names
[alt_names]
DNS.1 = $domainname 
DNS.2 = *.$domainname 
EOF

# 6. Create the signed certificate

openssl x509 -req -passin pass:$rnd  -in ./Certs/csr.csr -CA ./Certs/$domainname.pem -CAkey ./Certs/private.key -CAcreateserial \
-out ./Certs/certificate.crt -days 825 -sha256 -extfile ./Certs/extensions.ext

# 7. Delete dummy files
rm ./Certs/csr.csr
rm ./Certs/$domainname.srl
rm ./Certs/extensions.ext
rm ./Certs/private.key
```
###If you want to add IP to the certificate modify the extensions.ext file by adding a new line with your IP. (IP.1 = 0.0.0.0).


###step 4
Run script _./gen.sh -d <your_domain_name>_ and pass the same information as in **.env** file
###step 5
In folder **Certs** new certificates: **.crt** file, **.key** file and **.pem** file appeared.
###step 6
Go to your Secret Manager (https://console.cloud.google.com/security/secret-manager)
###step 7
Add your certificate: **.crt** file and key: **.key**  file  to secrets.
1.  Press Create Secret
1.  Fill in the Name field
1.  Browse your **.cert**/**.key** file
###step 8
Add **.pem** file to your browser for example to the Google Chrome .
1. Go to [chrome://settings/security?search=cert]()
1. In Security go to Manage certificates
1. In Certificates pick Thrusted Root Certification Authorities
1. Import your **.pem** file
###step 9
Certificates are generated.

#Airee pause infrastructure 

Steps needed for pausing infrastructure if it is unused.

Before you begin make sure that all DAGs are not in the running state and they are turned off. To turn off DAGs go to Airflow GUI and move all switches to OFF position.

## Procedures
In order to pause infrastructure you need to perform commits in two repositories:
- [ ]  w_infra_dev 
- [ ]  w_app_dev

w - name of workspace

##step 1
- Clone repositorium w_infra_dev with the command:
 

  `git clone repo w_infra_dev`


- Go to service file and edit variables.tf

change from:
```
variable "worker_nodepool" {
  type = map(any)
  default = {
    name         = "worker"
    taint        = "worker"
    node_count   = 1
    machine_type = "custom-4-8192"
    
  }
```
to:
```
variable "worker_nodepool" {
  type = map(any)
  default = {
    name         = "worker"
    taint        = "worker"
    node_count   = 0
    machine_type = "custom-4-8192"
    
  }
```
- Save your changes and create a commit with commands:

```

git add .
git commit -m 'Decrease number of workers to 0'
git push
```
##step 2

- Clone repositorium w_app_dev with the command:


  `git clone repo w_app_dev`


- Go to yamles file and edit airflow_worker_deployment.yaml

change from:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: airflow
  name: worker-deployment
spec:
  replicas: 2
```
to:
```apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: airflow
  name: worker-deployment
spec:
  replicas: 0
```
- Save you changes and create commit with commands:

```
git pull
git add .
git commit -m 'Decrease number of replicas to 0'
git push
```

##step 4
Go to GitHub and check Actions tab for both repositories.
When workflows in Actions tab are finished check changes on GCP cluster.

##step 5
Login to GCP.
Go to Kubernetes Cluster.
Check your cluster if all changes to workloads are applied.