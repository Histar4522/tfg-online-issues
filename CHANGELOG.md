# Changelog

All notable user-facing changes to **TFG Online** are documented in this file.

## 2026-12-18

### Added
- **About page**: Added a new **About** page under **Manage** displaying build time, build Git version, live changelog from this repository, and a bug report portal.
- **TFG Online icon & favicon**: Adopted the official TFG Online vector icon as the site favicon.
- **Server Chat notice display modes**: Added a 3-mode **Server notices** selector in Settings (**Hide**, **Minimized**, and **Full**).
- **Server Chat date dividers & compact notices**: Added centered day-change date indicators and collapsible join/leave summaries with **Expand** / **Fold** anchors in Minimized mode.

### Changed
- **Server Chat formatting**: Adopted 24-hour timestamps, removed the web-origin badge and username hover tooltips, and separated `<Server>` console messages into user-style grey rows.
- **Page loading transitions**: Replaced rectangular loading skeletons with smooth fade-out transitions, a brief grace period, a delayed centered activity spinner, and full-page fade-in.

### Fixed
- Resolved an intermittent route-switch `loaderData` error when navigating rapidly between pages.

## 2026-12-16

### Added
- **Entitlements system**: Added player command entitlements under the **Privilege** sidebar section, declarative condition compilation, and Admin Console management tools with TypeScript verification scripts.
- **Server helper version checks**: Added automatic server compatibility detection with Coming Soon gating when the Minecraft helper mod needs an update.

## 2026-12-14

### Added
- **Live Server Chat bridge**: Implemented single-port two-way Minecraft <-> TFG Online chat sync with cached history and daily catch-up sync.
- **Profile & 3D Skin Viewer**: Added interactive 3D Minecraft character preview, IGN binding, and `/ign-verify` in-game account verification.

### Improved
- **Liquid Glass & Map Performance**: Refined macOS Tahoe Liquid Glass styling, added GPU performance presets in Settings, improved Safari compatibility, and optimized 2D World Map pan/zoom rendering.
