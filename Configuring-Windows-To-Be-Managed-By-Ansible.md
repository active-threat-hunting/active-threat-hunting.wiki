### Download and run the Powershell Configuration Script:

Run the following command on the Windows host in an Admin Powershell session:

```
Powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://github.com/ansible/ansible/raw/devel/examples/scripts/ConfigureRemotingForAnsible.ps1'))"
```

This command will configure WinRM to run on the Windows host on port 5986.


### Install the pywinrm Python module on the Ansible controller:

```
sudo pip install pywinrm
```


If using Python3 on the Ansible controller:

```
sudo pip3 install pywinrm
```


### Configuring Ansible Inventory:

Use the following variables in inventory files to connect to the Windows hosts:

```
ansible_port: 5986
ansible_connection: winrm
# The following is necessary for Python 2.7.9+ when using default WinRM self-signed certificates:
ansible_winrm_server_cert_validation: ignore

# If using 'become' to elevate privileges
﻿become_method: run_as
```


### Additional Information:

https://medium.com/the-sysadmin/managing-windows-machines-with-ansible-60395445069f