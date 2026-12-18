# Changelog

## 1.1.8 — 2026-12-18

- Development and build dependencies moved to fixed releases: `vite` 8.4.4 (CVE-2026-140097).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 2).

## 1.1.7 — 2026-11-04

- Publish updated development dependencies with security fixes.
- Validate and publish using patched supported Node.js releases.
- Keep release archives and package version checks synchronized.

All notable changes to `@stackline/multiselect` are documented here.

## 1.1.4 - 2026-09-28

- Organize the README with package links and the Stackline Reddit community.
- Refine npm discovery keywords and publish verified artifacts through GitHub Actions.
- Preserve historical direct-download archives while shipping only the current archive in npm.

- Replaced theme edge trimming with a linear scan, added adversarial-input
  coverage, and removed dynamic regular-expression construction from release
  verification.

## 1.1.3 - 2026-08-19

- Added generic TypeScript declarations for the styled and headless APIs, tested with TypeScript 3.9 and 7.0.
- Hardened configuration and prop-bag assignment against `__proto__`, `prototype`, and `constructor` keys.
- Made the public styled `selectAll()` method idempotent while preserving the interactive select-all toggle.
- Applied `limitSelection` consistently to headless item, group, option-state, and select-all actions.
- Preserved existing keyboard overrides when `setSettings()` receives a partial keyboard update.
- Added real DOM regression coverage for selection, Shadow DOM outside clicks, prototype keys, and headless limits.
- Updated the Vite development toolchain to 8.2.1 and removed all known development audit findings.
- Added deterministic direct-download builds with the license included, package-content checks, pinned CI, and versioned release documentation.

## 1.1.2 - 2026-06-08

- Made outside-click detection work across Shadow DOM boundaries with `Event.composedPath()`.
- Preserved the `Element.contains()` fallback for browsers without composed paths.

## 1.1.1 - 2026-06-07

- Kept the selected item active when it is chosen again in single-selection mode.
- Aligned styled and headless single-selection behavior.

## 1.1.0 - 2026-06-01

- Added headless state APIs, render callbacks, expanded keyboard controls, ARIA state helpers, and object preservation across data refreshes.
