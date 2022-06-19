Table Of Contents

* [Default MongoDB config file](#default-mongodb-config-file)
* [Directory Per DB](#directory-per-db)
* [Max Incoming Connections](#max-incoming-connections)
* [Process Management](#process-management)
* [Replication](#replication)
* [Sharding](#sharding)

# Default MongoDB config file

```bash

lyes-s ( ◥◣_◢◤ ) ~/Documents/learning-mongo $ docker exec -it mongodb sh

> cat /etc/mongod.conf.orig

# mongod.conf

# for documentation of all options, see:
# http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1


# how the process runs
processManagement:
  timeZoneInfo: /usr/share/zoneinfo

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:

```
# Directory Per DB

When true, MongoDB uses a separate directory to store data for each database. The directories are under the storage.dbPath directory, and each subdirectory name corresponds to the database name.

The storage.directoryPerDB setting is available only for mongod.

```bash

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
  directoryPerDB: true
```

# Max Incoming Connections

The maximum number of simultaneous connections that mongos or mongod will accept. This setting has no effect if it is higher than your operating system's configured maximum connection tracking threshold. Default : 65536 

```bash

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1
  maxIncomingConnections: 65536

```

# Process Management

## Fork

Enable a daemon mode that runs the mongos or mongod process in the background. By default mongos or mongod does not run as a daemon: typically you will run mongos or mongod as a daemon, either by using [processManagement.fork](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-processManagement.fork) or by using a controlling process that handles the daemonization process (e.g. as with upstart and systemd). Default : false

```bash

# how the process runs
processManagement:
  fork: true
  timeZoneInfo: /usr/share/zoneinfo

```

# Replication

## Replica Sets

A replica set is a group of MongoDB servers, called nodes, containing an identical copy of the data. If one of the servers fails, the other two will pick up the load while the crashed one restarts. [ [1] ](https://www.mongodb.com/compatibility/deploying-a-mongodb-cluster-with-docker)

More Information : [ [2] ](https://www.mongodb.com/docs/manual/replication/)

```bash

# Replica
replication:
  replSetName: cookerSet

```

# Sharding

Sharding is a method for distributing data across multiple machines. MongoDB uses sharding to support deployments with very large data sets and high throughput operations. MongoDB supports horizontal scaling through sharding. [ [3] ](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-sharding) 

More Information [[4]](https://www.mongodb.com/docs/manual/tutorial/deploy-shard-cluster/)

```bash

sharding:
  clusterRole: configsvr

```
