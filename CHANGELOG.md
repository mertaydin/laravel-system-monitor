## v0.3.4 - 2026-12-22

- Pin the PHP setup action to the latest immutable 2.41.0 release across CI workflows.
- Keep GitHub Actions dependencies current and pinned to verified commits.

## v0.3.3 - 2026-11-26

- Extend PHPUnit compatibility through version 13 and update the supported Laravel Pint dependency range.

- Rebuild the printable report with a restrained editorial layout, strong typographic hierarchy, precise spacing, and print-first resource and component sections.
- Remove dashboard-style report cards in favor of a clean technical document suitable for operational review.
- Refresh dashboard CSS and JavaScript cache keys.

## v0.3.2 - 2026-11-26

- Rebuild the PDF report with a restrained, print-first A4 layout, a clear health summary, readable resource utilization bars, and a structured component table.
- Improve report hierarchy, spacing, pagination, and status legibility while retaining Turkish and English labels.
- Align dashboard CSS and JavaScript cache-busting values with v0.3.2.

## v0.3.1 - 2026-11-26

- Align dashboard CSS and JavaScript cache-busting query values with the package release version.

## v0.3.0 - 2026-11-26

- Rebuild the PDF export as an editorial-style infrastructure overview with a dark executive summary, health counters, circular resource charts, and a two-column service inventory.
- Replace the previous compact report/table layout with a distinct visual hierarchy and clearer status presentation.
- Refresh the published dashboard JavaScript asset version.

## v0.2.9 - 2026-11-26

- Localize the export format dialog and its descriptions according to the dashboard language, including Turkish.

## v0.2.8 - 2026-11-26

- Redesign the PDF export as a clean, compact A4 system status report with a clear health summary, resource utilization, and readable service table.
- Add Turkish and English report labels, improve status classification, and tighten print pagination and table readability.

## v0.2.6 - 2026-11-26

- Redesign the printable PDF report with a polished A4 layout, clear status summary, resource cards, and readable component table.

## v0.2.5 - 2026-11-26

- Add a printable PDF report with current resource-utilization charts and a point-in-time metric table to the existing Export Report action.
- Keep JSON and text report exports available and refresh published dashboard asset cache keys.

## v0.2.4 - 2026-11-26

- Animate the memory, disk, and system-load gauge rings from empty to their measured values after the dashboard renders.
- Use a smooth 2.2-second transition and respect reduced-motion accessibility preferences.
- Refresh published dashboard asset cache keys so updated JavaScript and CSS are loaded after upgrading.

## v0.2.3 - 2026-11-22

- Add `barryvdh/laravel-ide-helper` as a development dependency, selecting a compatible release for the supported Laravel versions.
- Run Laravel Pint across the PHP codebase and add an automated formatting workflow.

## v0.2.2 - 2026-11-19

- Add the shared security CI baseline: Composer audit, PHPStan/Larastan, changed-file Pint checks, PHP syntax validation, and automated tests.
- Add weekly Dependabot updates and resilient Composer dependency resolution.

## v0.2.1 - 2026-11-19

- Add security CI with Composer vulnerability auditing, PHPStan/Larastan analysis, Pint checks, PHP syntax validation, and automated tests.
- Add weekly Dependabot updates for Composer dependencies and GitHub Actions.

# Changelog

## v0.1.30 - 2026-11-19

- Refresh the live dashboard screenshot and README screenshot documentation.


## v0.1.29 - 2026-11-19

- Recapture the live dashboard screenshot, including the unhealthy database alert and animated warning border.
- Refresh the README screenshot documentation.

## v0.1.28 - 2026-11-19

- Document force-refreshing published dashboard assets after package updates.

## v0.1.27 - 2026-11-19

- Keep unhealthy-card red neon animation independent from both global and per-card sound preferences.
- Re-evaluate visual alert state whenever sound preferences change and on dashboard initialization.


## v0.1.26 - 2026-11-19

- Keep the animated red neon border active on every unhealthy metric card even when its alert sound is muted individually or globally.
- Decouple visual health highlighting from sound preferences; mute controls now affect audio only.


## v0.1.25 - 2026-11-19

- Include the browser-captured dashboard screenshot showing the real database failure neon alert state in the tagged release.



## v0.1.24 - 2026-11-19

- Replace the illustrative README preview with a browser-captured screenshot of the actual dashboard, showing a database connection failure and its neon alert state.
- Add an automated Playwright screenshot workflow.
## v0.1.23 - 2026-11-18

- Rebuild the README dashboard preview to reflect the current dashboard controls and monitoring cards, including per-card sound controls and refresh preferences.
- Update dashboard asset cache-busting versions to v0.1.22.
- Refresh documentation and dashboard assets for v0.1.23.


## v0.1.22 - 2026-11-18

- Refresh the README dashboard preview with the current server, PHP, database, cache, queue, and application health cards.
- Publish the refreshed documentation preview.


## v0.1.21 - 2026-11-18

- Fix per-card sound toggle initialization by attaching the control before reading its parent card state.
- Ensure per-card sound buttons remain visible and clickable.

## v0.1.20 - 2026-11-18

- Force per-card sound controls to remain visible and clickable across dashboard theme and button styles.
- Increase sound control stacking order and touch target size.

## v0.1.19 - 2026-11-18

- Replace the rotating card border with a thicker neon segment that travels around the fixed card outline.
- Persist sound preferences across page reloads while keeping settings isolated per browser tab.


## v0.1.18 - 2026-11-18

- Highlight each audible unhealthy metric card with an animated red neon border.
- Keep card highlighting synchronized with per-tab master sound and per-card mute settings.
- Tie audible alerts strictly to unhealthy metric cards so muted cards cannot trigger sound independently.


## v0.1.17 - 2026-11-18

- Isolate sound preferences per browser tab using session-scoped storage.
- Add an independent sound toggle to every metric card; muted cards no longer trigger alerts.
- Keep the dashboard-wide sound switch as a per-tab master control.


All notable changes to this project will be documented in this file.

## v0.1.16 - 2026-11-18

- Add repeating audible alerts while monitored metrics are warning or critical; stop when the dashboard returns to healthy.
- Add a dashboard sound toggle and persist the user's sound preference.
- Make manual refresh URLs unique to avoid browser and proxy cache hits.
- Bump dashboard CSS and JavaScript cache-busting versions.
- Keep refresh interval saves on a CSRF-protected form and return to the dashboard after saving.

## v0.1.15 - 2026-11-18

- Replaced JavaScript-dependent manual refresh with a native GET form.
- Replaced JavaScript-dependent automatic refresh with browser-native meta refresh, forcing fresh metric collection.
- Saved refresh interval through a standard CSRF-protected form and redirected back to the dashboard.
- Added cache-busting version query parameters for updated dashboard assets.

## v0.1.8 - 2026-11-18

- Publish the dashboard authorization callback and facade, with middleware enforcement and authorization tests.

## 0.1.1 - 2026-11-18

- Added English, Turkish, Arabic, Spanish, Hindi and Simplified Chinese dashboard translations.
- Added an in-dashboard language selector with session persistence and right-to-left layout for Arabic.
- Added a persistent dark/light theme switch with browser-local preference storage.
- Added translation publishing support.

## 0.1.0 - 2026-11-18

- Initial public release.
- Added server, PHP, Laravel, database, cache, queue and security collectors.
- Added a responsive dashboard with customizable, draggable metric cards.
- Added configurable snapshot caching and secure default middleware.
