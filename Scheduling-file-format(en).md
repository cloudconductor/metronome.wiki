Following sections describe specification of scheduling YAML.
This section use below example YAML that is used in following system.

* Load balancer x 1
* Appilcation server(Tomcat) x 1
* Database server(postgresql) x 2(include one read-replica)

Example: https://raw.githubusercontent.com/cloudconductor/metronome/master/examples/task.yml

Root nodes that is contained scheduling YAML are following 5 node.

Node name                       | Description
------------------------------- | ------------------
Environments                    | Settings for environment variables
Variables                       | Settings for local variables
Defaults                        | Default settings for task that contains Tasks
Events                          | Event order over all nodes in consul cluster
Tasks                           | Task definition that contains actual command on each node

Following sections describe individual node one by one.

Environments
====================
key: value structured variables that will be set as environment variable in metronome.

Variables
====================
key: value structured variables that will be defined as local variables over this YAML.
When some value contains `{{key}}` text, it is replaced with value that defined in this section.

And, all settings in `/etc/metronome/config.yml` will be defined with `{{config.XXXX}}` format as following list.

key                             | value
------------------------------- | ------------------
{{config.token}}                | ACL token for consul
{{config.host}}                 | Hostname for consul
{{config.port}}                 | Port for consul
{{config.protocol}}             | Protocol for consul
{{config.insecure-skip-verify}} | Skip verification for certificate of SSL when request to consul with https protocol
{{config.proxy-host}}           | Hostname for http/https proxy server (like HTTP(S)_PROXY environment variable)
{{config.proxy-port}}           | Port for http/https proxy server (like HTTP(S)_PROXY environment variable)
{{config.no-proxy}}             | Comma delimited list of hostnames or ipaddresses for disabling proxy(like NO_PROXY environment variable)
{{config.shell}}                | Path for shell command for execute operation(ex. /bin/sh)
{{config.service-manager}}      | Service manager for service operation(ex. init / systemd)
{{config.role}}                 | Comma delimited list of roles on this instance
{{config.files}}                | Comma delimited list of paths to scheduling YAML
{{config.skippable}}            | Skip task which isn't needed by anyone
{{config.debug}}                | Debug mode enabled


### ex.
```
variables:
  backup_directory: /var/cloudconductor/backups/postgresql

tasks:
  backup:
    description: Backup database on primary
    service: postgresql
    tag: master
    operations:
      - execute: |
          rm -rf {{backup_directory}}/*
          sudo -u postgres pg_basebackup -D {{backup_directory}} --xlog --verbose -h 127.0.0.1 -U replication
          chown -R amandabackup:disk {{backup_directory}}
```

----

Default
=================
Default parameter that is applied for all tasks. It can overwrite in each task node.

### ex.
```
default:
  timeout: 600
```

----

Events
==================
This section contains order of tasks over all servers when consul has received event as `ordered_tasks`.

If metronome has multiple scheduling files with `files` configuration, execute task according to the ascending order of priority number in this section.

### ex.
When consul cluster has received event `configure`, metronome will execute tasks in following order that is contained in `events`.
This section contains order of tasks without actual command on each server. A task that includes actual command will be describe next `Tasks` section.

1. Execute `register_tag` task on all database servers to decide primary or standby
2. Execute `configure` task on primary database server
3. Execute `configure` task on standby database server to replication from primary database
4. Execute `configure` task on all application servers to connect database server
5. Execute `configure` task on loadbalancer to configure reverse proxy to application servers

```
configure:
  description: Execute configure chef
  priority: 50
  ordered_tasks:
    - service: postgresql
      task: register_tag
    - service: postgresql
      tag: primary
      task: configure
    - service: postgresql
      tag: standby
      task: configure
    - service: pgpool-II
      task: configure
    - service: haproxy
      task: configure
```

### ex.
If you want to execute single task on all servers, you can use `task` instead of `ordered_tasks`

```
setup:
  description: Execute setup
  task: setup
```

----

Tasks/Operations
====================
This section contains operations that will execute on each server.

