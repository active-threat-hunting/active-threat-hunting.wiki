This guide will walk through installation of Mozdef on a Linux server.

### Prerequisites:
If using Ansible, `python` and `python3-pip` should already by installed on your Linux host.

If installing manually, make sure the following dependencies are installed and configured:

```
docker 
docker-compose 
git
```

### Installation:

#### Ansible:


```
sudo su -

umask 077
git clone https://github.com/mozilla/mozdef /opt/mozdef
cd /opt/mozdef/docker/compose

docker-compose build 
```


### Running Mozdef:

You can run mozdef one time with the following commands after it is built:

```
sudo su -

cd /opt/mozdef/docker/compose

docker-compose run
```

If you would rather have it run on boot using systemd, you can use the following systemd service file:

```
[Unit]
Description=mozdef service

[Service]
WorkingDirectory=/opt/mozdef/docker/compose
ExecStart=/usr/local/bin/docker-compose up

[Install]
WantedBy=multi-user.target
```

Place the file in `/etc/systemd/system/mozdef.service` and then run `systemctl enable --now mozdef.service`.
