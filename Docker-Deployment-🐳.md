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
mitsuke ( ◥◣_◢◤ ) : ~/eclipse-workspace/network-device-inventory/deployment$ ./deployment-script

███╗   ██╗███████╗████████╗██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗    ██████╗ ███████╗██╗   ██╗██╗ ██████╗███████╗
████╗  ██║██╔════╝╚══██╔══╝██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝    ██╔══██╗██╔════╝██║   ██║██║██╔════╝██╔════╝
██╔██╗ ██║█████╗     ██║   ██║ █╗ ██║██║   ██║██████╔╝█████╔╝     ██║  ██║█████╗  ██║   ██║██║██║     █████╗
██║╚██╗██║██╔══╝     ██║   ██║███╗██║██║   ██║██╔══██╗██╔═██╗     ██║  ██║██╔══╝  ╚██╗ ██╔╝██║██║     ██╔══╝
██║ ╚████║███████╗   ██║   ╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗    ██████╔╝███████╗ ╚████╔╝ ██║╚██████╗███████╗
╚═╝  ╚═══╝╚══════╝   ╚═╝    ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝    ╚═════╝ ╚══════╝  ╚═══╝  ╚═╝ ╚═════╝╚══════╝

██╗███╗   ██╗██╗   ██╗███████╗███╗   ██╗████████╗ ██████╗ ██████╗ ██╗   ██╗
██║████╗  ██║██║   ██║██╔════╝████╗  ██║╚══██╔══╝██╔═══██╗██╔══██╗╚██╗ ██╔╝
██║██╔██╗ ██║██║   ██║█████╗  ██╔██╗ ██║   ██║   ██║   ██║██████╔╝ ╚████╔╝
██║██║╚██╗██║╚██╗ ██╔╝██╔══╝  ██║╚██╗██║   ██║   ██║   ██║██╔══██╗  ╚██╔╝
██║██║ ╚████║ ╚████╔╝ ███████╗██║ ╚████║   ██║   ╚██████╔╝██║  ██║   ██║
╚═╝╚═╝  ╚═══╝  ╚═══╝  ╚══════╝╚═╝  ╚═══╝   ╚═╝    ╚═════╝ ╚═╝  ╚═╝   ╚═╝

Linux : Hi 😊 ! please make a selection.

1) Compose Up
2) Flyway DB Schema Migration
3) Compose Down
4) quit
#? 1
Docker Compose Up ...
Pulling network-device-inventory ... done
Creating network "deployment_microservice" with the default driver
Creating postgreSQL ... done
Creating flyway                   ... done
Creating network-device-inventory ... done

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

