# Change Log
This file contains all the notable changes done to the Ballerina Protobuf package through the releases.

## [Unreleased]

## [1.8.2] - 2026-12-08

### Fixed
- [Fix `any:unpack` dropping nested maps and panicking on lists inside a `Struct`](https://github.com/ballerina-platform/ballerina-library/issues/9858)

## [1.8.1] - 2026-10-16

### Changed
- [Upgrade protobuf-java to 4.36.2 to remove `sun.misc.Unsafe` warnings on JDK 24+](https://github.com/ballerina-platform/ballerina-library/issues/9311)

## [1.6.1] - 2024-09-25

### Fixed
- [Address CVE-2024-7254 vulnerability](https://github.com/ballerina-platform/ballerina-library/issues/7013)

## [1.3.2] - 2022-11-29

### Changed
- [API docs updated](https://github.com/ballerina-platform/ballerina-standard-library/issues/3463)

## [1.3.1] - 2022-10-06

### Changed
- [Update protobuf-java version to fix protobuf vulnerability](https://github.com/ballerina-platform/ballerina-standard-library/issues/3493)

## [1.3.0] - 2022-07-19

### Changed
- [Update Ballerina lang version](https://github.com/ballerina-platform/module-ballerina-protobuf/pull/184)

### Added
- [Add serializers and improve deserialize logic](https://github.com/ballerina-platform/ballerina-standard-library/issues/2901)

## [1.2.0] - 2021-12-17
- [Update the versions of standard library modules for Swan Lake GA](https://github.com/ballerina-platform/ballerina-standard-library/issues/2503)

## [1.1.0] - 2021-12-13

### Added
- [Add protobuf definitions for Any type support](https://github.com/ballerina-platform/ballerina-standard-library/issues/1647)

### Removed
- [Remove streaming classes](https://github.com/ballerina-platform/ballerina-standard-library/issues/2357)

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
