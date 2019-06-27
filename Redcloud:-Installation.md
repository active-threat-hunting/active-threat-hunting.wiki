This guide walks through installing RedCloud on Ubuntu 18.04.

### Installation:

#### Install Docker CE and Docker Compose:

[﻿﻿https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

```
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common -y


curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io docker-ce
sudo systemctl enable --now docker.service

sudo usermod -aG docker "$USER"
```

Logout and log back in to be able to run the `docker` command without `sudo`:
```
docker ps
```

#### Install Dependencies:

In case Python3 or git isn't installed:
```
sudo apt-get update && sudo apt-get install python3 git -y
```


#### Install Redcloud:

```
git clone https://github.com/khast3x/Redcloud
cd Redcloud

python3 redcloud.py
```

Select the prompt for a local installation.


Go to the links that output after the installation is successful.