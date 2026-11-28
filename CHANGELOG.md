# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

### Added

- Documented the optional Gherkin `Rule` keyword (when to use it, naming, nesting limits).
- Extended the recommended template and checklist with `Rule` examples and checks.

### Changed

- Clarified `Background` scope: at most one per `Feature` and one per `Rule`, with
  feature-level vs rule-level applicability.
- Included `Rule` in formatting rules (indentation and blank lines between adjacent rules).

## [1.0.0] - 2026-04-26

### Added

- Wrote the first version of [`gherkin-guidelines.md`](gherkin-guidelines.md).
- Wrote [`README.md`](README.md) to explain how to use the Gherkin guidelines.
