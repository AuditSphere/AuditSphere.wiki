# Minimum System Requirements
* 4 vCPU
* 8GB Ram
* 64GB SSD

[Official Elastic Stack Installation Guide](https://www.elastic.co/guide/en/elastic-stack/current/installing-elastic-stack.html)

We require only Kibana and Elasticsearch.
I will be using Ubuntu 22.04 lts for installation of elasticsearch and kibana.

# Elasticsearch Installation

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

