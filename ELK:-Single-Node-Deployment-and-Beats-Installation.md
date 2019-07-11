This guide will walk through the steps required to deploy ELK (Elasticsearch + Logstash + Kibana) Stack using the [ansible playbooks in this repository](https://github.com/heywoodlh/active-threat-hunting/tree/master/ansible/blue-team-tools/elk). 

### Prerequisites:

The assumptions made in this example deployment:

- [A user has been configured for Ansible to interface with](https://github.com/heywoodlh/active-threat-hunting/wiki/Ansible:-Configuring-an-Ubuntu-Server-To-Be-Managed-By-Ansible).
- [Your control node has Ansible installed](﻿https://github.com/heywoodlh/active-threat-hunting/wiki/Ansible:-Install-Ansible-Package-on-Control-Node). The control node will be referred to as the "local machine" in this guide.
- Remote Server Configuration:

	Ubuntu 18.04

	8 GB of RAM

	3 vCPU

    IP: 192.168.1.5

	Username: ansible

	SSH Key (on local machine): `/home/ansible/.ssh/id_rsa`

	Passwordless `sudo` authentication has been configured for `ansible` user on remote server.

### ELK Installation:

On your local machine, `git clone` the [active-threat-hunting repository](https://github.com/heywoodlh/active-threat-hunting] and `cd` into the appropriate directory:

```
git clone https://github.com/heywoodlh/active-threat-hunting.git
cd active-threat-hunting/ansible/blue-team-tools/elk/
```

Edit the `inventory` file with the appropriate configuration for your setup. For our example deployment, this is what it would look like (without the default ports modified):

```
---
elk:
  hosts:
    192.168.1.5:
  vars:
    ansible_ssh_user: ansible
    ansible_ssh_private_key_file: /home/ansible/.ssh/id_rsa
    ansible_python_interpreter: "/usr/bin/env python3"
    elk_uri: "192.168.1.5"
    elk_version_tag: "7.2.0"
    elk_system_user: "elk-docker"
    elk_system_user_uid: 3150
    elasticsearch_rest_port: 9200
    elasticsearch_com_port: 9300
    kibana_http_port: 5601
    logstash_syslog_port: 1514
    logstash_beats_port: 5044
    logstash_netflow_port: 9995
```

Once the `inventory` file has been modified as needed, install the Ansible Galaxy role dependencies:
```
ansible-galaxy install -r requirements.yml
```

Once dependencies have installed, run the `elk.yml` playbook:
```
ansible-playbook -i inventory elk.yml
```

Upon completion, Kibana should be available at http://192.168.1.5:5601. Elasticsearch will also be exposed to the network on ports 9200 and 9300.


### Beats Installation:

__Repeat the Beats installation on hosts as needed.__

Beats are used to forward documents to the newly created ELK Stack so that there is something for ELK to digest.

From the root directory of the local git repository that was cloned to the local machine, `cd` into the Beats playbook directory in this repository:

```
cd ansible/blue-team-tools/logging/beats/
```

The following steps assume that you want to install all the [Beats by Elastic](https://www.elastic.co/products/beats) onto the same remote server running ELK.

Edit the `inventory` file to reflect your configurations. This is what it would look like for the example configuration:

```
---
logging:
  hosts:
    192.168.1.5:
  vars:
    ansible_ssh_user: ansible
    ansible_ssh_private_key_file: /home/ansible/.ssh/id_rsa
    ansible_python_interpreter: "/usr/bin/env python3"
    beats_server: "192.168.1.5:5044"
    beats_version_tag: "7.2.0"
```

__Note: This playbook deploys all the Beats in Docker containers to minimize the complication of dealing with multiple package managers. The `beats_server` variable should equal the value of the Beats input that will be available relative to the Beats Docker containers that will be deployed. If unsure, make it the IP address/hostname that you are able to access via SSH.__

Once the `inventory` file has been modified as needed, install the Ansible Galaxy role dependencies:
```
ansible-galaxy install -r requirements.yml
```

Once dependencies have installed, run the `all-beats.yml` playbook:
```
ansible-playbook -i inventory all-beats.yml
```


### ELK Configuration for Beats:

__This only needs to run against the ELK host once.__

Beats have the ability to configure Elasticsearch and Kibana, in order to more effectively digest the documents received from Beats.

From the root directory of the local git repository that was cloned to the local machine, `cd` into the elk-setup playbook directory in this repository:

```
cd ansible/blue-team-tools/logging/beats/elk-setup
```

The following steps assume that you want to configure ELK by hooking into the Beats onto the same remote server running ELK.


#### Configure Elasticsearch:
Edit the `elasticsearch-inventory` file to reflect your configurations. This is what it would look like for the example configuration:

```
---
logging:
  hosts:
    192.168.1.5:
  vars:
    ansible_ssh_user: ansible
    ansible_ssh_private_key_file: /home/ansible/.ssh/id_rsa
    ansible_python_interpreter: "/usr/bin/env python3"
    elasticsearch_server: "192.168.1.5:9200"
```

__Note: This playbook assumes the host is running all the Beats in Docker containers. The `elasticsearch_server` variable should equal the value of the Elasticsearch URI that will be available relative to the Beats Docker containers that will be deployed. If unsure, make it the IP address/hostname that you are able to access via SSH.__

Once the `inventory` file has been modified as needed, install the Ansible Galaxy role dependencies:
```
ansible-galaxy install -r requirements.yml
```

Once dependencies have installed, run the `elasticsearch-setup.yml` playbook:
```
ansible-playbook -i elasticsearch-inventory elasticsearch-setup.yml
```

#### Configure Kibana:
Edit the `kibana-inventory` file to reflect your configurations. This is what it would look like for the example configuration:

```
---
logging:
  hosts:
    192.168.1.5:
  vars:
    ansible_ssh_user: ansible
    ansible_ssh_private_key_file: /home/ansible/.ssh/id_rsa
    ansible_python_interpreter: "/usr/bin/env python3"
    kibana_server: "192.168.1.5:5601"
```

__Note: This playbook assumes the host is running all the Beats in Docker containers. The `kibana_server` variable should equal the value of the kibana URI that will be available relative to the Beats Docker containers that will be deployed. If unsure, make it the IP address/hostname that you are able to access via SSH.__

Once the `inventory` file has been modified as needed, install the Ansible Galaxy role dependencies:
```
ansible-galaxy install -r requirements.yml
```

Once dependencies have installed, run the `kibana-setup.yml` playbook:
```
ansible-playbook -i kibana-inventory kibana-setup.yml
```

### Secure Kibana's Web Interface:
__Playbooks were not written for this step as it's not optimal for every situation. This will require manual installation and configuration on the remote server preferably over SSH.__

SSH into the remote server and run the following commands there.

Create a self-signed SSL certificate:
```
sudo mkdir -p /etc/nginx/ssl/
sudo chmod 700 /etc/nginx/ssl/

sudo openssl req -x509 -newkey rsa:4096 -nodes -keyout /etc/nginx/ssl/kibana-server.key -out /etc/nginx/ssl/kibana-server.cert -days 365
```

Then generate an `.htpasswd` file (replace `your-username` with your desired username):

```
sudo apt-get update && sudo apt-get install apache2-utils -y

sudo htpasswd -c /etc/nginx/ssl/.htpasswd [your-username]
```

Then, install Nginx:
```
sudo apt-get update && sudo apt-get install nginx -y
```

Remove the default Nginx configuration that was just installed:
```
sudo rm /etc/nginx/sites-enabled/default
```

Create a new Kibana configuration in `/etc/nginx/sites-available/kibana` with the following configuration (replacing `server_name` directive with your own configuration):
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;
  server_name 192.168.1.5;
  return 301 https://$host$request_uri;
}

server {
  listen 443 ssl;
  server_name 192.168.1.5;

  location / {
    proxy_pass http://localhost:5601;
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/ssl/.htpasswd;
  }
  ssl_certificate /etc/nginx/ssl/kibana-server.cert;
  ssl_certificate_key /etc/nginx/ssl/kibana-server.key;
}
```

Ensure the Nginx user can access the newly created files:
```
sudo chown -R www-data:www-data /etc/nginx/ssl/
```

Enable the new configuration and restart Nginx:

```
sudo ln -s /etc/nginx/sites-available/kibana /etc/nginx/sites-enabled/kibana

sudo systemctl restart nginx.service
sudo systemctl enable nginx.service
```

Now Kibana will be available on https://192.168.1.5.


### Conclusion:

Assuming all of the above commands were correctly run and didn't have any errors the ELK Stack should be receiving data and intelligently digesting the information. View the digested information via Kibana.


### Additional Configurations:

If using ports 80 and 443 to serve Kibana via HTTP(S), you should probably restrict it to only be accessible from localhost. This can be done using `iptables`:
```
sudo iptables -A FORWARD -p tcp --dport 5601 --src 127.0.0.1 -j ACCEPT

sudo iptables -A FORWARD -p tcp --dport 5601 -j DROP
```

Run the following commands to restrict ports 9200 and 9300 to `localhost` so Elasticsearch isn't exposed to the network:
```
sudo iptables -A FORWARD -p tcp --dport 9200 --src 127.0.0.1 -j ACCEPT
﻿﻿sudo iptables -A FORWARD -p tcp --dport 9300 --src 127.0.0.1 -j ACCEPT

sudo iptables -A FORWARD -p tcp --dport 9200 -j DROP
sudo iptables -A FORWARD -p tcp --dport 9300 -j DROP
```

If in the future another Elasticsearch node is needed, these rules will need to be modified to allow the second Elasticsearch node.