### Steps for installing cloud-sql-proxy

**1. Install the Cloud SDK**

&nbsp;&nbsp;&nbsp;&nbsp;1.1. Install the latest SDK:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://cloud.google.com/sdk/docs/install

&nbsp;&nbsp;&nbsp;&nbsp;1.2. Initialize the SDK by running `gcloud init` and follow the application  instructions

&nbsp;&nbsp;&nbsp;&nbsp;1.3. Authenticate by running `gcloud auth login`

**2. Install cloud-sql-proxy**

&nbsp;&nbsp;&nbsp;&nbsp;2.1. Download Google’s latest cloud-sql-proxy binary release:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://github.com/GoogleCloudPlatform/cloudsql-proxy/releases

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For example, for Linux 64 bit run:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`wget https://storage.googleapis.com/cloudsql-proxy/v1.20.1/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`chmod +x cloud_sql_proxy`<br/>

&nbsp;&nbsp;&nbsp;&nbsp;2.2. Move the cloud_sql_proxy executable to somewhere in your path so that it is discoverable:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For example:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mv cloud_sql_proxy /usr/local/bin/cloud_sql_proxy`<br/>

**3. Run the cloud_sql_proxy command to establish a new connection to the remote host**

For example, the following command will establish a proxy connection to the retention-v1 Google Cloud SQL instance.

`cloud_sql_proxy -instances=uwit-mci-axdd:us-west1:retention-v1=tcp:5432`

This will create a new connection socket listening on localhost:5432. Connect to this socket using the DB client / IDE of your choice (e.g. https://dbeaver.io/).