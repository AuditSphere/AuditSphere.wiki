# Minimum System Requirements
* 4 vCPU
* 8GB Ram
* 64GB SSD

[Official Elastic Stack Installation Guide](https://www.elastic.co/guide/en/elastic-stack/current/installing-elastic-stack.html)

We require only Kibana and Elasticsearch.
I will be using Ubuntu 22.04 lts for installation of elasticsearch and kibana.

# Install Elasticsearch with Debian package

## Import the Elasticsearch PGP Key

Download and install the public signing key:

```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```

## Installing from the APT repository

You may need to install the `apt-transport-https` package on Debian before proceeding:

```
sudo apt-get install apt-transport-https
```

Save the repository definition to `/etc/apt/sources.list.d/elastic-8.x.list`:

```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```

You can install the Elasticsearch Debian package with:

```
sudo apt-get update && sudo apt-get install elasticsearch
```

When installing Elasticsearch, security features are enabled and configured by default. When you install Elasticsearch, the following security configuration occurs automatically:

- Authentication and authorization are enabled, and a password is generated for the `elastic` built-in superuser.
- Certificates and keys for TLS are generated for the transport and HTTP layer, and TLS is enabled and configured with these keys and certificates.

The password and certificate and keys are output to your terminal. You can reset the password for the `elastic` user with the [`elasticsearch-reset-password`](https://www.elastic.co/guide/en/elasticsearch/reference/8.17/reset-password.html "elasticsearch-reset-password") command.

![image](https://github.com/user-attachments/assets/ce69986f-0cd4-41da-9764-66126842070a)

We recommend storing the elastic password as an environment variable in your shell. For example:

```
export ELASTIC_PASSWORD="your_password"
```

## Running Elasticsearch with `systemd`

To configure Elasticsearch to start automatically when the system boots up, run the following commands:

```
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
```

![image](https://github.com/user-attachments/assets/aa453140-247f-41a4-96b5-482e6a45552a)

Set JVM heap size in config.

```
cd /etc/elasticsearch
cp jvm.options jvm.options.d/jvm.options
nano jvm.options.d/jvm.options
```

uncomment and modify following in JVM heap size

```
from 

#-Xms4g
#-Xmx4g

to

-Xms2g
-Xmx2g
```

Elasticsearch can be started and stopped as follows:

```
sudo systemctl start elasticsearch.service
```

Check status of  elasticsearch.service

```
sudo systemctl status elasticsearch.service
```

![image](https://github.com/user-attachments/assets/8c193bad-1b55-4352-8f95-605e9c6d0b60)

## Check that Elasticsearch is running

You can test that your Elasticsearch node is running by sending an HTTPS request to port `9200` on `localhost`:

```
curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:$ELASTIC_PASSWORD https://localhost:9200
```

The call returns a response like this:

```json
{
  "name" : "Cp8oag6",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "AT69_T_DTp-1qgIJlatQqA",
  "version" : {
    "number" : "8.17.1",
    "build_type" : "tar",
    "build_hash" : "f27399d",
    "build_flavor" : "default",
    "build_date" : "2016-03-30T09:51:41.449Z",
    "build_snapshot" : false,
    "lucene_version" : "9.12.0",
    "minimum_wire_compatibility_version" : "1.2.3",
    "minimum_index_compatibility_version" : "1.2.3"
  },
  "tagline" : "You Know, for Search"
}
```

# Install Kibana with Debian package

You can install the Kibana Debian package with:

```
sudo apt-get update && sudo apt-get install kibana
```

## Configure Kibana

Edit kibana .yml

```
nano /etc/kibana/kibana.yml
```

set `server.host` to "0.0.0.0"

![[Pasted image 20250209121810.png]]
## Start Elasticsearch and generate an enrollment token for Kibana

You can then generate an enrollment token for Kibana with the [`elasticsearch-create-enrollment-token`](https://www.elastic.co/guide/en/elasticsearch/reference/8.17/create-enrollment-token.html) tool:

```
/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
```

## Run Kibana with `systemd`

To configure Kibana to start automatically when the system starts, run the following commands:

```
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
```

Kibana can be started as follows:

```
sudo systemctl start kibana.service
```

```
sudo systemctl status kibana.service
```

Output:
![Pasted image 20250209122951](https://github.com/user-attachments/assets/473f5d9d-4f4e-4a8d-8d8d-e0f6b322c308)

Extract url from the service status output. for example

```
http://<YOUR_IP>:5601/?code=<CODE>
```

Navigate to Url and enter the enrollment token to securely connect Kibana with Elasticsearch.

After entering enrollment token.

![Pasted image 20250209124109](https://github.com/user-attachments/assets/196e5d59-037f-43bd-9b2f-d89e27c0479f)

Enter Username: elastic
Password would be:

run the command in shell
```
echo $ELASTIC_PASSWORD
```
