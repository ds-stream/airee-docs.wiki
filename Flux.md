# List of context

- [Overview](#overview)
- [Bootstrap](#bootstrap)
- [Configuration](#configuration)
- [Source and Kustomize Controller](#source-and-kustomize-controller)
- [Image Automation](#image-automation)


# Overview

Document contains description of how [Flux](https://fluxcd.io) is used and configured in Airee project.

Flux is a GitOps tool for keeping Kubernetes cluster in sync with configuration placed in git repository and automating updates.
Airee uses two features of Flux:
- Scan images repository (GCR) for updates of Airee images - [image-reflector-controller and image-automation-controller](https://fluxcd.io/docs/components/image/)
- Keeping up-to-date configuration on K8s according to git repository - [Source controller](https://fluxcd.io/docs/components/source/) and [Kustomize controller](https://fluxcd.io/docs/components/kustomize/)

Flux application installs and updates Airee instance on K8s cluster.

# Bootstrap

Bootstrap is a process of installing Flux components. Airee uses [Terraform provider](https://registry.Terraform.io/providers/fluxcd/flux/latest/docs) to bootstrap Flux on new clusters. 

Terraform code part with Flux bootstrap part:
```tf
#######################
########FLUX###########
#######################

# Workload identity service account for flux

resource "google_service_account" "workload-identity-user-sa" {
  account_id   = var.workload_identity_user
  display_name = "Service Account For Flux to access GCR"
}

resource "google_project_iam_member" "gcr-pull-role" {
  role = "roles/storage.objectViewer" 
  member = "serviceAccount:${google_service_account.workload-identity-user-sa.email}"
  project = var.project_id
}

resource "google_project_iam_member" "workload_identity-role" {
  role   = "roles/iam.workloadIdentityUser"
  member = "serviceAccount:${var.project_id}.svc.id.goog[flux-system/${var.workload_identity_user}]"
  project = var.project_id
}

resource "time_sleep" "wait_for_permissions" {
  depends_on = [google_service_account.workload-identity-user-sa]
  create_duration = "120s"
}

data "google_service_account_access_token" "default" {
  target_service_account = "${google_service_account.workload-identity-user-sa.email}"
  scopes                 = ["cloud-platform"]
  depends_on = [
    time_sleep.wait_for_permissions
  ]
}

data "template_file" "docker_config_script" {
  template = "${file("${path.module}/kube_docker_registry_config.json")}"
  vars = {
    docker-username           = "oauth2accesstoken"
    docker-password           = "${data.google_service_account_access_token.default.access_token}"
    docker-server             = "gcr.io"
    auth                      = base64encode("oauth2accesstoken:${data.google_service_account_access_token.default.access_token}")
  }
}

resource "kubernetes_secret" "docker-registry" {
  metadata {
    name = "gcr-credentials"
    namespace = var.flux_namespace
  }

  data = {
    ".dockerconfigjson" = "${data.template_file.docker_config_script.rendered}"
  }

  type = "kubernetes.io/dockerconfigjson"
}


# Flux
provider "flux" {}

data "flux_install" "main" {
  target_path      = var.target_path
  components_extra = ["image-reflector-controller", "image-automation-controller"]
}

data "flux_sync" "main" {
  target_path = var.target_path
  url         = "ssh://git@github.com/${var.organization}/${var.repository_name}.git"
  branch      = var.branch
}

provider "kubectl" {
  host                   = "https://${google_container_cluster.primary.endpoint}"
  token                  = data.google_client_config.default.access_token
  cluster_ca_certificate = base64decode(google_container_cluster.primary.master_auth[0].cluster_ca_certificate)
  load_config_file       = false
}

resource "kubernetes_namespace" "flux_system" {
  metadata {
    name = var.flux_namespace
  }

  lifecycle {
    ignore_changes = [
      metadata[0].labels,
    ]
  }
}

data "kubectl_file_documents" "install" {
  content = data.flux_install.main.content
}

data "kubectl_file_documents" "sync" {
  content = data.flux_sync.main.content
}

locals {
  install = [for v in data.kubectl_file_documents.install.documents : {
    data : yamldecode(v)
    content : v
    }
  ]
  sync = [for v in data.kubectl_file_documents.sync.documents : {
    data : yamldecode(v)
    content : v
    }
  ]
}

resource "kubectl_manifest" "install" {
  depends_on = [kubernetes_namespace.flux_system]
  for_each   = { for v in local.install : lower(join("/", compact([v.data.apiVersion, v.data.kind, lookup(v.data.metadata, "namespace", ""), v.data.metadata.name]))) => v.content }
  yaml_body  = each.value
}

resource "kubectl_manifest" "sync" {
  depends_on = [kubectl_manifest.install, kubernetes_namespace.flux_system]
  for_each   = { for v in local.sync : lower(join("/", compact([v.data.apiVersion, v.data.kind, lookup(v.data.metadata, "namespace", ""), v.data.metadata.name]))) => v.content }
  yaml_body  = each.value
}

locals {
  known_hosts = "github.com ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBEmKSENjQEezOmxkZMy7opKgwFB9nkt5YRrYMjNuG5N87uRgg6CLrbo5wAdT/y6v0mKV0U2w0WZ2YB/++Tpockg="
}

resource "tls_private_key" "github_deploy_key" {
  algorithm   = "ECDSA"
  ecdsa_curve = "P256"
}

resource "kubernetes_secret" "main" {
  depends_on = [kubectl_manifest.install]

  metadata {
    name      = data.flux_sync.main.secret
    namespace = data.flux_sync.main.namespace
  }

  data = {
    known_hosts    = local.known_hosts
    identity       = tls_private_key.github_deploy_key.private_key_pem
    "identity.pub" = tls_private_key.github_deploy_key.public_key_openssh
  }
}

# Github
provider "github" {
  token = var.github_token
  owner = var.organization
}

# To make sure the repository exists and the correct permissions are set.
data "github_repository" "main" {
  full_name = "${var.organization}/${var.repository_name}"
}

resource "github_repository_file" "install" {
  repository          = data.github_repository.main.name
  file                = data.flux_install.main.path
  content             = data.flux_install.main.content
  branch              = var.branch
  overwrite_on_create = true
}

resource "github_repository_file" "sync" {
  repository          = var.repository_name
  file                = data.flux_sync.main.path
  content             = data.flux_sync.main.content
  branch              = var.branch
  overwrite_on_create = true
}

resource "github_repository_file" "kustomize" {
  repository          = var.repository_name
  file                = data.flux_sync.main.kustomize_path
  content             = data.flux_sync.main.kustomize_content
  branch              = var.branch
  overwrite_on_create = true
}

# For flux to fetch source
resource "github_repository_deploy_key" "flux" {
  title      = var.github_deploy_key_title
  repository = data.github_repository.main.name
  key        = tls_private_key.github_deploy_key.public_key_openssh
  read_only  = false
}
```

At the beginning, Workload Identity Service Account is created and configured. Workload Identity account is used to gather Google Account token. In turn, token is used by Flux to authenticate in GCR. This method is most secured and recommended by Flux, documented [here](https://fluxcd.io/docs/guides/cron-job-image-auth/#using-access-token-short-lived). Because lifetime of Token is 60 min, K8s cronjob is set to renew it (described later). Unfortunately first run cannot be predicted. That is why Terraform script contains also initial token generation and putting it in dedicated secret (resource types google_service_account_access_token and kubernetes_secret).

Next step is preparation of Flux bootstrap manifest files (resource type flux_install) and reconciliation configuration manifest files (resource type flux_sync). These files are next installed on K8s cluster.
In many cases, Flux installs manifest files, which are placed separately from core application files. Airee places them together in Application repository.

After Flux is installed on K8s, all manifest files have to be moved to Application git repository. It is made by GitHub provider and authorized using PAT provided to controller application. Flux also needs access to this repository to make reconciliation. That is why key pair using "ECDSA" algorithm is created (resource tls_private_key). It is provided to K8s as a secret for Flux and to GitHub by creating deploy key with write access.  

# Configuration

During bootstrap process in Terraform script, reconciling path on Application repository is provided. It is pointed to folder /flux/.
In this folder all manifest flies with Flux configuration are placed :
- airee-autoupdate.yaml  
contains configuration with autoupdate images, if change in GCR will be detected by Flux. More information in [Image Automation](#image-automation)
- airee-gcr-sync.yaml  
contains configuration with CronJob for getting Google account token. More information in [Image Automation](#image-automation)
- airee-image-policy.yaml  
contains configuration with image autoupdate policy. More information in [Image Automation](#image-automation)
- airee-image-scaning.yaml  
contains configuration for Flux image repository component. More information in [Image Automation](#image-automation)
- airee-kustomization.yaml  
contains configuration for Flux Kustomization controller. More information in [Source and Kustomize Controller](#source-and-kustomize-controller)
- airee-source.yaml  
contains configuration for Flux Source controller. More information in [Source and Kustomize Controller](#source-and-kustomize-controller)

# Source and Kustomize Controller

Source Controller provides a common interface for artifacts acquisition from git repository. In our case it is the same repository where manifest is placed. As was mentioned before, flux install/configuration files can be places separately from application repository. Configuration manifest file is placed in /flux/airee-source.yaml. Scanning interval for checking changes is set to 30 seconds.

Kustomize Controller is responsible for running continuous delivery pipelines for infrastructure and workloads defined with Kubernetes manifests and assembled with Kustomize. Configuration manifest file is placed in /flux/airee-kustomization.yaml. Kustomization Controller is configured to reconciling kustomization file /yamls/kustomization.yaml in application repository, which contains definition of all Airee application components.

# Image Automation

Airee uses Flux image automation features in two ways:
- Scanning GCR repository for images update.
- Updating Kustomization manifest file in git repository when image has been updated.

Image scanning configuration file is placed in /flux/airee-image-scaning.yaml. It contains information which GCR will be scanned and how often. It also holds credential details. Access to GCR is provided by Google access token stored in docker-registry K8s secret. Because token lifetime is only 60 minutes, there is dedicated K8s CronJob to renew it every 45 minutes. Manifest file of CronJob is placed in /flux/airee-gcr-sync.yaml. It uses Workload Identity feature of GKE to get token. This method of accessing is described [here](https://fluxcd.io/docs/guides/cron-job-image-auth/#using-access-token-short-lived).

When new image appears after scanning, image autoupdate comes in. Image autoupdate is defined in /flux/airee-autoupdate.yaml manifest file. This component works together with image policy, which is defined in /flux/airee-image-policy.yaml.
In image autoupdate we set up what repository and path had to be updated - in our case Application repository and path /yamls/. There is also information about commit details - commiter info and message.
On the other hand, in image policy, we decide which image from GCR will be chosen. In Airee we tag images using pattern "{type}-{timestamp}", where type is "web" or "worker" and timestamp is in format "YYYYmmDDhhMMssZ" (eg. worker-20220622095000Z). Image is tagged with "worker" type when changes come from "workspace_data" repository and only "worker" PODs need to be updated. If image is tagged with "web" type, change comes from Application repository and all PODs need to be updated. Thanks to {timestamp} the newest image is taken. Base on this, tag proper image in kustomization file is updated.
These polices are passed to kustomization file using dedicated "markers": '{"$imagepolicy": "<policy-namespace>:<policy-name>"}' placed as a comment in proper line.
Example of kustomization file:
```yaml
apiVersion: kustomize.config.K8s.io/v1beta1
kind: Kustomization
resources:
  - airflow_nfsserver_deployment.yaml
  - airflow_service.yaml
  - pgbouncer.yaml
  - airflow_roles.yaml
  - airflow_redis_deployment.yaml
  - airflow_nfs_pvc.yaml
  - airflow_scheduler_deployment.yaml
  - airflow_worker_deployment.yaml
  - airflow_webserver_deployment.yaml
images:
  - name: airflow-scheduler-worker
    newName: gcr.io/ariee-nonexisting-sandbox/airee-worksapce # {"$imagepolicy": "flux-system:worker-policy:name"}
    newTag: web-20220810223800Z # {"$imagepolicy": "flux-system:worker-policy:tag"}
  - name: airflow-webserver
    newName: gcr.io/ariee-nonexisting-sandbox/airee-worksapce # {"$imagepolicy": "flux-system:web-policy:name"}
    newTag: web-20220810223800Z # {"$imagepolicy": "flux-system:web-policy:tag"}
```

