# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0](https://github.com/Capsulsaurus/Focale/releases/tag/focale-app-v0.1.0) - 2026-12-28

### Added

- *(decode)* read strip-based embedded previews and colour-manage thumbnails
- instrument slider-to-screen preview latency
- render sidecars with their stored pipeline version
- *(app)* wire local AI segmentation masks into the editor
- *(app)* desktop application and headless export CLI

### Fixed

- *(lint)* satisfy clippy 1.98 without restyling the frozen pipeline
- *(app)* surface every failure and stop misreporting the display gamut

### Other

- retarget code citations to the split docs
- Merge branch 'master' of github.com:Capsulsaurus/Focale
- retire the PRD — architecture.md is the canonical spec
- rename target to gamut_mapped in viewport shader
