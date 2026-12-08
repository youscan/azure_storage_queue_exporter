# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.1] - 2026-12-08

### Added

- Helm chart: `serviceMonitor.metricRelabelings` for the ServiceMonitor endpoint, e.g. to drop the `pod`/`instance` labels so queue series survive pod replacement

### Changed

- Built with Go 1.27.4 (was 1.26.1)
- Bumped `azidentity` to 1.15.0 (`azcore` 1.23.3, MSAL 1.10.1)
- Bumped `prometheus/client_golang` to 1.25.0 and `client_model` to 0.6.3
- Bumped `golang.org/x/crypto` to 0.58.0, `golang.org/x/net` to 0.60.0 and other indirect dependencies
- Helm chart: `appVersion` 1.5.1

## [1.5.0] - 2026-03-25

### Added

- Azure AD authentication via DefaultAzureCredential (workload identity, managed identity, Azure CLI)
- Both shared key and identity-based auth can coexist per storage account
- Helm chart: workload identity support with ServiceAccount and pod label wiring
- Integration tests using testcontainers with Azurite
- Multi-arch Docker images (amd64 + arm64)
- Comprehensive README with auth, permissions, and Helm usage docs

### Changed

- Migrated from legacy `azure-storage-queue-go` to `azure-sdk-for-go/sdk/storage/azqueue`
- Switched Docker runtime image from alpine to distroless (24.7MB → 18.2MB)

## [1.2.5] - 2026-03-25

### Changed

- Upgraded Go runtime from 1.22 to 1.26
- Updated all dependencies to their latest versions
- Improved CI pipelines with a new build check and cleaner Go version management

## [1.2.4] - 2024-03-04

## Changed

- Update various dependencies

## [1.2.3] - 2023-03-01

## Fixed

- Upgraded `golang.org/x/net` to fix multiple vulnerabilities

## [1.2.2] - 2022-09-05

## Fixed

- Fixed missing queue metrics due to pagination

## Added

- Added JSON logging

## [1.2.1] - 2022-05-02

## Changed

- Tune readiness probe for slow startups

## [1.2.0] - 2021-12-29

## Changed

- Metrics collection now starts immediately instead of after `collection.interval`

## Added

- Added liveness (`/healthz`) and readiness (`/readyz`) probe endpoints: app becomes live on HTTP server startup and becomes ready after first successful metric collection cycle

## [1.1.0] - 2021-12-29

## Changed

- Decoupled metric collection from HTTP handler
- Metrics collection is now triggered by ticker (every 5s by default)

## Added

- Added `--collection.interval` CLI flag for customizing metrics collection interval

## Removed

- Removed `azure_queue_exporter_up` metric
- Removed `azure_queue_exporter_scrape_time` metric

## [1.0.0] - 2021-12-24

## Added

- Initial release

[unreleased]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.5.1...HEAD
[1.5.1]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.5...v1.5.0
[1.2.5]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/youscan/azure_storage_queue_exporter/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/youscan/azure_storage_queue_exporter/compare/02d1ad2...v1.0.0
