# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project aims to follow Semantic Versioning.

## [Unreleased]

### Fixed

- `cloud_function`: the source object is now named after the MD5 of the zip (`filemd5`) instead of `timestamp()`.
  Before, every `terraform apply` uploaded a new object, rebuilt the function and left another container image in
  `gcf-artifacts`. Now only a changed zip rebuilds. The first apply after upgrading renames the object once, so
  each consumer rebuilds its function one last time.

## [0.1.0] - 2026-03-04

### Added

- Initial release of Terraform GCP modules.