2022-01-01 18:43:49.298  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : Starting NetworkDeviceInventoryApplication v0.0.1-SNAPSHOT using Java 11.0.13 on b79a218d129a with PID 1 (/network-device-inventory-service/network-device-inventory.jar started by root in /network-device-inventory-service)
2022-01-01 18:43:49.304  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : The following profiles are active: prod
2022-01-01 18:43:51.208  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2022-01-01 18:43:51.246  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 31 ms. Found 1 JPA repository interfaces.
2022-01-01 18:43:51.857  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2022-01-01 18:43:51.867  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2022-01-01 18:43:51.868  INFO 1 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.56]
2022-01-01 18:43:51.917  INFO 1 --- [           main] o.a.c.c.C.[.[.[/inventory/api]           : Initializing Spring embedded WebApplicationContext
2022-01-01 18:43:51.917  INFO 1 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 2500 ms
2022-01-01 18:43:52.168  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2022-01-01 18:43:52.350  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2022-01-01 18:43:52.366  INFO 1 --- [           main] o.f.c.internal.license.VersionPrinter    : Flyway Community Edition 8.0.5 by Redgate
2022-01-01 18:43:52.366  INFO 1 --- [           main] o.f.c.i.database.base.BaseDatabaseType   : Database: jdbc:postgresql://postgres:5432/network_device_inventory (PostgreSQL 14.1)
2022-01-01 18:43:52.407  INFO 1 --- [           main] o.f.core.internal.command.DbValidate     : Successfully validated 1 migration (execution time 00:00.023s)
2022-01-01 18:43:52.428  INFO 1 --- [           main] o.f.core.internal.command.DbMigrate      : Current version of schema "public": 1
2022-01-01 18:43:52.428  INFO 1 --- [           main] o.f.core.internal.command.DbMigrate      : Schema "public" is up to date. No migration necessary.
2022-01-01 18:43:52.531  INFO 1 --- [           main] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2022-01-01 18:43:52.624  INFO 1 --- [           main] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 5.6.3.Final
2022-01-01 18:43:52.784  INFO 1 --- [           main] o.hibernate.annotations.common.Version   : HCANN000001: Hibernate Commons Annotations {5.1.2.Final}
2022-01-01 18:43:52.808 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration boolean -> org.hibernate.type.BooleanType@77bd7fe7
2022-01-01 18:43:52.808 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration boolean -> org.hibernate.type.BooleanType@77bd7fe7
2022-01-01 18:43:52.808 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Boolean -> org.hibernate.type.BooleanType@77bd7fe7
2022-01-01 18:43:52.809 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration numeric_boolean -> org.hibernate.type.NumericBooleanType@10876a6
2022-01-01 18:43:52.809 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration true_false -> org.hibernate.type.TrueFalseType@6dd91637
2022-01-01 18:43:52.809 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration yes_no -> org.hibernate.type.YesNoType@706cb08
2022-01-01 18:43:52.810 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte -> org.hibernate.type.ByteType@56303475
2022-01-01 18:43:52.811 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte -> org.hibernate.type.ByteType@56303475
2022-01-01 18:43:52.811 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Byte -> org.hibernate.type.ByteType@56303475
2022-01-01 18:43:52.811 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration character -> org.hibernate.type.CharacterType@5631962
2022-01-01 18:43:52.812 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration char -> org.hibernate.type.CharacterType@5631962
2022-01-01 18:43:52.812 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Character -> org.hibernate.type.CharacterType@5631962
2022-01-01 18:43:52.812 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration short -> org.hibernate.type.ShortType@19569ebd
2022-01-01 18:43:52.813 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration short -> org.hibernate.type.ShortType@19569ebd
2022-01-01 18:43:52.813 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Short -> org.hibernate.type.ShortType@19569ebd
2022-01-01 18:43:52.813 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration integer -> org.hibernate.type.IntegerType@2e380628
2022-01-01 18:43:52.814 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration int -> org.hibernate.type.IntegerType@2e380628
2022-01-01 18:43:52.814 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Integer -> org.hibernate.type.IntegerType@2e380628
2022-01-01 18:43:52.814 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration long -> org.hibernate.type.LongType@c81fd12
2022-01-01 18:43:52.815 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration long -> org.hibernate.type.LongType@c81fd12
2022-01-01 18:43:52.815 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Long -> org.hibernate.type.LongType@c81fd12
2022-01-01 18:43:52.815 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration float -> org.hibernate.type.FloatType@31ee96f4
2022-01-01 18:43:52.816 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration float -> org.hibernate.type.FloatType@31ee96f4
2022-01-01 18:43:52.816 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Float -> org.hibernate.type.FloatType@31ee96f4
2022-01-01 18:43:52.816 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration double -> org.hibernate.type.DoubleType@14fc5d40
2022-01-01 18:43:52.817 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration double -> org.hibernate.type.DoubleType@14fc5d40
2022-01-01 18:43:52.817 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Double -> org.hibernate.type.DoubleType@14fc5d40
2022-01-01 18:43:52.830 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration big_decimal -> org.hibernate.type.BigDecimalType@770b3be0
2022-01-01 18:43:52.830 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.math.BigDecimal -> org.hibernate.type.BigDecimalType@770b3be0
2022-01-01 18:43:52.831 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration big_integer -> org.hibernate.type.BigIntegerType@2b8bd14b
2022-01-01 18:43:52.831 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.math.BigInteger -> org.hibernate.type.BigIntegerType@2b8bd14b
2022-01-01 18:43:52.832 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration string -> org.hibernate.type.StringType@50d3bf39
2022-01-01 18:43:52.832 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.String -> org.hibernate.type.StringType@50d3bf39
2022-01-01 18:43:52.833 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration nstring -> org.hibernate.type.StringNVarcharType@29852487
2022-01-01 18:43:52.833 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ncharacter -> org.hibernate.type.CharacterNCharType@3afae281
2022-01-01 18:43:52.834 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration url -> org.hibernate.type.UrlType@3c017078
2022-01-01 18:43:52.834 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.net.URL -> org.hibernate.type.UrlType@3c017078
2022-01-01 18:43:52.834 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Duration -> org.hibernate.type.DurationType@5c645b43
2022-01-01 18:43:52.835 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.Duration -> org.hibernate.type.DurationType@5c645b43
2022-01-01 18:43:52.835 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Instant -> org.hibernate.type.InstantType@58399d82
2022-01-01 18:43:52.835 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.Instant -> org.hibernate.type.InstantType@58399d82
2022-01-01 18:43:52.836 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalDateTime -> org.hibernate.type.LocalDateTimeType@3c0036b
2022-01-01 18:43:52.836 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalDateTime -> org.hibernate.type.LocalDateTimeType@3c0036b
2022-01-01 18:43:52.837 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalDate -> org.hibernate.type.LocalDateType@7bb004b8
2022-01-01 18:43:52.837 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalDate -> org.hibernate.type.LocalDateType@7bb004b8
2022-01-01 18:43:52.838 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration LocalTime -> org.hibernate.type.LocalTimeType@522ba524
2022-01-01 18:43:52.838 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.LocalTime -> org.hibernate.type.LocalTimeType@522ba524
2022-01-01 18:43:52.839 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration OffsetDateTime -> org.hibernate.type.OffsetDateTimeType@17d2ed1b
2022-01-01 18:43:52.839 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.OffsetDateTime -> org.hibernate.type.OffsetDateTimeType@17d2ed1b
2022-01-01 18:43:52.840 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration OffsetTime -> org.hibernate.type.OffsetTimeType@7e7f0f0a
2022-01-01 18:43:52.840 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.OffsetTime -> org.hibernate.type.OffsetTimeType@7e7f0f0a
2022-01-01 18:43:52.841 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ZonedDateTime -> org.hibernate.type.ZonedDateTimeType@48b22fd4
2022-01-01 18:43:52.841 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.time.ZonedDateTime -> org.hibernate.type.ZonedDateTimeType@48b22fd4
2022-01-01 18:43:52.842 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration date -> org.hibernate.type.DateType@5bdd5689
2022-01-01 18:43:52.842 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Date -> org.hibernate.type.DateType@5bdd5689
2022-01-01 18:43:52.848 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration time -> org.hibernate.type.TimeType@65ae095c
2022-01-01 18:43:52.849 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Time -> org.hibernate.type.TimeType@65ae095c
2022-01-01 18:43:52.850 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration timestamp -> org.hibernate.type.TimestampType@5cd61783
2022-01-01 18:43:52.850 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Timestamp -> org.hibernate.type.TimestampType@5cd61783
2022-01-01 18:43:52.850 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Date -> org.hibernate.type.TimestampType@5cd61783
2022-01-01 18:43:52.851 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration dbtimestamp -> org.hibernate.type.DbTimestampType@57aa341b
2022-01-01 18:43:52.852 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar -> org.hibernate.type.CalendarType@19ccca5
2022-01-01 18:43:52.852 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Calendar -> org.hibernate.type.CalendarType@19ccca5
2022-01-01 18:43:52.852 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.GregorianCalendar -> org.hibernate.type.CalendarType@19ccca5
2022-01-01 18:43:52.853 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar_date -> org.hibernate.type.CalendarDateType@588cd519
2022-01-01 18:43:52.854 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration calendar_time -> org.hibernate.type.CalendarTimeType@55f8669d
2022-01-01 18:43:52.854 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration locale -> org.hibernate.type.LocaleType@66ba7e45
2022-01-01 18:43:52.854 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Locale -> org.hibernate.type.LocaleType@66ba7e45
2022-01-01 18:43:52.855 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration currency -> org.hibernate.type.CurrencyType@511505e7
2022-01-01 18:43:52.855 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.Currency -> org.hibernate.type.CurrencyType@511505e7
2022-01-01 18:43:52.856 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration timezone -> org.hibernate.type.TimeZoneType@cb0f763
2022-01-01 18:43:52.856 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.TimeZone -> org.hibernate.type.TimeZoneType@cb0f763
2022-01-01 18:43:52.857 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration class -> org.hibernate.type.ClassType@2a389173
2022-01-01 18:43:52.857 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Class -> org.hibernate.type.ClassType@2a389173
2022-01-01 18:43:52.857 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration uuid-binary -> org.hibernate.type.UUIDBinaryType@178270b2
2022-01-01 18:43:52.857 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.UUID -> org.hibernate.type.UUIDBinaryType@178270b2
2022-01-01 18:43:52.858 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration uuid-char -> org.hibernate.type.UUIDCharType@1b005a0b
2022-01-01 18:43:52.859 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration binary -> org.hibernate.type.BinaryType@e4d2696
2022-01-01 18:43:52.859 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration byte[] -> org.hibernate.type.BinaryType@e4d2696
2022-01-01 18:43:52.859 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [B -> org.hibernate.type.BinaryType@e4d2696
2022-01-01 18:43:52.860 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration wrapper-binary -> org.hibernate.type.WrapperBinaryType@257cc1fc
2022-01-01 18:43:52.860 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Byte[] -> org.hibernate.type.WrapperBinaryType@257cc1fc
2022-01-01 18:43:52.860 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [Ljava.lang.Byte; -> org.hibernate.type.WrapperBinaryType@257cc1fc
2022-01-01 18:43:52.861 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration row_version -> org.hibernate.type.RowVersionType@1949309d
2022-01-01 18:43:52.861 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration image -> org.hibernate.type.ImageType@99a78d7
2022-01-01 18:43:52.862 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration characters -> org.hibernate.type.CharArrayType@70242f38
2022-01-01 18:43:52.864 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration char[] -> org.hibernate.type.CharArrayType@70242f38
2022-01-01 18:43:52.864 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [C -> org.hibernate.type.CharArrayType@70242f38
2022-01-01 18:43:52.865 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration wrapper-characters -> org.hibernate.type.CharacterArrayType@121c54fa
2022-01-01 18:43:52.865 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration [Ljava.lang.Character; -> org.hibernate.type.CharacterArrayType@121c54fa
2022-01-01 18:43:52.865 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration Character[] -> org.hibernate.type.CharacterArrayType@121c54fa
2022-01-01 18:43:52.866 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration text -> org.hibernate.type.TextType@7c6442c2
2022-01-01 18:43:52.866 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration ntext -> org.hibernate.type.NTextType@5dbf5634
2022-01-01 18:43:52.867 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration blob -> org.hibernate.type.BlobType@6ed06f69
2022-01-01 18:43:52.867 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Blob -> org.hibernate.type.BlobType@6ed06f69
2022-01-01 18:43:52.867 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_blob -> org.hibernate.type.MaterializedBlobType@515ebef3
2022-01-01 18:43:52.868 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration clob -> org.hibernate.type.ClobType@34dc85a
2022-01-01 18:43:52.868 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.Clob -> org.hibernate.type.ClobType@34dc85a
2022-01-01 18:43:52.870 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration nclob -> org.hibernate.type.NClobType@12f8b1d8
2022-01-01 18:43:52.877 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.sql.NClob -> org.hibernate.type.NClobType@12f8b1d8
2022-01-01 18:43:52.878 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_clob -> org.hibernate.type.MaterializedClobType@ae372b9
2022-01-01 18:43:52.878 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration materialized_nclob -> org.hibernate.type.MaterializedNClobType@77b9d0c7
2022-01-01 18:43:52.879 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration serializable -> org.hibernate.type.SerializableType@2bf94401
2022-01-01 18:43:52.882 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration object -> org.hibernate.type.ObjectType@1ba05e38
2022-01-01 18:43:52.882 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.lang.Object -> org.hibernate.type.ObjectType@1ba05e38
2022-01-01 18:43:52.882 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_date -> org.hibernate.type.AdaptedImmutableType@3e7dfd44
2022-01-01 18:43:52.882 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_time -> org.hibernate.type.AdaptedImmutableType@723ed581
2022-01-01 18:43:52.883 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_timestamp -> org.hibernate.type.AdaptedImmutableType@6b760460
2022-01-01 18:43:52.883 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_dbtimestamp -> org.hibernate.type.AdaptedImmutableType@796065aa
2022-01-01 18:43:52.884 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_calendar -> org.hibernate.type.AdaptedImmutableType@28a6301f
2022-01-01 18:43:52.884 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_calendar_date -> org.hibernate.type.AdaptedImmutableType@2c306a57
2022-01-01 18:43:52.884 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_binary -> org.hibernate.type.AdaptedImmutableType@773e2eb5
2022-01-01 18:43:52.884 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration imm_serializable -> org.hibernate.type.AdaptedImmutableType@d8948cd
2022-01-01 18:43:52.952  INFO 1 --- [           main] org.hibernate.dialect.Dialect            : HHH000400: Using dialect: org.hibernate.dialect.PostgreSQLDialect
2022-01-01 18:43:52.977 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration pg-uuid -> org.hibernate.type.PostgresUUIDType@597f48df
2022-01-01 18:43:52.977 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : Adding type registration java.util.UUID -> org.hibernate.type.PostgresUUIDType@597f48df
2022-01-01 18:43:52.977 DEBUG 1 --- [           main] org.hibernate.type.BasicTypeRegistry     : HHH000270: Type registration [java.util.UUID] overrides previous : org.hibernate.type.UUIDBinaryType@178270b2
2022-01-01 18:43:52.979 DEBUG 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Scoping TypeConfiguration [org.hibernate.type.spi.TypeConfiguration@2ff95fc6] to MetadataBuildingContext [org.hibernate.boot.internal.MetadataBuildingContextRootImpl@9d1a267]
2022-01-01 18:43:53.079 DEBUG 1 --- [           main] o.h.t.d.j.s.JavaTypeDescriptorRegistry   : Could not find matching scoped JavaTypeDescriptor for requested Java class [com.lyess.network_device_inventory.domain.enums.converter.ElementTypeConverter]; falling back to static registry
2022-01-01 18:43:53.081 DEBUG 1 --- [           main] o.h.t.d.j.s.JavaTypeDescriptorRegistry   : Could not find matching scoped JavaTypeDescriptor for requested Java class [java.lang.String]; falling back to static registry
2022-01-01 18:43:53.083 DEBUG 1 --- [           main] o.h.t.d.c.AttributeConverterTypeAdapter  : Created AttributeConverterTypeAdapter -> converted::com.lyess.network_device_inventory.domain.enums.converter.ElementTypeConverter
2022-01-01 18:43:53.241 DEBUG 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Scoping TypeConfiguration [org.hibernate.type.spi.TypeConfiguration@2ff95fc6] to SessionFactoryImpl [org.hibernate.internal.SessionFactoryImpl@21c7208d]
2022-01-01 18:43:53.576  INFO 1 --- [           main] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform]
2022-01-01 18:43:53.584 TRACE 1 --- [           main] o.h.type.spi.TypeConfiguration$Scope     : Handling #sessionFactoryCreated from [org.hibernate.internal.SessionFactoryImpl@21c7208d] for TypeConfiguration
2022-01-01 18:43:53.585  INFO 1 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2022-01-01 18:43:53.737 DEBUG 1 --- [           main] o.h.stat.internal.StatisticsInitiator    : Statistics initialized [enabled=true]
2022-01-01 18:43:53.742  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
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
2022-01-01 18:43:53.742  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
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
2022-01-01 18:43:53.794  INFO 1 --- [           main] i.StatisticalLoggingSessionEventListener : Session Metrics {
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
2022-01-01 18:43:53.985  WARN 1 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
2022-01-01 18:43:55.255  INFO 1 --- [           main] o.s.b.a.e.web.EndpointLinksResolver      : Exposing 1 endpoint(s) beneath base path '/actuator'
2022-01-01 18:43:55.294  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path '/inventory/api'
2022-01-01 18:43:55.309  INFO 1 --- [           main] c.l.n.NetworkDeviceInventoryApplication  : Started NetworkDeviceInventoryApplication in 6.885 seconds (JVM running for 8.039)
2022-01-01 18:44:12.379  INFO 1 --- [nio-8080-exec-1] o.a.c.c.C.[.[.[/inventory/api]           : Initializing Spring DispatcherServlet 'dispatcherServlet'
2022-01-01 18:44:12.379  INFO 1 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2022-01-01 18:44:12.380  INFO 1 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
```