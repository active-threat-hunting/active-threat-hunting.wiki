This article will walk through an example configuration for Ubuntu Server for server-side preparation to be managed by Ansible. 

_Note: This is just a basic, general configuration and is not using security best practices. It is intended to get users on their feet to start using Ansible to manage servers, but should not be considered a comprehensive guide. Additional security controls should be considered and used based on the needs of the organization or user that will be using Ansible._


## Auto Setup:

Edit and use the [create-ansible-user.sh script](https://raw.githubusercontent.com/heywoodlh/active-threat-hunting/master/ansible/resources/create-ansible-user.sh) available in the [ansible/resources](https://github.com/heywoodlh/active-threat-hunting/tree/master/ansible/resources) directory.

Run the script on the remote server that will be managed by Ansible.


## Manual Setup:

The following commands should be run on the server as a regular `sudo` user.

### Set Variables:

```
ANSIBLE_USER="ansible"
SUDO_FILE='/etc/sudoers.d/ansible'
SSH_PUBLIC_KEY='[your public SSH key]'

ANSIBLE_USER_HOME="/home/$ANSIBLE_USER"
```


### Install Python3 Dependencies for Ansible:

```
sudo apt-get -qq update; sudo apt-get -qq install python3 python3-pip -y
```

### Create the Ansible User (Without a Password):

```
sudo adduser --disabled-password --quiet --gecos "" "$ANSIBLE_USER"
```

### Allow Ansible to `sudo` Without Password:

```
echo "$ANSIBLE_USER ALL=NOPASSWD: ALL" | sudo tee -a "$SUDO_FILE" 
```

### Add Your Public SSH Key to the Ansible User's Authorized Key File:

```
sudo mkdir -p "$ANSIBLE_USER_HOME/.ssh/"
echo "$SSH_PUBLIC_KEY" | sudo tee -a "$ANSIBLE_USER_HOME/.ssh/authorized_keys"
sudo chmod 700 "$ANSIBLE_USER_HOME/.ssh/"
sudo chmod 600 "$ANSIBLE_USER_HOME/.ssh/authorized_keys"
sudo chown "$ANSIBLE_USER" "$ANSIBLE_USER_HOME/.ssh/"
sudo chown "$ANSIBLE_USER" "$ANSIBLE_USER_HOME/.ssh/authorized_keys"
``` 