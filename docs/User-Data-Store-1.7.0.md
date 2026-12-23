# Migration from 1.6.x to 1.7.0

This guide contains instructions for migration from User Data Store version `1.6.x` to version `1.7.0`.

No database changes are required.


## Docker Changes


### Docker Images Based on the Wultra Base Image

Docker images are now based on the Wultra base image.

The images use the updated Wultra base images `jre-semeru-25-liquibase-4_10` and `jre-semeru-25_9` with glibc security fixes. The new base image sets the JVM DNS cache TTL (`networkaddress.cache.ttl`) to 30 seconds, so DNS changes are picked up within 30 seconds. No action is required.


### Database Migrations Moved to a Separate Init Image

Database migrations are no longer part of the application Docker image. They are now performed by a separate init Docker image.

If you run User Data Store using Docker, make sure the init image is executed against your database before the application image is started.


## Logging Changes

The following issues in the default JSON logging configuration were fixed:

- Structured `kv()` log data is no longer silently dropped by the default logging.
- The unsupported `omitEmptyFields` property and the duplicated `appname` field were removed from the JSON logging configuration.

If you use a customized logging configuration based on the previous default, apply the same changes to it.


## Dependency Updates


### JDBC Drivers

The Docker images bundle updated JDBC drivers:

| Database             | Driver                               | Version |
|----------------------|--------------------------------------|---------|
| PostgreSQL           | `org.postgresql:postgresql`          | 42.7.15 |
| Microsoft SQL Server | `com.microsoft.sqlserver:mssql-jdbc` | 13.6.3  |
| Oracle               | `com.oracle.database.jdbc:ojdbc11`   | 23.26.4 |


#### PostgreSQL: `ssl` Connection Property

<!-- begin box warning -->
**Breaking change:** when the JDBC URL does not set `sslmode`, the `ssl` property now accepts only `true`, `false` or an empty value (case-insensitive). Any other value, for example `ssl=1`, `ssl=on`, `ssl=require` or `ssl=verify-full`, makes the connection fail with `Invalid ssl value` (SQLState `08001`). Previously, such values were silently treated as `sslmode=prefer`.
<!-- end -->

If your datasource URL sets `ssl` to any other value, replace it with `sslmode`:

```
jdbc:postgresql://host:5432/db?sslmode=require
```

URLs that already use `sslmode` are not affected.
