# Changelog

All notable changes to re-Linked.

---

## v1.0.4

### Added

- Keyboard navigation: arrow keys (← → or ↑ ↓) step between board columns, active right after page load
- Context menu: copy a favorite's link
- Save a domain icon to a file via the native save dialog

### Changed

- Removed the sidebar: page navigation and page actions moved to the top bar; on mobile they live in a slide-out drawer
- The app logo is now drawn by the app itself with accent colors matching the selected theme
- Reworked the mobile layout: adaptive cards, dialogs keep margins on small screens, export toolbar buttons wrap
- Columns are centered when the board fits the window width
- Collapsing a column shrinks it to a narrow strip with a vertical title
- Adjusted spacing between the board, the top bar and the footer
- Removed the focus highlight from buttons and the board
- Click counters are no longer shown on the board and the dashboard

### Fixed

- Drag-and-drop reordering of columns, categories and favorites stopped working after the first move
- The column collapse button was invisible on the light theme
- Scrolling the board could skip a column standing next to a collapsed one

## v1.0.3

### Added

- Privacy mode: press Ctrl+\ to blur and hide the favorites board content, press again or click to restore

## v1.0.2

### Added

- Third-party licenses included
- Documentation now ships with the app

### Fixed

- License information updated
