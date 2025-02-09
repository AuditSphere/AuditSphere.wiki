# Minimum System Requirements
* 2 vCPU
* 4GB Ram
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

# Configuring Kibana

We will configure kibana to receive logs from our agent.

navigate to 
```
http://<IP-Address>:5601/app/fleet/agents
```

![image](https://github.com/user-attachments/assets/469617a4-2ae7-44f0-be0e-d0388d60d80d)

Click on Add fleet Server.

It is recommended to use a separate host for running fleet server, but we will be using same host.

Set Name to `Fleet-Server-01`
Set URL to `https://<IP-Address>:8220`

![image](https://github.com/user-attachments/assets/c9621e52-14fc-4224-bbd2-4f8873f55c01)

Select "Linux tar" and copy the command.

![image](https://github.com/user-attachments/assets/77663cff-ffc6-4d8f-99e9-19fe23ee7104)

Run the command in console to configure fleet server.

![image](https://github.com/user-attachments/assets/7f24e37f-ac52-4f1d-8fc6-36ec08523a50)

![image](https://github.com/user-attachments/assets/0e510ef7-bab0-46d5-8752-0927a22b7ae1)

When fleet server is successfully installed. we ill get following prompt. Click `Continue enrolling elastic Agent`

![image](https://github.com/user-attachments/assets/5b2303db-1b53-40d6-84fd-4916773a5616)

![image](https://github.com/user-attachments/assets/562becba-a824-4abb-9ce2-61da35c52665)

![image](https://github.com/user-attachments/assets/c1096632-ff99-4b02-b8b1-ccf617d6a716)

Select windows and copy the command to run in windows PowerShell as Administrator. Add `--insecure` flag when enrolling agents or they will get an error message.

![image](https://github.com/user-attachments/assets/babdb19b-d7e1-41ba-8384-298a9174e85f)

![image](https://github.com/user-attachments/assets/95fa164f-ff75-4b1d-9e31-fc58f74c6981)

Now navigate to:

```
http://<IP-ADDRESS>:5601/app/dev_tools#/console/shell
```

click on `Clear this input` in left bottom corner.

Paste the command below and run it.

```json
POST kbn:/api/fleet/package_policies
{
  "policy_ids": [
    "6b0d82f5-6a89-4e6b-8f75-dbd7a29b6bd8"
  ],
  "package": {
    "name": "http_endpoint",
    "version": "2.3.0"
  },
  "name": "http_endpoint-1",
  "description": "",
  "namespace": "",
  "inputs": {
    "http_endpoint-http_endpoint": {
      "enabled": true,
      "streams": {
        "http_endpoint.http_endpoint": {
          "enabled": true,
          "vars": {
            "method": "POST",
            "listen_address": "localhost",
            "listen_port": 8080,
            "url": "",
            "data_stream.dataset": "auditsphere",
            "pipeline": "",
            "preserve_original_event": false,
            "include_headers": [],
            "ssl": "enabled: false\ncertificate: \"/etc/pki/client/cert.pem\"\nkey: \"/etc/pki/client/cert.key\"\n",
            "tags": [
              "forwarded"
            ]
          }
        }
      }
    }
  }
}
```
![image](https://github.com/user-attachments/assets/380dbe0a-8bbb-4409-bea5-e9e007991308)

now go to `http://localhost:8080/` on your windows file server

![image](https://github.com/user-attachments/assets/ee075db5-67cb-452e-a594-947cd14b885d)

with this setup done, you can now send logs to elastic.

We will now configure a view where you can see all your logs.

Navigate to
```
http://<IP-Address>:5601/app/discover
```

![image](https://github.com/user-attachments/assets/114e9faf-8500-49f5-8ea4-92159b777b77)

Click on `Data View` and enter `logs-auditsphere-*` then click `Explore 1 matching index`.

![image](https://github.com/user-attachments/assets/f401eb72-3d06-4f34-93ba-f5554b71f4d4)

![image](https://github.com/user-attachments/assets/8a35a405-bbec-448f-baab-061f87ac1a71)

run the following command on command prompt to create a sample log

```shell
curl -X POST -H "Content-Type: application/json" -d "{\"when\":\"1739016703.567006000\",\"who\":\"TestDomain\\user1\",\"action\":\"Removed\",\"what\":\"folder1\\sub-folder-1\\file.txt\",\"where\":\"fileserver\",\"share_name\":\"\\\\fileserver\\Shared\",\"object_type\":\"File\",\"host\":\"192.168.0.250\",\"status\":\"Success\"}" http://localhost:8080/
```

type `json.` in Search field names. You will be field names like, json.who, json.what, json.where, json.action. 

![image](https://github.com/user-attachments/assets/b25bba0a-8069-4962-8388-b551c289250e)

Drag the desired field names. Finally save the view.

![image](https://github.com/user-attachments/assets/d854bff0-6df7-4a95-8713-bccaa1a098cc)

![image](https://github.com/user-attachments/assets/b8c66f11-26bf-4b8d-a9e7-29d367e5c6af)

After saving the view. you can open it by searching its title on search bar.

![image](https://github.com/user-attachments/assets/ba93a4f6-51c1-41d0-bb63-5d02ebe1ebdc)
