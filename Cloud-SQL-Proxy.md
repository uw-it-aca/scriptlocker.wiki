## Steps for installing cloud-sql-proxy

### 1. Install the Cloud SDK

1.1. Install the latest SDK<br/>
https://cloud.google.com/sdk/docs/install

1.2. Initialize the SDK by running `gcloud init` and follow the application  instructions

1.3. Authenticate by running `gcloud auth login`

### 2. Install cloud-sql-proxy

2.1. Download Google’s latest cloud-sql-proxy binary release:<br/>
https://github.com/GoogleCloudPlatform/cloudsql-proxy/releases

For example, for Linux 64 bit run:<br/>
`wget https://storage.googleapis.com/cloudsql-proxy/v1.20.1/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy`<br/>
`chmod +x cloud_sql_proxy`<br/>

2.2. Move the cloud_sql_proxy executable to somewhere in your path so that it is discoverable

For example:<br/>
`mv cloud_sql_proxy /usr/local/bin/cloud_sql_proxy`<br/>

### 3. Run cloud_sql_proxy to establish a new connection to GCP

For example, the following command will establish a proxy connection to the retention-v1 Google Cloud SQL instance

`cloud_sql_proxy -instances=uwit-mci-axdd:us-west1:retention-v1=tcp:5432`

This will create a new connection socket listening on localhost:5432. Connect to this socket using the DB client / IDE of your choice (e.g. https://dbeaver.io/).