# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.4] - 2026-12-10

### Fixed

- Pass a `file:` URI as the internal ME FMU's `fmuResourceLocation` and point
  it at the nested `resources` directory. OpenModelica >= 1.28 loads
  `resources/integrator_init.bin` at `fmi2Instantiate` and rejects a plain
  path or a location one level too high, so the packaged CS FMU failed to
  instantiate on the newer runtime.

## [0.1.3] - 2026-12-10

### Changed

- Reuse the canonical FMI start spelling helpers (`default_start`,
  `format_start`) from `pyfmi_interfaces` instead of local formatting.
- Pin `pyfmi-interfaces` to its v0.7.0 release wheel.

## [0.1.2] - 2026-11-24

### Changed

- Emit `modelDescription` through `pyfmi_interfaces` instead of local
  schema code.
- Raise the Python floor to >=3.11 and move to a `src/` layout with a
  setuptools dynamic version.
- Re-pin the sibling dependencies on their release wheels.

### Docs

- Add the `docs/breakdown` tree and fix the breakdown links and setup
  guidance.

## [0.1.1] - 2026-11-09

### Added

- First public release of `cs-fmu-packager`: package FMI 2.0 Model Exchange
  FMUs into a single Co-Simulation FMU.

### Changed

- Port FMU handling onto the `pyssp_standard_exp` facade API and pin
  it to the v0.9.3.dev0 release wheel.
- Harden the ecosystem CI workflows, add a changelog and ruff config, and
  update the `cs_behavior` and end-to-end tests.

