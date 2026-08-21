# Change Log

All notable changes will be documented in this file in accordance with
[![keepachangelog 1.0.0](https://img.shields.io/badge/keepachangelog-1.0.0-brightgreen.svg)](http://keepachangelog.com/en/1.0.0/)

## \[Unreleased]

## [1.2.1] - 2026-08-20

### Changed

- Depend on `docker.config.clean` 1.1.1, which pins its jq image. 1.1.0 resolved `backplane/jq:latest`,
  and that tag now runs as `nobody` and cannot write the op's `/output` file, failing every build that
  reaches it with `can't create /output: Permission denied`.

## [1.2.0] - 2025-03-04

### Added

- Optional parameter for specifying the target stage in the dockerfile (`dockerfileStage`) to build.

### Changed

- Updated docker in docker (dind) image.


## [1.1.3] - 2024-05-15

### Changed

- Updated dependant docker.config.clean op which broke