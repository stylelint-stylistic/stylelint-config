<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- TypeScript declarations are now shipped for the config and its named exports, referenced both by the `types` field and by the `types` condition of `exports`.

## [6.1.0] — 2026–11–11

### Added

- The `defineStylistic` and `defineStylisticOverride` functions are now re-exported, so they can be imported from this config without adding the plugin as a direct dependency.

## [6.0.0] — 2026–11–03

### Changed

- The config now requires `stylelint` version `18.0.0` or higher.
- The `no-multiple-whitespaces` rule has now been removed from the config. To restore its operation, enable it in your config.
- The same settings are now set under the `@stylistic/scss/` and `@stylistic/less/` namespaces as well, over `**/*.scss` and `**/*.less`. A file is read by the copies of the family it belongs to, so an `.scss` or a `.less` file is read as itself as soon as you tell `stylelint` to parse it as itself — see [SCSS, Less and other syntaxes](README.md#scss-less-and-other-syntaxes). A rule is changed or turned off there under that name, and turning one off takes every name it is set under.
- The config names no parser and depends on none, so nothing is installed for a project of plain CSS and nothing changes for a project that names no syntax: such a file is parsed as CSS and read by the `@stylistic/` names, as before.
- The `at-charset-rule-no-invalid` rule is now enabled, so that a CSS file holding a `@charset` no longer gets a warning from the plugin asking for it.
- The rules are now named by their short names and projected under every namespace by the `defineStylistic` function of the plugin, rather than written out under the `@stylistic/` names by hand. Nothing about the settings changes.

### Added

- The `declaration-block-single-line-max-declarations` rule is now added with the value `1`. This setting is taken from `stylelint-config-standard`, which removes it because the rule from `stylelint` 18.0.0 moved to `@stylistic/stylelint-plugin` 6.0.0 under the `@stylistic/` prefix. FYI: when moved to the plugin, the rule extended its effect to at-rules and received autofix.
- The settings are now exported as `rules`, by short name, so that a syntax this config cannot know about — a styled template, a `<style lang="scss">` block in an HTML page — can be given the same ones through `defineStylisticOverride` without copying them.

## [5.0.0] — 2026–03–28

### Changed

- The new `no-multiple-whitespaces` rule has been enabled. It disallows multiple whitespaces between property values and function arguments.

### Fixed

- The dependencies have now been updated to versions that include security fixes.

## [4.0.0] — 2026–01–15

### Changed

- The plugin now requires:
	- `@stylistic/stylelint-plugin` version `5.0.0` or higher
	- `stylelint` version `17.0.0` or higher
	- `node.js` version `20.19.0` or higher

## [3.0.1] — 2025–07–23

### Fixed

- The ability to install newer minor and patch versions of dependencies, which was accidentally removed, has been restored.

## [3.0.0] — 2025–07–23

### Changed

- The config now requires `stylelint` version `16.22.0` or higher.

## [2.0.0] — 2024–07–30

### Changed

- The config now requires `stylelint` version `16.8.0` or higher.

## [1.0.1] — 2023–12–23

### Fixed

- Removed setting of a rule that does not exist in the plugin.

## [1.0.0] — 2023–12–23

### Added

- Config file for Stylelint with:
	- 64 stylistic rules [removed in `stylelint-config-standard` 30.0.0](https://github.com/stylelint/stylelint-config-standard/releases/tag/30.0.0);
	- 1 stylistic rule [removed in `stylelint-config-recommended` 10.0.1](https://github.com/stylelint/stylelint-config-recommended/releases/tag/10.0.1).

[Unreleased]: https://github.com/stylelint-stylistic/stylelint-config/compare/v6.1.0...HEAD
[6.1.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v6.0.0...v6.1.0
[6.0.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v5.0.0...v6.0.0
[5.0.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v4.0.0...v5.0.0
[4.0.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v3.0.1...v4.0.0
[3.0.1]: https://github.com/stylelint-stylistic/stylelint-config/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/stylelint-stylistic/stylelint-config/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/stylelint-stylistic/stylelint-config/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/stylelint-stylistic/stylelint-config/releases/tag/v1.0.0
