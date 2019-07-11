Use this systemd service to have `/etc/iptables.rules` reloaded on each reboot:

```
[Unit]
Description=Iptables service

[Service]
User=root
ExecStart=/sbin/iptables-restore -n /etc/iptables.rules

[Install]
WantedBy=multi-user.target
```
