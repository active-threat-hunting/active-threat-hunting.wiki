This guide will walk through setting up a single syslog input on Graylog to receive logs and setting up a remote server to send logs.



### Assumptions:

1. Graylog should already be installed and running.
2. A local machine with Ansible installed and can access a remote server via SSH.
3. The remote server has an SSH user that Ansible can interface with.
4. The desired port for Graylog to listen for syslog messages is port 1514.



### Create a Graylog input:

Login to the Graylog web interface.

Go to System > Inputs.

[[https://github.com/heywoodlh/active-threat-hunting/blob/master/docs/media/graylog-input-1.png]]

Select the "Select Input" bar, choose the "Syslog UDP" option and then press "Launch Input".

[[https://github.com/heywoodlh/active-threat-hunting/blob/master/docs/media/graylog-input-2.png]]

On the next page, fill out the configuration desired. This guide will assume that the port chosen for the input is 1514.

Once created, the input should show as running after a few moments.



### Configuring Rsyslog via Ansible:

On the machine that has Ansible installed, you can use the [active-threat-hunting repository](https://github.com/heywoodlh/active-threat-hunting/) to install and configure rsyslog on remote servers to send logs surrounding authentication attempts.

```
git clone https://github.com/heywoodlh/active-threat-hunting.git && cd active-threat-hunting/ansible/blue-team-tools/logging/
```

Install the required dependencies:

```
ansible-galaxy install -r requirements.txt
```

Edit the `inventory` file: `nano inventory`

Assuming the following:
- remote server that is desired to ship logs from is at IP 192.168.1.5
- the Graylog server is at IP 192.168.1.10
- the listening on port 1514 for syslog 

the inventory file should look like this:

```
---
logging:
  hosts:
    192.168.1.5:
  vars:
    ansible_ssh_user: ansible
    ansible_ssh_private_key_file: /Users/ansible/.ssh/id_rsa
    ansible_python_interpreter: "/usr/bin/env python3"
    rsyslog_server: "192.168.1.10:1514"
```

Once the `inventory` file has the desired values, run the playbook:

```
ansible-playbook -i inventory logging.yml
```



### Verifying Logs Are Being Received:


#### Generate some logs
If using the logging playbook, SSH-ing into the remote server should generate some logs which should then be sent to the Graylog server.

There are two convenient ways to verify logs are being received by the server: 
1. Using the Graylog web interface.
2. Perform a packet capture and verify there is traffic coming in.

#### Web Interface: 
To verify logs are being received in the web interface go to:

System > Inputs > [Your Input] > Received Messages

Assuming logs are being received on that input, messages should be populating in the main search dashboard. SSH into the remote server to generate relevant logs just to be sure it has something to send.


[[https://github.com/heywoodlh/active-threat-hunting/blob/master/docs/media/graylog-input-3.png]]



#### Packet Capture:
To verify logs are hitting the server using a shell on the server, SSH into the Graylog server and issue the following command:

```
sudo tcpdump udp port 1514
```

Assuming the logs are actually getting transmitted to the server and being received, messages should start appearing in the output of the `tcpdump` command. Otherwise, it will probably just hang and have no output.



