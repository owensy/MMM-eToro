# Changelog

All notable changes to this project will be documented in this file.

## [1.1.7] - 2026-12-12
### Changed
- **No runtime dependencies:** Replaced the `uuid` package with Node's built-in `crypto.randomUUID()`. `npm install` is no longer needed to run the module.
- **Dependency Update:** Upgraded `eslint` to `^10.16.0` and `globals` to `^17.15.0`.
### Fixed
- **`demo` option:** it was documented but ignored (the real account was always used). `demo: true` now reads the virtual portfolio.
- **Error messages:** API errors (e.g. an expired key) and network failures are now shown on the mirror instead of "No Open Positions Found" or a stuck "Syncing Assets...".
- **Dependabot:** `.github/dependabot.yml` was saved as a single line and couldn't be parsed; it is now valid YAML.

## [1.1.6] - 2026-03-07
### Changed
- **Linter Compliance:** Explicitly defined `"type": "commonjs"` in `package.json` to satisfy 2026 standards while maintaining MagicMirror core compatibility.
- **Dependency Update:** Upgraded `eslint` to `^10.0.3`.
- **Cleanup:** Removed redundant file declarations in `package.json` manifest.

## [1.1.5] - 2026-03-06
### Added
- **Full ESM Migration:** Converted `node_helper.js` to modern ES Module syntax.
### Fixed
- **2026 Standards:** Finalized strict linter requirements for package metadata and exports.

## [1.1.4] - 2026-03-05
###Changed
- **Optimized Package Metadata: Removed redundant file declarations (README.md, LICENSE, and main entry) from package.json to align with strict npm 2026 standards.
- **Cleaned Manifest: Simplified the files array to only include non-default assets (CSS, helper, and translations).

## [1.1.3] - 2026-03-04
### Changed
- **Strict Package Compliance:** Updated `package.json` to meet 2026 standards (Lowercase name, ESM type, and explicit exports).
- **Metadata:** Added `files` and `sideEffects` fields for better optimization and linter compliance.

## [1.1.2] - 2026-03-03
### Fixed
- **Linter Binary Resolution:** Fixed an issue where the `eslint` command was not properly linked in specific environments (Docker/VM).
- **ESLint Configuration:** Refactored `eslint.config.mjs` to use the recommended `defineConfig` helper for better stability.

### Changed
- **Strict Dependency Mapping:** Explicitly added `@eslint/js` and updated `globals` to v17.4.0 in `package.json` to satisfy automated module scanners.
- **Optimized Lint Script:** Streamlined the `npm run lint` command to follow ESLint 10 "Flat Config" best practices.

## [1.1.1] - 2026-03-02
### Changed
- **Linter Migration:** Successfully migrated to the modern ESLint 10 "Flat Config" (`eslint.config.mjs`) for 2026 standards.
- **Dependency Audit:** Upgraded `uuid` to v13.0.0 and `eslint` to v10.0.2 to resolve linter recommendations.
- **Documentation:** Corrected the GitHub clone URL in the README to ensure proper indexing by automated module scanners.

## [1.1.0] - 2026-03-01
### Added
- **ROI Percentage Tracking:** Each asset now displays its percentage gain/loss (ROI) in addition to the cash value.
- **Dynamic P/L Coloring:** Percentage text now inherits the color-coded status (Green/Red) of the asset.
- **Enhanced CSS:** Added specific styling for sub-text to keep the layout clean on small screens.
- **Total Portfolio Summary:** Added a footer row that displays total equity, total cash profit/loss, and overall ROI percentage for the entire portfolio.
- **Configurable Summary:** Added `showTotal` configuration option to toggle the summary row on or off.

### Changed
- Refactored `node_helper.js` to use native `fetch` API instead of `axios` for better performance and zero-dependency install.
- Improved table spacing and added a visual divider for the total summary row.

## [1.0.0] - 2026-03-01
### Added
- Initial release of MMM-eToro.
- Automatic asset aggregation (grouping multiple trades of the same stock).
- Dynamic SVG logo and asset name fetching from eToro Market API.
- Support for Real and Virtual (Demo) portfolios via config.
- Project infrastructure: MIT License, Code of Conduct, and Dependabot.

---
*Note: Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).*
