This article will walk you through some essential concepts to get started with Ansible Playbooks. As an example, we will deploy Graylog using the Ansible Playbook provided in the repository.

### Prerequisites:
A remote Ubuntu Server with Python3 installed: `sudo apt-get update && sudo apt-get install python3 python3-pip -y`

A user on the Ubuntu server that can run sudo non-interactively and is configured for passwordless SSH access (use an SSH key).

A local machine with the `ansible` package installed.


### Installation:
1. Clone the repository and `cd` into the appropriate directory on your local machine:

```
git clone https://github.com/heywoodlh/active-threat-hunting.git && cd active-threat-hunting/ansible/graylog
```


2. Edit the `inventory` file with your specific configuration. Go through each variable and make sure they are suitable for your configuration.

3. Run the `ansible-playbook` command to deploy Graylog on the remote server:

```
ansible-playbook -i inventory graylog.yml
```

4. Assuming the playbook completes without error, Graylog should be available on the remote server from the URI that was set in the `graylog_http_external_uri` variable in the `inventory` file that was edited in step 2.
