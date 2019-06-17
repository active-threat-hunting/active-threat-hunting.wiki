This article will walk you through some essential concepts to get started with Ansible Playbooks. As an example, we will deploy Graylog using the Ansible Playbook provided in the repository.

### Prerequisites:
A remote Debian/Ubuntu server with Python3 and Pip3 installed: 
```
sudo apt-get update && sudo apt-get install python3 python3-pip -y
```

A user on the server that can run sudo non-interactively and is configured for passwordless SSH access (use an SSH key).

A local machine with the `ansible` package installed.


### Installation:
1. Clone the repository and `cd` into the appropriate directory on your local machine:

```
git clone https://github.com/heywoodlh/active-threat-hunting.git && cd active-threat-hunting/ansible/blue-team-tools/graylog
```

2. Install the roles that the Graylog playbook depends on:

```
ansible-galaxy install -r requirements.yml
```

3. Edit the `inventory` file with your specific configuration. Go through each variable and make sure they are suitable for your configuration.

4. Run the `ansible-playbook` command to deploy Graylog on the remote server:

```
ansible-playbook -i inventory graylog.yml
```

5. Assuming the playbook completes without error, Graylog should be available on port 9000 on the remote host.
