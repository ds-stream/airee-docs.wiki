# List of context

- [Overview](#overview)
- [[workspace_name]-postgress_conn_string](#workspace_name-postgress_conn_string)
- [[workspace_name]-admin_password](#workspace_name-admin_password)
- [[workspace_name]-fernet_key](#workspace_name-fernet_key)



# Overview
We use Google Secret Manager to keep secrets. You can read secrets using the GCP panel. All secret names have a prefix pointing to the workspace they belong to. Secrets are exported as system variables when building the image.

# [workspace_name]-postgress_conn_string
Under this secret there is a string consisting of login, password and the name of the database to which we connect. Template:
(user_name):(password)@airflow-pgbouncer/(database_name)
The default driver specified in dockerfile is postgresql+psycopg2://


# [workspace_name]-admin_password
Under this secret there is the admin password to log into the Airflow application. It is generated automatically. It consists of 10 characters. Lowercase and uppercase letters, numbers and special characters.

# [workspace_name]-fernet_key
There is fernet_key under this secret. It is generated automatically. It consists of 45 characters. Lowercase and uppercase letters, numbers and special characters.
More information about fernet_key [Documentacion Airflow - Fernet](https://airflow.apache.org/docs/apache-airflow/2.2.5/security/secrets/fernet.html)

# SSL certificates
- [workspace_name]-airee_cert
- [workspace_name]-airee_key
- [workspace_name]-airee_pem
