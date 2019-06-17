Fleetctl can be used to remotely query and configure a Fleet instance to do quick querying on the fly or as an alternative to the web interface.


### Installing Fleetctl:

Get the `fleetctl` binary from Fleet's release page: [https://github.com/kolide/fleet/releases](https://github.com/kolide/fleet/releases)

### Configuring Fleetctl:

#### Setting the Fleet URI:

```
fleetctl config set --address https://[fleet-hostname]:8080
```


#### Logging In:

```
fleetctl login
```


### Usage:

These examples will assume that the machine running `fleetctl` also has `jq` installed for parsing JSON output retrieved from Fleet.


#### Query all Ubuntu hosts for kernel information:

```
❯ fleetctl query --labels "Ubuntu Linux" --query 'select * from kernel_info;' --quiet | jq '.'
{
  "host": "ubuntu1.example.com",
  "rows": [
    {
      "arguments": "ro",
      "device": "/dev/mapper/ubuntu--vg-root",
      "host_hostname": "ubuntu1.example.com",
      "path": "/vmlinuz-4.4.0-148-generic",
      "version": "4.4.0-148-generic"
    }
  ]
}
```


#### Query a single host for kernel info but return only the hostname and kernel version:

```
fleetctl query --hosts ubuntu1.example.com --query 'select version from kernel_info;' --quiet | jq '.'
{  "host": "ubuntu1.example.com",
  "rows": [    {
      "host_hostname": "ubuntu1.example.com",
      "version": "4.15.0-51-generic"
    }
  ]
}
```

#### Query a single host for kernel info but use jq filters to retrieve only the hostname and kernel version:

```
❯ fleetctl query --hosts ubuntu1.example.com --query 'select * from kernel_info;' --quiet | jq '.host, (.rows | .[].version)'
"ubuntu1.example.com"
"4.15.0-51-generic"
```




### Additional Information:

For more examples for `fleetctl`:
[https://github.com/kolide/fleet/blob/master/docs/cli/setup-guide.md](https://github.com/kolide/fleet/blob/master/docs/cli/setup-guide.md)

For OSQuery's query syntax:
[https://osquery.readthedocs.io/en/stable/introduction/sql/](https://osquery.readthedocs.io/en/stable/introduction/sql/)