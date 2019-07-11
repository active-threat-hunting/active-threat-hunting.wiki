Use this systemd service to have `/etc/iptables.rules` reloaded on each reboot:

```
[Unit]
Description=Iptables service

[Service]
User=root
ExecStart=bash -c '/sbin/iptables-restore < /etc/iptables.rules'

[Install]
WantedBy=multi-user.target
```
