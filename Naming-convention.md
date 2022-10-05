# Overview
Document contains naming convention used in Airee project.
All information in this document should be reflected in the project.
# Repository
Format of repository name:
{workspace_name}\_{repo_type}\_{env}
- {workspace_name} - name of the created workspace
- {repo_type} - Repository type
    - "workspace_data" - repo containing Airflow files like DAGs, templates, plugins etc.
    - "app" - repo containing definition of Docker image, Kubernetes manifest etc.
    - "infra" - repo containing infrastructure code - Terraform
- {env} - environment variable:
    - prd
    - uat
    - dev

e.g. dsstream-airflowk8s_infra_dev
# Services GCP
- buckets
    - {gcp_bucket_name)/terraform-{workspace_name}/state/dev
- SQL
    - Instance name: airflow-database-{workspace_name}-{suffix}
    - Database: airflow_db
    - User: airflow
- VPC
    - Network name: airflow-network-{workspace_name}
    - Private IP address name: private-ip-adrress-{workspace_name}
- workload identity
    - User name: wi-user-sa-{workspace_name}
- GKE
    - Cluster name: airflow-cluster-{workspace_name}
- secret
    - {workspace_name}-admin_password
    - {workspace_name}-fernet_key
    - {workspace_name}-postgress_conn_string
    - {workspace_name}-airee_cert
    - {workspace_name}-airee_key
    - {workspace_name}-airee_pem
