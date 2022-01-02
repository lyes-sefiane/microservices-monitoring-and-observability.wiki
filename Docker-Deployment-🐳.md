**Table Of Contents**
* [Bash Script Executable](#bash-script-executable)
* [Docker Compose UP](#docker-compose-up)
  * [PostgreSQL](#potsgresql)
  * [Flyway](#flyway)
  * [Network Device Inventory](#network-device-inventory)


# Bash Script Executable

```bash

mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ chmod +x deployment-script

```

# Docker Compose UP

```bash
mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ ./network-device-inventory-docker-deployment-script

███╗   ██╗███████╗████████╗██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗    ██████╗ ███████╗██╗   ██╗██╗ ██████╗███████╗    ██╗███╗   ██╗██╗   ██╗███████╗███╗   ██╗████████╗ ██████╗ ██████╗ ██╗   ██╗
████╗  ██║██╔════╝╚══██╔══╝██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝    ██╔══██╗██╔════╝██║   ██║██║██╔════╝██╔════╝    ██║████╗  ██║██║   ██║██╔════╝████╗  ██║╚══██╔══╝██╔═══██╗██╔══██╗╚██╗ ██╔╝
██╔██╗ ██║█████╗     ██║   ██║ █╗ ██║██║   ██║██████╔╝█████╔╝     ██║  ██║█████╗  ██║   ██║██║██║     █████╗      ██║██╔██╗ ██║██║   ██║█████╗  ██╔██╗ ██║   ██║   ██║   ██║██████╔╝ ╚████╔╝
██║╚██╗██║██╔══╝     ██║   ██║███╗██║██║   ██║██╔══██╗██╔═██╗     ██║  ██║██╔══╝  ╚██╗ ██╔╝██║██║     ██╔══╝      ██║██║╚██╗██║╚██╗ ██╔╝██╔══╝  ██║╚██╗██║   ██║   ██║   ██║██╔══██╗  ╚██╔╝
██║ ╚████║███████╗   ██║   ╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗    ██████╔╝███████╗ ╚████╔╝ ██║╚██████╗███████╗    ██║██║ ╚████║ ╚████╔╝ ███████╗██║ ╚████║   ██║   ╚██████╔╝██║  ██║   ██║
╚═╝  ╚═══╝╚══════╝   ╚═╝    ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝    ╚═════╝ ╚══════╝  ╚═══╝  ╚═╝ ╚═════╝╚══════╝    ╚═╝╚═╝  ╚═══╝  ╚═══╝  ╚══════╝╚═╝  ╚═══╝   ╚═╝    ╚═════╝ ╚═╝  ╚═╝   ╚═╝

                                                    ██████╗ ███████╗██████╗ ██╗      ██████╗ ██╗   ██╗███╗   ███╗███████╗███╗   ██╗████████╗
                                                    ██╔══██╗██╔════╝██╔══██╗██║     ██╔═══██╗╚██╗ ██╔╝████╗ ████║██╔════╝████╗  ██║╚══██╔══╝
                                                    ██║  ██║█████╗  ██████╔╝██║     ██║   ██║ ╚████╔╝ ██╔████╔██║█████╗  ██╔██╗ ██║   ██║
                                                    ██║  ██║██╔══╝  ██╔═══╝ ██║     ██║   ██║  ╚██╔╝  ██║╚██╔╝██║██╔══╝  ██║╚██╗██║   ██║
                                                    ██████╔╝███████╗██║     ███████╗╚██████╔╝   ██║   ██║ ╚═╝ ██║███████╗██║ ╚████║   ██║
                                                    ╚═════╝ ╚══════╝╚═╝     ╚══════╝ ╚═════╝    ╚═╝   ╚═╝     ╚═╝╚══════╝╚═╝  ╚═══╝   ╚═╝

Linux : Hi 😊 ! please make a selection.

1) Docker Compose Up
2) quit
#? 1
Docker Compose Up ...
Pulling network-device-inventory ... done
Creating network "deployment_microservice" with the default driver
Creating volume "deployment_pgdata" with default driver
Creating postgreSQL ... done
Creating network-device-inventory ... done
Creating flyway                   ... done


```
```bash
mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ docker container ls -a
CONTAINER ID   IMAGE                                      COMMAND                  CREATED          STATUS                              PORTS                                       NAMES
44a071d1c9c5   flyway/flyway:latest                       "flyway -locations=f…"   25 minutes ago   Exited (0) 25 minutes ago                                                       flyway
26469081be1d   lsefiane/network-device-inventory:latest   "java -jar network-d…"   25 minutes ago   Up 25 minutes (healthy)             0.0.0.0:8080->8080/tcp, :::8080->8080/tcp   network-device-inventory
408281d1290e   postgres:latest                            "docker-entrypoint.s…"   25 minutes ago   Up 25 minutes (healthy)             0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   postgreSQL
```
## postgreSQL

```bash
mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ docker logs postgreSQL
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.utf8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/data ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Etc/UTC
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
initdb: warning: enabling "trust" authentication for local connections
You can change this by editing pg_hba.conf or using the option -A, or
--auth-local and --auth-host, the next time you run initdb.
syncing data to disk ... ok


Success. You can now start the database server using:

    pg_ctl -D /var/lib/postgresql/data -l logfile start

waiting for server to start....2022-01-01 18:43:48.014 UTC [48] LOG:  starting PostgreSQL 14.1 (Debian 14.1-1.pgdg110+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 10.2.1-6) 10.2.1 20210110, 64-bit
2022-01-01 18:43:48.020 UTC [48] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2022-01-01 18:43:48.032 UTC [49] LOG:  database system was shut down at 2022-01-01 18:43:47 UTC
2022-01-01 18:43:48.039 UTC [48] LOG:  database system is ready to accept connections
 done
server started
CREATE DATABASE


/usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/*

2022-01-01 18:43:48.435 UTC [48] LOG:  received fast shutdown request
waiting for server to shut down....2022-01-01 18:43:48.440 UTC [48] LOG:  aborting any active transactions
2022-01-01 18:43:48.442 UTC [48] LOG:  background worker "logical replication launcher" (PID 55) exited with exit code 1
2022-01-01 18:43:48.443 UTC [50] LOG:  shutting down
2022-01-01 18:43:48.470 UTC [48] LOG:  database system is shut down
 done
server stopped

PostgreSQL init process complete; ready for start up.

2022-01-01 18:43:48.554 UTC [1] LOG:  starting PostgreSQL 14.1 (Debian 14.1-1.pgdg110+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 10.2.1-6) 10.2.1 20210110, 64-bit
2022-01-01 18:43:48.555 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
2022-01-01 18:43:48.556 UTC [1] LOG:  listening on IPv6 address "::", port 5432
2022-01-01 18:43:48.563 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2022-01-01 18:43:48.571 UTC [62] LOG:  database system was shut down at 2022-01-01 18:43:48 UTC
2022-01-01 18:43:48.577 UTC [1] LOG:  database system is ready to accept connections
```

## Flyway

```bash
Flyway is up to date
Flyway Community Edition 8.3.0 by Redgate
Database: jdbc:postgresql://postgres:5432/network_device_inventory (PostgreSQL 14.1)
Successfully validated 1 migration (execution time 00:00.021s)
Creating Schema History table "public"."flyway_schema_history" ...
Current version of schema "public": << Empty Schema >>
Migrating schema "public" to version "1 - init"
Successfully applied 1 migration to schema "public", now at version v1 (execution time 00:00.051s)
```

## Network Device Inventory

```bash
mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ docker logs network-device-inventory

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.6.2)

2022-01-01 20:03:30.893  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : Starting NetworkDeviceInventoryApplication v0.0.1-SNAPSHOT using Java 11.0.13 on 9fc436823b5b with PID 1 (/network-device-inventory-service/network-device-inventory.jar started by root in /network-device-inventory-service)
2022-01-01 20:03:30.895  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : The following profiles are active: prod
2022-01-01 20:03:32.906  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2022-01-01 20:03:32.964  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 48 ms. Found 1 JPA repository interfaces.
2022-01-01 20:03:33.540  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2022-01-01 20:03:33.550  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2022-01-01 20:03:33.551  INFO 1 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.56]
2022-01-01 20:03:33.602  INFO 1 --- [           main] o.a.c.c.C.[.[.[/inventory/api]           : Initializing Spring embedded WebApplicationContext
2022-01-01 20:03:33.602  INFO 1 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 2625 ms
2022-01-01 20:03:33.872  INFO 1 --- [           main] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2022-01-01 20:03:33.912  INFO 1 --- [           main] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 5.6.3.Final
2022-01-01 20:03:34.055  INFO 1 --- [           main] o.hibernate.annotations.common.Version   : HCANN000001: Hibernate Commons Annotations {5.1.2.Final}
2022-01-01 20:03:34.079 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration boolean -> org.hibernate.type.BooleanType@3044e9c7
2022-01-01 20:03:34.079 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration boolean -> org.hibernate.type.BooleanType@3044e9c7
2022-01-01 20:03:34.079 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Boolean -> org.hibernate.type.BooleanType@3044e9c7
2022-01-01 20:03:34.079 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration numeric_boolean -> org.hibernate.type.NumericBooleanType@49096b06
2022-01-01 20:03:34.079 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration true_false -> org.hibernate.type.TrueFalseType@5d05ef57
2022-01-01 20:03:34.080 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration yes_no -> org.hibernate.type.YesNoType@23eee4b8
2022-01-01 20:03:34.080 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte -> org.hibernate.type.ByteType@40226788
2022-01-01 20:03:34.080 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte -> org.hibernate.type.ByteType@40226788
2022-01-01 20:03:34.081 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Byte -> org.hibernate.type.ByteType@40226788
2022-01-01 20:03:34.081 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration character -> org.hibernate.type.CharacterType@23cd4ff2
2022-01-01 20:03:34.081 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration char -> org.hibernate.type.CharacterType@23cd4ff2
2022-01-01 20:03:34.081 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Character -> org.hibernate.type.CharacterType@23cd4ff2
2022-01-01 20:03:34.082 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration short -> org.hibernate.type.ShortType@400d912a
2022-01-01 20:03:34.082 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration short -> org.hibernate.type.ShortType@400d912a
2022-01-01 20:03:34.082 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Short -> org.hibernate.type.ShortType@400d912a
2022-01-01 20:03:34.083 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration integer -> org.hibernate.type.IntegerType@3e6f3bae
2022-01-01 20:03:34.083 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration int -> org.hibernate.type.IntegerType@3e6f3bae
2022-01-01 20:03:34.083 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Integer -> org.hibernate.type.IntegerType@3e6f3bae
2022-01-01 20:03:34.084 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration long -> org.hibernate.type.LongType@73d69c0f
2022-01-01 20:03:34.084 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration long -> org.hibernate.type.LongType@73d69c0f
2022-01-01 20:03:34.084 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Long -> org.hibernate.type.LongType@73d69c0f
2022-01-01 20:03:34.085 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration float -> org.hibernate.type.FloatType@4a31c2ee
2022-01-01 20:03:34.085 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration float -> org.hibernate.type.FloatType@4a31c2ee
2022-01-01 20:03:34.085 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Float -> org.hibernate.type.FloatType@4a31c2ee
2022-01-01 20:03:34.086 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration double -> org.hibernate.type.DoubleType@31ff1390
2022-01-01 20:03:34.086 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration double -> org.hibernate.type.DoubleType@31ff1390
2022-01-01 20:03:34.086 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Double -> org.hibernate.type.DoubleType@31ff1390
2022-01-01 20:03:34.086 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration big_decimal -> org.hibernate.type.BigDecimalType@5a4c638d
2022-01-01 20:03:34.086 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.math.BigDecimal -> org.hibernate.type.BigDecimalType@5a4c638d
2022-01-01 20:03:34.087 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration big_integer -> org.hibernate.type.BigIntegerType@267bbe1a
2022-01-01 20:03:34.087 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.math.BigInteger -> org.hibernate.type.BigIntegerType@267bbe1a
2022-01-01 20:03:34.088 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration string -> org.hibernate.type.StringType@5a101b1c
2022-01-01 20:03:34.088 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.String -> org.hibernate.type.StringType@5a101b1c
2022-01-01 20:03:34.088 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration nstring -> org.hibernate.type.StringNVarcharType@29f0802c
2022-01-01 20:03:34.088 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ncharacter -> org.hibernate.type.CharacterNCharType@60f2e0bd
2022-01-01 20:03:34.089 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration url -> org.hibernate.type.UrlType@57bd2029
2022-01-01 20:03:34.089 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.net.URL -> org.hibernate.type.UrlType@57bd2029
2022-01-01 20:03:34.089 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Duration -> org.hibernate.type.DurationType@6d64b553
2022-01-01 20:03:34.089 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.Duration -> org.hibernate.type.DurationType@6d64b553
2022-01-01 20:03:34.090 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Instant -> org.hibernate.type.InstantType@6eafb10e
2022-01-01 20:03:34.090 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.Instant -> org.hibernate.type.InstantType@6eafb10e
2022-01-01 20:03:34.091 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalDateTime -> org.hibernate.type.LocalDateTimeType@2873d672
2022-01-01 20:03:34.091 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalDateTime -> org.hibernate.type.LocalDateTimeType@2873d672
2022-01-01 20:03:34.092 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalDate -> org.hibernate.type.LocalDateType@4303b7f0
2022-01-01 20:03:34.092 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalDate -> org.hibernate.type.LocalDateType@4303b7f0
2022-01-01 20:03:34.092 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalTime -> org.hibernate.type.LocalTimeType@5c41d037
2022-01-01 20:03:34.092 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalTime -> org.hibernate.type.LocalTimeType@5c41d037
2022-01-01 20:03:34.093 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration OffsetDateTime -> org.hibernate.type.OffsetDateTimeType@4642b71d
2022-01-01 20:03:34.093 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.OffsetDateTime -> org.hibernate.type.OffsetDateTimeType@4642b71d
2022-01-01 20:03:34.094 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration OffsetTime -> org.hibernate.type.OffsetTimeType@69c6161d
2022-01-01 20:03:34.094 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.OffsetTime -> org.hibernate.type.OffsetTimeType@69c6161d
2022-01-01 20:03:34.095 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ZonedDateTime -> org.hibernate.type.ZonedDateTimeType@6ef7623
2022-01-01 20:03:34.095 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.ZonedDateTime -> org.hibernate.type.ZonedDateTimeType@6ef7623
2022-01-01 20:03:34.096 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration date -> org.hibernate.type.DateType@7ed9ae94
2022-01-01 20:03:34.096 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Date -> org.hibernate.type.DateType@7ed9ae94
2022-01-01 20:03:34.096 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration time -> org.hibernate.type.TimeType@3122b117
2022-01-01 20:03:34.097 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Time -> org.hibernate.type.TimeType@3122b117
2022-01-01 20:03:34.097 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration timestamp -> org.hibernate.type.TimestampType@6fe46b62
2022-01-01 20:03:34.097 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Timestamp -> org.hibernate.type.TimestampType@6fe46b62
2022-01-01 20:03:34.097 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Date -> org.hibernate.type.TimestampType@6fe46b62
2022-01-01 20:03:34.099 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration dbtimestamp -> org.hibernate.type.DbTimestampType@61e45f87
2022-01-01 20:03:34.100 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar -> org.hibernate.type.CalendarType@5491f68b
2022-01-01 20:03:34.100 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Calendar -> org.hibernate.type.CalendarType@5491f68b
2022-01-01 20:03:34.100 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.GregorianCalendar -> org.hibernate.type.CalendarType@5491f68b
2022-01-01 20:03:34.101 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar_date -> org.hibernate.type.CalendarDateType@45394b31
2022-01-01 20:03:34.102 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar_time -> org.hibernate.type.CalendarTimeType@5bb3131b
2022-01-01 20:03:34.103 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration locale -> org.hibernate.type.LocaleType@2a037324
2022-01-01 20:03:34.103 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Locale -> org.hibernate.type.LocaleType@2a037324
2022-01-01 20:03:34.103 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration currency -> org.hibernate.type.CurrencyType@5bb8f9e2
2022-01-01 20:03:34.103 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Currency -> org.hibernate.type.CurrencyType@5bb8f9e2
2022-01-01 20:03:34.104 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration timezone -> org.hibernate.type.TimeZoneType@516ebdf8
2022-01-01 20:03:34.104 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.TimeZone -> org.hibernate.type.TimeZoneType@516ebdf8
2022-01-01 20:03:34.104 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration class -> org.hibernate.type.ClassType@272a179c
2022-01-01 20:03:34.104 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Class -> org.hibernate.type.ClassType@272a179c
2022-01-01 20:03:34.105 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration uuid-binary -> org.hibernate.type.UUIDBinaryType@bcb09a6
2022-01-01 20:03:34.105 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.UUID -> org.hibernate.type.UUIDBinaryType@bcb09a6
2022-01-01 20:03:34.105 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration uuid-char -> org.hibernate.type.UUIDCharType@a619c2
2022-01-01 20:03:34.106 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration binary -> org.hibernate.type.BinaryType@28cb9120
2022-01-01 20:03:34.106 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte[] -> org.hibernate.type.BinaryType@28cb9120
2022-01-01 20:03:34.106 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [B -> org.hibernate.type.BinaryType@28cb9120
2022-01-01 20:03:34.107 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration wrapper-binary -> org.hibernate.type.WrapperBinaryType@5173200b
2022-01-01 20:03:34.107 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Byte[] -> org.hibernate.type.WrapperBinaryType@5173200b
2022-01-01 20:03:34.107 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [Ljava.lang.Byte; -> org.hibernate.type.WrapperBinaryType@5173200b
2022-01-01 20:03:34.107 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration row_version -> org.hibernate.type.RowVersionType@2189e7a7
2022-01-01 20:03:34.108 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration image -> org.hibernate.type.ImageType@6331250e
2022-01-01 20:03:34.108 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration characters -> org.hibernate.type.CharArrayType@1a411233
2022-01-01 20:03:34.108 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration char[] -> org.hibernate.type.CharArrayType@1a411233
2022-01-01 20:03:34.108 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [C -> org.hibernate.type.CharArrayType@1a411233
2022-01-01 20:03:34.109 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration wrapper-characters -> org.hibernate.type.CharacterArrayType@4d847d32
2022-01-01 20:03:34.109 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [Ljava.lang.Character; -> org.hibernate.type.CharacterArrayType@4d847d32
2022-01-01 20:03:34.109 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Character[] -> org.hibernate.type.CharacterArrayType@4d847d32
2022-01-01 20:03:34.109 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration text -> org.hibernate.type.TextType@3d7fa3ae
2022-01-01 20:03:34.109 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ntext -> org.hibernate.type.NTextType@3605c4d3
2022-01-01 20:03:34.110 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration blob -> org.hibernate.type.BlobType@6ad11a56
2022-01-01 20:03:34.110 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Blob -> org.hibernate.type.BlobType@6ad11a56
2022-01-01 20:03:34.111 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_blob -> org.hibernate.type.MaterializedBlobType@3ff57625
2022-01-01 20:03:34.112 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration clob -> org.hibernate.type.ClobType@63429932
2022-01-01 20:03:34.112 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Clob -> org.hibernate.type.ClobType@63429932
2022-01-01 20:03:34.112 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration nclob -> org.hibernate.type.NClobType@18fdb6cf
2022-01-01 20:03:34.112 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.NClob -> org.hibernate.type.NClobType@18fdb6cf
2022-01-01 20:03:34.113 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_clob -> org.hibernate.type.MaterializedClobType@60baef24
2022-01-01 20:03:34.113 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_nclob -> org.hibernate.type.MaterializedNClobType@732bb66d
2022-01-01 20:03:34.114 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration serializable -> org.hibernate.type.SerializableType@4463d9d3
2022-01-01 20:03:34.116 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration object -> org.hibernate.type.ObjectType@6f6962ba
2022-01-01 20:03:34.116 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Object -> org.hibernate.type.ObjectType@6f6962ba
2022-01-01 20:03:34.116 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_date -> org.hibernate.type.AdaptedImmutableType@a0a9fa5
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_time -> org.hibernate.type.AdaptedImmutableType@15723761
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_timestamp -> org.hibernate.type.AdaptedImmutableType@312afbc7
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_dbtimestamp -> org.hibernate.type.AdaptedImmutableType@599f571f
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_calendar -> org.hibernate.type.AdaptedImmutableType@7b60c3e
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_calendar_date -> org.hibernate.type.AdaptedImmutableType@3fbfa96
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_binary -> org.hibernate.type.AdaptedImmutableType@6569dded
2022-01-01 20:03:34.117 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_serializable -> org.hibernate.type.AdaptedImmutableType@466d49f0
2022-01-01 20:03:34.151  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2022-01-01 20:03:34.300  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2022-01-01 20:03:34.314  INFO 1 --- [           main] org.hibernate.dialect.Dialect            : HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
2022-01-01 20:03:34.339 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration pg-uuid -> org.hibernate.type.PostgresUUIDType@588cd519
2022-01-01 20:03:34.339 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.UUID -> org.hibernate.type.PostgresUUIDType@588cd519
2022-01-01 20:03:34.339 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@bcb09a6
2022-01-01 20:03:34.341 DEBUG 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Scoping TypeConfiguration [org.hibernate.type.spi.TypeConfiguration@66ba7e45] to MetadataBuildingContext [org.hibernate.boot.internal.MetadataBuildingContextRootImpl@70e02081]
2022-01-01 20:03:34.487 DEBUG 1 --- [           main] o.h.t.d.j.s.JavaTypeDescriptorRegistry   : Could not find matching scoped JavaTypeDescriptor for requested Java class [com.lyess.network_device_inventory.domain.enums.converter.ElementTypeConverter]; falling back to static registry
2022-01-01 20:03:34.490 DEBUG 1 --- [           main] o.h.t.d.j.s.JavaTypeDescriptorRegistry   : Could not find matching scoped JavaTypeDescriptor for requested Java class [java.lang.String]; falling back to static registry
2022-01-01 20:03:34.492 DEBUG 1 --- [           main] o.h.t.d.c.AttributeConverterTypeAdapter  : Created AttributeConverterTypeAdapter -> converted::com.lyess.network_device_inventory.domain.enums.converter.ElementTypeConverter
2022-01-01 20:03:34.676 DEBUG 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Scoping TypeConfiguration [org.hibernate.type.spi.TypeConfiguration@66ba7e45] to SessionFactoryImpl [org.hibernate.internal.SessionFactoryImpl@3c4262d1]
2022-01-01 20:03:35.081  INFO 1 --- [           main] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform]
2022-01-01 20:03:35.087 TRACE 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Handling #sessionFactoryCreated from [org.hibernate.internal.SessionFactoryImpl@3c4262d1] for TypeConfiguration
2022-01-01 20:03:35.088  INFO 1 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2022-01-01 20:03:35.212 DEBUG 1 --- [           main] o.h.stat.internal.StatisticsInitiator    : Statistics initialized [enabled=true]
2022-01-01 20:03:35.216  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
    0 nanoseconds spent acquiring 0 JDBC connections;
    0 nanoseconds spent releasing 0 JDBC connections;
    0 nanoseconds spent preparing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC batches;
    0 nanoseconds spent performing 0 L2C puts;
    0 nanoseconds spent performing 0 L2C hits;
    0 nanoseconds spent performing 0 L2C misses;
    0 nanoseconds spent executing 0 flushes (flushing a total of 0 entities and 0 collections);
    0 nanoseconds spent executing 0 partial-flushes (flushing a total of 0 entities and 0 collections)
}
2022-01-01 20:03:35.217  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
    0 nanoseconds spent acquiring 0 JDBC connections;
    0 nanoseconds spent releasing 0 JDBC connections;
    0 nanoseconds spent preparing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC batches;
    0 nanoseconds spent performing 0 L2C puts;
    0 nanoseconds spent performing 0 L2C hits;
    0 nanoseconds spent performing 0 L2C misses;
    0 nanoseconds spent executing 0 flushes (flushing a total of 0 entities and 0 collections);
    0 nanoseconds spent executing 0 partial-flushes (flushing a total of 0 entities and 0 collections)
}
2022-01-01 20:03:35.265  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
    0 nanoseconds spent acquiring 0 JDBC connections;
    0 nanoseconds spent releasing 0 JDBC connections;
    0 nanoseconds spent preparing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC statements;
    0 nanoseconds spent executing 0 JDBC batches;
    0 nanoseconds spent performing 0 L2C puts;
    0 nanoseconds spent performing 0 L2C hits;
    0 nanoseconds spent performing 0 L2C misses;
    0 nanoseconds spent executing 0 flushes (flushing a total of 0 entities and 0 collections);
    0 nanoseconds spent executing 0 partial-flushes (flushing a total of 0 entities and 0 collections)
}
2022-01-01 20:03:35.442  WARN 1 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
2022-01-01 20:03:36.600  INFO 1 --- [           main] o.s.b.a.e.web.EndpointLinksResolver      : Exposing 1 endpoint(s) beneath base path '/actuator'
2022-01-01 20:03:36.642  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path '/inventory/api'
2022-01-01 20:03:36.659  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : Started NetworkDeviceInventoryApplication in 6.658 seconds (JVM running for 7.793)

```
