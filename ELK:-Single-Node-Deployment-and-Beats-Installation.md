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

Run the following commands to restrict ports 9200 and 9300 to `localhost` so Elasticsearch isn't exposed to the network:

```
sudo iptables -A INPUT -p tcp --dport 9200 --src 127.0.0.1 -j ACCEPT
﻿﻿sudo iptables -A INPUT -p tcp --dport 9300 --src 127.0.0.1 -j ACCEPT

sudo iptables -A INPUT -p tcp --dport 9200 -j DROP
sudo iptables -A INPUT -p tcp --dport 9300 -j DROP
```

If in the future another Elasticsearch node is needed, these rules will need to be modified to allow the second Elasticsearch node.


### Beats Installation:

Beats are used to forward documents to the newly created ELK Stack so that there is something for ELK to digest.

From the root directory of the local git repository that was cloned to the local machine, `cd` into the Beats playbook in this repository:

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

__Note: This playbook deploys all the Beats in Docker containers to minimize the complication of dealing with multiple package manager. The `beats_server` variable should equal the value of the Beats input that will be available relative to the Beats Docker containers that will be deployed. If unsure, make it the IP address/hostname that you are able to access via SSH.__

Once the `inventory` file has been modified as needed, install the Ansible Galaxy role dependencies:

```
ansible-galaxy install -r requirements.yml
```

Once dependencies have installed, run the `all-beats.yml` playbook:
```
ansible-playbook -i inventory all-beats.yml
```