Common
------------
Common parameters can specify in any operation.
This parameter will overwrite value that is specified in `default` section

key      | required | type         | value                         | remarks
---------| -------- | --------     | ----------------------------- | ------------
timeout  | false    | number       | Seconds for timeout           |

### ex.
```
- chef:
    timeout: 2400
    run_list:
      - role[{{role}}_configure]
```

----

chef operation
------------
Execute berkshelf and chef to execute specified roles or recipes that contains `site-cookbooks` or `cookbooks` directory under the directory which has task.yml.

key      | required | type     | value                         | remarks
---------| -------- | -------- | ----------------------------- | ------------
run_list | true     | list     | List of roles or recipes      | `{{role}}` will replace role that specified in configuration

### ex.
```
- chef:
    run_list:
      - role[{{role}}_configure]
```

When role is specified with "web,ap" by configuration, `{{role}}` expand to `role[all_configure]`, `role[web_configure]` and `role[ap_configure]`

```
- chef:
    run_list:
      - role[all_configure]
      - role[web_configure]
      - role[ap_configure]
```

----

consul-event operation
-------------
Trigger new event to consul cluster.

key       | required | type         | value                         | remarks
--------- | -------- | --------     | ----------------------------- | ------------
name      | true     | string       | Event name for consul         |
filter    | false    | map          | Filtering condition for event |
  service | false    | string       |   Service name for filter     | Will filter by service name in consul catalog
  tag     | false    | string       |   Tag name for filter         | Will filter by tag name in consul catalog

service or tag format follow the [consul event](https://www.consul.io/docs/agent/http/event.html)

### ex.
```
- consul-event:
    name: configure
    filter:
      service: postgresql
      tag: primary
```

----

consul-kvs operation
---------------
Read, Write or Delete node on consul KVS.
A read value can be referenced with `{{XXX}}` format from following process because it will be defined as variable alike `variables` section.

key       | required    | type         | value                               | remarks
--------- | ----------- | --------     | ----------------------------------- | ------------
action    | true        | string       | get, put or delete                  |
key       | true        | string       | Key name for consul KVS             |
value     | conditional | string       | New value for writing               | Required for put action
name      | conditional | string       | Variable name for {{XXX}} reference | Required for get action


### ex.
```
- consul-kvs:
    action: put
    key: cloudconductor/postgresql/failover-event/lock
    value: true
```

```
- consul-kvs:
    action: get
    key: dummy/ip_address
    name: ip_address
- execute:
    script: ping {{ip_address}}
```
----

echo operation
----------------
Output specified string to stdout.

key       | required | type         | value                         | remarks
--------- | -------- | --------     | ----------------------------- | ------------
-         | true     | string       | Output string                 | Key name is omittion because this operation has single parameter

### ex.
```
- echo: dummy text
```

----

execute operation
--------------
Execute specified shell script on the shell.

key       | required | type    | value                              | remarks
--------- | -------- | ------- | ---------------------------------- | ------------
file      | false    | string  | Path of executable file            | Relative path from task.yml or absolute path
arguments | false    | list    | Arguments for executable file      | Can specify with `file` parameter
script    | false    | string  | Shell script for execution         | Can't specify with `file` parameter
output    | false    | boolean | Output stdout to metronome log     | Default: true

### ex.
```
- execute:
    output: false
    file: dummy.sh

- execute:
    script: |
      rm -rf /var/lib/pgsql/9.4/data/*
      mv {{backup_directory}}/* /var/lib/pgsql/9.4/data
      chown -R postgres:postgres /var/lib/pgsql/9.4/data
      chmod 700 /var/lib/pgsql/9.4/data
```

----

service operation
----------------
Start, stop or restart service by service manager.
Service manager can be specified(SysV init / systemd) in configuration(/etc/metronome/config.yml)

key       | required | type         | value                         | remarks
--------- | -------- | --------     | ----------------------------- | ------------
name      | true     | string       | Name of service               |
action    | true     | string       | start, stop or restart        |


### ex.
```
- service:
    name: postgresql-9.4
    action: start
```