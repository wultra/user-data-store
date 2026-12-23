# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

### Changed

- Updated Spring Boot to 4.2.x
- Replaced the `swagger-annotations-jakarta` dependency with `swagger-annotations` 3.0.0, which also changes the transitive dependencies of the client libraries [(#489)](https://github.com/wultra/user-data-store/issues/489)


## [1.7.0] - 2026-12-23

### Changed

- Changed Docker images to be based on the Wultra base image [(#457)](https://github.com/wultra/user-data-store/issues/457)
- Database migrations are no longer part of the application Docker image; they are now performed by a separate init Docker image [(#457)](https://github.com/wultra/user-data-store/issues/457)
- Updated the Docker base images to `jre-semeru-25-liquibase-4_10` and `jre-semeru-25_9` with glibc security fixes and the JVM DNS cache TTL set to 30 seconds
- Updated the JDBC drivers bundled in the Docker images: PostgreSQL 42.7.15, Microsoft SQL Server 13.6.3 and Oracle 23.26.4; the PostgreSQL `ssl` property now accepts only `true`, `false` or an empty value, see the migration guide


### Fixed

- Fixed default logging silently dropping structured `kv()` log data [(#463)](https://github.com/wultra/user-data-store/issues/463)
- Fixed unsupported `omitEmptyFields` property and duplicated `appname` field in the JSON logging configuration [(#463)](https://github.com/wultra/user-data-store/issues/463)


## [1.6.0] - 2026-07-21

### Added

- Added JSON structured logging foundation [(#393)](https://github.com/wultra/user-data-store/issues/393)
- Added Artifact Signing documentation [(#407)](https://github.com/wultra/user-data-store/pull/407)
- Enabled filtering in the GET documents API by document type and attributes [(#423)](https://github.com/wultra/user-data-store/issues/423)


### Changed

- Improved structured logging with action, state, and contextual identifiers [(#416)](https://github.com/wultra/user-data-store/issues/416)
- Migrated to Spring Boot 4 and Jackson 3 [(#417)](https://github.com/wultra/user-data-store/issues/417)
- Updated Spring Boot to 4.0.7 [(#441)](https://github.com/wultra/user-data-store/issues/441)
- Upgraded Docker base image to OpenJDK 25 [(#430)](https://github.com/wultra/user-data-store/issues/430)
- Swapped Docker images to use Wultra base images for JRE and Liquibase [(#443)](https://github.com/wultra/user-data-store/issues/443)


### Fixed

- Registered Lombok annotation processor [(#419)](https://github.com/wultra/user-data-store/issues/419)

[unreleased]: https://github.com/wultra/user-data-store/compare/1.7.0...HEAD
[1.7.0]: https://github.com/wultra/user-data-store/compare/1.6.0...1.7.0
[1.6.0]: https://github.com/wultra/user-data-store/compare/1.5.0...1.6.0
