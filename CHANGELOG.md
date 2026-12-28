# Changelog

All notable user-facing changes to **TFG Online** are documented in this file.



## 2026-12-28

### Added
- **Pay-As-You-Go (PAYG) Plans & Monthly Invoicing**: Enroll in usage-based Marketplace plans via JoeBank billing mandates with no upfront charge, live unbilled usage tracking, monthly spending caps, and automatic monthly invoices.
- **Invoice Management & Fallback Checkout**: Players can view current-cycle PAYG usage and monthly invoices under **Entitlements → Billing**, pay failed invoices via one-time checkout, or cancel a PAYG plan at any time.
- **Admin PAYG Controls**: Added a **PAYG & Invoices** tab under **Admin → Payments** to trigger due invoicing, bill enrollments immediately, retry failed charges, and cancel enrollments.
## 2026-12-27

### Added
- **JoeBank Payments**: Purchase Marketplace entitlements directly with JoeBank (J$), supporting both one-time purchases and recurring subscriptions with automatic entitlement granting and renewal.
- **Gift Purchases**: One-time purchasable items can be bought as gifts, automatically generating a single-use activation code upon payment completion.
- **Billing & Subscriptions Tab**: Added a **Billing** tab in Entitlements where players can view their purchase history, copy gift activation codes, verify pending orders, and cancel active subscriptions (keeping access through the end of the current paid period).
- **Admin Payments Management**: Added a **Payments** tab in the Admin Console for JoeBank connection status, merchant setup, webhook registration/replay, order capture/refunds, and subscription management.
- **Full Localization**: Added payment, checkout, and billing translations across all 7 supported languages.

### Fixed
- **Bot creation crash on Select All**: Fixed a crash in the bot creation and edit modal when selecting critical permissions (such as using Select All).

## 2026-12-24

### Added
- **Automated Control Accounts (Bot Accounts)**: Added non-loginable bot accounts with granular per-service permissions and scoped Bearer API tokens for automating entitlement assignment, external shop backends, and server integrations, manageable from **Admin Console → Bots**.
- **Activation Codes & Marketplace Checkout Tokens**: Added redeemable activation codes (1–63 characters, supporting any character including emoji, with 12-character auto-generation) and a **Redeem** modal on **Entitlements** for redeeming codes for yourself or another player, plus `{activation-token}` placeholder support on Marketplace buttons for external store integrations.

## 2026-12-23

### Added
- **Entitlements Marketplace (`/marketplace`)**: Added a dedicated **Marketplace** page in the sidebar under **Privilege** with **Popular** and **All** subpages, featuring popular entitlement cards, a searchable catalog, owned badges, and customizable multi-button actions (supporting any safe link/URI scheme like `mailto:` or `magnet:`, Info Modal, Alert, or Copy) that automatically collapse into a menu when space is tight, while hiding internal technical details. Administrators can publish, feature, and configure Marketplace listings from **Admin Console → Entitlements → Marketplace**.

### Changed
- **Entitlements Overview & Details subpages**: Split the **Entitlements** page into **Overview** (default) and **Details** subpages. **Overview** displays active entitlement bundles as concise cards showing remaining uses, expiration date, clickable command chips, and live usage details (cooldowns, rate-limit intervals, and quotas), while **Details** preserves the full searchable, filterable table of all assigned bundles.

### Improved
- **Marketplace & Admin Console polish**: Collapsed multi-button Marketplace actions now display a native `...` menu trigger, the Admin Marketplace editor uses a wider modal with a searchable categorized Lucide icon picker, and client bundle chunking was optimized for faster loading.

### Fixed
- **World Map UI & Land Registry localization**: Localized all World Map interface controls, layer/style panels, search hints, coordinate/measure HUD, feature inspector, territory studio, and the Land Registry (territory list, detail page, and ownership audit history) across all 7 supported languages, while keeping land names and map data in English.

## 2026-12-22

### Added
- **Multi-language support (i18n)**: Added internationalization powered by `i18next` with support for **English** (default), **Español**, **Français**, **日本語**, **한국어**, **简体中文**, and **繁體中文**.
- **Expanded multi-language page coverage**: Added full 7-locale translations across **Profile** (including the 3D skin viewer), **Transfers**, **Server Chat**, **Entitlements**, and shared data-table controls (search, fine search, pagination, and detail modals).
- **Automatic system language detection & user override**: Automatically detects your system/browser language by default and lets you override it anytime from **Settings → Appearance → Language** or the **Sign In** page, persisting across visits and syncing across open tabs.

### Improved
- **Marketplace & Admin Console polish**: Collapsed multi-button Marketplace actions now display a native `...` menu trigger, the Admin Marketplace editor uses a wider modal with a searchable categorized Lucide icon picker, and client bundle chunking was optimized for faster loading.

### Fixed
- **i18n UI display fixes**: Fixed clipped accent swatch rings in **Settings**, widened the language switcher and search field for longer translations (Spanish/French) without truncation, ensured live label refresh on language change, and added inline bold Markdown rendering in the **About** changelog.
- **Page load errors on Server Chat, Entitlements, Profile, and Admin Console**: Fixed a request-lifecycle bug where shared in-flight server requests could become permanently stuck after an earlier request ended, causing those pages to fail to load.

## 2026-12-21

