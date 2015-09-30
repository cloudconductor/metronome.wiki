How to setup metronome
--------------------
### Download
Download metronome from below URL to /opt/metronome or somewhere.

* Linux: http://download.cloudconductor.org/tools/metronome-0.1.0

### Install
Install metronome as service by following command.

```
$ chmod a+x /opt/metronome
$ sudo /opt/metronome install
```

### Create configuration for metronome
Create `/etc/metronome/config.yml` with your configuration.

Example: https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/config.yml

key                  | value
-------------------- | ------------------
token                | ACL token for consul
host                 | Hostname for consul
port                 | Port for consul
protocol             | Protocol for consul
insecure-skip-verify | Skip verification for certificate of SSL when request to consul with https protocol
proxy-host           | Hostname for http/https proxy server (like HTTP(S)_PROXY environment variable)
proxy-port           | Port for http/https proxy server (like HTTP(S)_PROXY environment variable)
no-proxy             | Comma delimited list of hostnames or ipaddresses for disabling proxy(like NO_PROXY environment variable)
shell                | Path for shell command for execute operation(ex. /bin/sh)
service-manager      | Service manager for service operation(ex. init / systemd)
role                 | Comma delimited list of roles on this instance
files                | Comma delimited list of paths to scheduling YAML
skippable            | Skip task which isn't needed by anyone. If skippable is false, it task will be fail after short timeout.
debug                | Debug mode enabled

### Create scheduling file

Example: https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/task.yml

Please show detail in [[Scheduling file format(en)]] page.
