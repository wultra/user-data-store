# Migration from 1.6.0 to 1.7.0

This guide contains instructions for migration from User Data Store version `1.6.x` to version `1.7.0`.

No database changes are required.


## Docker Changes


### Docker Images Based on the Wultra Base Image

Docker images are now based on the Wultra base image.


### Database Migrations Moved to a Separate Init Image

Database migrations are no longer part of the application Docker image. They are now performed by a separate init Docker image.

If you run User Data Store using Docker, make sure the init image is executed against your database before the application image is started.


## Logging Changes

The following issues in the default JSON logging configuration were fixed:

- Structured `kv()` log data is no longer silently dropped by the default logging.
- The unsupported `omitEmptyFields` property and the duplicated `appname` field were removed from the JSON logging configuration.

If you use a customized logging configuration based on the previous default, apply the same changes to it.