### Added
- **Composable Entitlement Bundles & Entries**: Redesigned entitlements around reusable **Entries** (`command` or `none` marker/badge types, each with optional per-entry rules, templates, or TypeScript handlers) organized into **Bundles** (supporting duplicate entries, shared default state, and optional bundle-level handlers) and player-assigned **Bundle Instances**.
- **Declarative Player Display Widgets**: Added live quota percentage bars and sliding-window renewal countdowns to the **Entitlements** page and API, powered by bundle display scripts with cached snapshot fallback.
- **Structured Denial Feedback**: Players now receive clear, formatted denial reasons in Minecraft chat (such as remaining cooldown or quota exhaustion notices) when an entitlement bundle denies an action.
- **World Map right-click context menu**: Right-clicking (or long-pressing on touch) anywhere on the World Map opens a Glisse Liquid Glass context menu with **Drop personal pin here**, **Copy coordinates**, **Measure distance from here**, **Zoom in here**, and **Center map here**.
- **Universal Fine Search**: Added a **Fine Search** button next to table search bars that opens a Glisse Liquid Glass modal with live-applied multi-select faceted categories, boolean toggles, numeric min/max ranges, date ranges, and dismissible active filter chips.

### Changed
- **Entitlement Admin Console & Protocol v4**: Updated the Admin Console with **Entries**, **Bundles**, and **Instances** tabs, TypeScript `EntitlementBundleHandler` authoring, and bumped the encrypted helper sync protocol to **v4**.
- **Deeper World Map zoom**: Increased the maximum map zoom level for closer block-level inspection while keeping pixelated terrain tiles crisp.
- **Unified Explorer-style data tables**: Replaced all list views across **Land Registry**, **Transfers**, **Entitlements**, **Audit History**, and **Admin Console** (Users, R2 Tiles, Shared Pins, Terrain Regions, Sync Runs, and Entitlement Management) with a shared high-performance data table.
- **Sorting, search, filtering & pagination**: Added single-column type-aware sorting, global search across display fields, and consistent pagination across every table.
- **Multi-select batch toolbar & Glisse ContextMenu**: Replaced per-row action buttons with lightweight row checkboxes, top-toolbar batch actions, and Glisse's native spring-animated Liquid Glass right-click/long-press `ContextMenu` with Windows File Explorer selection behavior.
- **Compact status badges**: Kept table enum/status pills and coordinates on a single crisp line without wrapping.
- **Mobile navigation**: Removed the bottom mobile tab bar and optimized the slide-over sidebar with safe-area padding, larger touch targets, edge-swipe open/close gestures, and a pending-transfers indicator dot.

## 2026-12-20

### Added
- **Fine-grained transport layer toggles**: Split the map transport layer into separate **Roadways** (Highway, Avenue, Road, Path, Iceway), **Railways**, **Waterways**, and **Airways** switches, and added `Avenue` as a first-class road class.
- **POI merging & sub-points**: Automatically merges same-name **Train Station**, **Airport**, and **Place** POIs within 512 blocks, using `[Attribute]` brackets for sub-points, showing only attribute names on sub-point markers, hiding duplicate main nodes, and adding **Parent** / **Sub-points** navigation in the Inspector.

### Changed
- **Entitlements marked as Beta**: Added a **Beta** badge to **Entitlements** in the sidebar, Entitlements page, and Admin Console.
- **Apple Maps–inspired road design**: Updated road colors and borders (Path `#fefefe`, Road/Avenue `#d3d5d5`, Highway `#b1b3b8`, softer light-blue Iceway `#c8dce8`, higher-contrast grey/off-white Rail, darker marine Waterway `#132c54`, and unchanged Airway) with 40% darker borders and increased border thickness.
- **Road labels**: Switched road labels to uppercase with lighter weight (`400`), wider letter spacing, and reduced label density for a cleaner map view.
- **Default map layers & chat notices**: Updated default map layers (Topographic Background, Custom R2 Tiles, Roadways, Railways, Place Labels, and Official POIs on; Chunk Grid, Territories, Waterways, Airways, and Member Pins off) and set **Server notices** to default to **Minimized**.

### Improved
- **Marketplace & Admin Console polish**: Collapsed multi-button Marketplace actions now display a native `...` menu trigger, the Admin Marketplace editor uses a wider modal with a searchable categorized Lucide icon picker, and client bundle chunking was optimized for faster loading.

### Fixed
- **Mobile/vertical map drawers**: Fixed an issue where opening drawers, sheets, or dialogs on the map page in a vertical viewport froze the site by restoring pointer events on open modal overlays.

## 2026-12-18

### Added
- **About page**: Added a new **About** page under **Manage** displaying build time, build Git version, live changelog from this repository, and a bug report portal.
- **TFG Online icon & favicon**: Adopted the official TFG Online vector icon as the site favicon.
- **Server Chat notice display modes**: Added a 3-mode **Server notices** selector in Settings (**Hide**, **Minimized**, and **Full**).
- **Server Chat date dividers & compact notices**: Added centered day-change date indicators and collapsible join/leave summaries with **Expand** / **Fold** anchors in Minimized mode.

### Changed
- **Server Chat formatting**: Adopted 24-hour timestamps, removed the web-origin badge and username hover tooltips, and separated `<Server>` console messages into user-style grey rows.
- **Page loading transitions**: Replaced rectangular loading skeletons with smooth fade-out transitions, a brief grace period, a delayed centered activity spinner, and full-page fade-in.

### Improved
- **Marketplace & Admin Console polish**: Collapsed multi-button Marketplace actions now display a native `...` menu trigger, the Admin Marketplace editor uses a wider modal with a searchable categorized Lucide icon picker, and client bundle chunking was optimized for faster loading.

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
