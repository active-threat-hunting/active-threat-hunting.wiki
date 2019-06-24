This guide will walk through the installation of Mozdef on a Linux server running Docker.

### Prerequisites:
If using Ansible, `python` and `python3-pip` should already by installed on the remote Linux host and a user should be pre-configured for Ansible to connect to.

If installing manually, make sure the following dependencies are installed and configured:

```
docker 
docker-compose 
git
```

### Installation:

#### Ansible:
```
git clone https://github.com/heywoodlh/active-threat-hunting.git
cd active-threat-hunting/ansible/blue-team-tools/mozdef
```

Then edit the `inventory` file as needed.

Run the ansible-playbook against your remote host with the following:

```
ansible-playbook -i inventory mozdef.yml
```


#### Manually:

```
umask 077
git clone https://github.com/mozilla/mozdef /opt/mozdef
cd /opt/mozdef/docker/compose

docker-compose build 
```


### Running Mozdef Manually:

Run the following commands after Mozdef is built:

```
cd /opt/mozdef/docker/compose

docker-compose run
```

To have it run on boot automatically using systemd, use the following systemd service file:

```
[Unit]
Description=mozdef service

[Service]
WorkingDirectory=/opt/mozdef/docker/compose
ExecStart=/usr/local/bin/docker-compose up

[Install]
WantedBy=multi-user.target
```

Place the file in `/etc/systemd/system/mozdef.service` and then run `systemctl enable --now mozdef.service`. If using the Ansible playbook, this is done automatically when the playbook is run so this isn't necessary.
