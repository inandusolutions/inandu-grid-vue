# Changelog

All notable changes to **@inandu-solutions/grid-vue** are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Releases up to 0.2.2 are listed on the [GitHub Releases](https://github.com/inandusolutions/inandu-grid-vue/releases) page;
entries below start from the next release.

## [Unreleased]

## [0.6.0] - 2026-12-23

### Changed

- Depends on `@inandu-solutions/grid-core` `^0.2.0` (was `^0.1.6`). The core release is a maintenance one with no API change.
- Development dependencies and the GitHub Actions used by CI are updated to their latest compatible versions. No change to the public API.

## [0.5.3] - 2026-11-20

### Added

- `confirmDelete` (prop of `<InanduGrid>`, option of `useInanduGrid`): `(rows) => boolean | Promise<boolean>` decides whether a row delete or the bulk delete goes ahead, so an app can show its own dialog instead of `window.confirm()`. It replaces `deleteConfirmMessage` / `bulkDeleteConfirmMessage` when set; without it nothing changes. A rejection or a throw counts as not confirmed, and a second click while a promise is pending is ignored.
- `initialState` (same two places): the saved state to start from instead of reading `localStorage`, for server-rendered apps. The first draw has it on the server and on the client, with no jump after mount.
- `mapResponse` option of `useInanduGridServer`, for a backend whose reply is not `{ data, total }`.
- `npm run check:css-sync`: compares this repo's stylesheet with grid-react's, with the framework names set aside.

### Changed

- **Events:** `selectionChange` no longer fires with an empty selection when the grid mounts, and `sortChange`, `filterChange` and `pageChange` no longer fire when the state saved under `stateKey` is put back. They report what the user does. A server-side grid still gets the restored query once, through `queryChange`.
- `useInanduGridServer` checks the reply: `data` must be an array and `total`, when present, a number of 0 or more. A wrong shape now sets `error` and keeps the rows on screen, where it used to show an empty grid with a total of 0. A reply without `total` takes the number of rows received as the total (it was 0).
- The `src/core` folder that only re-exported `@inandu-solutions/grid-core` is gone; the source imports the package directly. No change for users of the package.
- Needs `@inandu-solutions/grid-core` `^0.1.6` (was `^0.1.5`). The saved state under `stateKey`, the delete confirmation (`confirmDelete`, `deleteConfirmMessage`) and the check of a server reply now run on `grid-core`'s `readSavedGridState` / `writeSavedGridState` / `clearSavedGridState`, `createDeleteConfirmation` and `parseServerResponse`, the code grid-angular and grid-react use too. No change in behaviour.

### Fixed

- With a `stateKey`, the first draw used the defaults and then jumped to the saved sort, filters and widths; in `serverSide` mode that also sent a request with the default query before the saved one. The saved state is now restored while the grid is set up, so the first draw has it and there is a single request. A page being hydrated still restores after mount, so the server and client markup match.
- Rendering on the server: a delete that only has a confirm message is not carried out (`window.confirm()` cannot ask there), instead of failing.

## [0.5.2] - 2026-11-19

### Fixed

- Row editing: cancelling and then editing the *same* row again, while an `asyncValidator` from the first attempt is still running, no
  longer saves the first attempt when the validator returns. The grid now tells the attempts apart instead of comparing the row alone.
  The same applies to adding a row (`onRowCreate`).
- Row editing: an `asyncValidator` that throws (a network error, say) is shown as the message of its field and the row stays in edit
  mode. Before, the click was left with an unhandled promise rejection and no message.
- `virtual-scroll` with the keyboard: a fast run of ArrowDown or PageDown no longer loses keys at the edge of the window, Ctrl+End goes
  to the last row of the data (it stopped at the last mounted row), and if the focused cell scrolls out of the window focus waits on the
  grid and returns to the cell, instead of falling to `<body>`. The scrollable area is focusable by code (`tabindex="-1"`).

### Added

- `ACCESSIBILITY.md`: what is checked automatically, the keyboard table, and a manual checklist. The README documents the fixed row
  height of `virtual-scroll` as a known limitation.
- Column option `asyncValidatorError`: what the user sees when the `asyncValidator` itself fails (it throws or rejects), as opposed to
  answering with a message. It receives what was thrown and returns the text to show, so technical or server messages can be kept out of the
  interface. Without it the `message` of an `Error` is shown, and a fixed generic text ("Validation could not be completed") for anything
  that is not an `Error`; before, a thrown object showed as `[object Object]`.

### Changed

- Depends on `@inandu-solutions/grid-core` `^0.1.5` (it was `^0.1.4`). 0.1.5 fixes `truncatePdfText`, which cut an emoji in half in the PDF export.

- Row editing: typing while an `asyncValidator` is still checking a Save now invalidates that check. The older values are not saved, what
  was typed is kept, and pressing Save again checks and saves the new values. Before, the older values were saved and the new typing was
  silently discarded. Applies to adding a row too.

- The default stylesheet (`@inandu-solutions/grid-vue/style.css`) makes the checkboxes (select all, row selection, column toggle, boolean cells) at
  least 24x24 CSS px, the target size of WCAG 2.2 SC 2.5.8, as `grid-angular` does. They were 13px. Only the checkbox box changes; rows keep their height.

## [0.5.1] - 2026-11-19

### Changed

- Depends on `@inandu-solutions/grid-core` `^0.1.4` (it was `^0.1.3`). 0.1.4 stops the published declarations from importing the types of
  `jspdf`, an optional peer: with `skipLibCheck: false` and no jspdf installed they raised `TS2307`. `jspdf` stays an optional peer of this
  package for PDF export. No change to this package's own API.

### Added (tooling, no effect on the published code)

- CI checks for the package: the exported API against the committed `api/public-api.txt` (`npm run api:check`), size budgets, lazy `jspdf`
  and tarball contents (`npm run check:package`), and a smoke test that installs the packed tarball in an empty project, type-checks a
  vue consumer and loads the ESM and CJS entries (`npm run smoke:package`). The cross-browser e2e job runs in the official Playwright image.

## [0.5.0] - 2026-11-05

### Added

- **Accessibility.** The table is an ARIA grid (`role="grid"` with `row`, `columnheader` and `gridcell` roles). The grid is one
  tab stop (the first header cell); the arrow keys, Home/End (Ctrl for first/last cell) and PageUp/PageDown move between
  cells; Enter or Space on a header cell sorts. The polite live region now announces loading and errors as well as an empty
  result (WCAG 4.1.3). **Breaking for tests:** query cells by `gridcell` (they were `cell`) and the table by `grid`.
- **Props shared with `grid-angular`:** `loading`, `error`, `dir`, `theme`, `id`, `width`, `filter`, `filterPlaceholder`,
  `showTotals`, `customTranslations`, `pinnedTopRows`, `pinnedBottomRows`, `stateKey` (+ `persist`) and the events
  `sortChange`, `filterChange`, `pageChange`. `filter` and `showTotals` default to `true` here (opt-in in Angular), to keep
  the current behaviour.
- `stateKey` saves column widths/order/visibility/pins, sort and filters to `localStorage` and restores them on mount. What is
  read back is validated (`sanitizeGridState`); `persist` leaves parts out (the search text and filters can hold personal
  data). `useInanduGrid` returns `clearPersistedState()`.

### Fixed

- `printTable` opens the print page through a `Blob` URL with `noopener` instead of writing it with `document.write` into a
  same-origin window: the page has no `window.opener` and shares nothing with the app. The page prints itself once loaded.
- **`jspdf` is an optional peer dependency** instead of a dependency. A project that never exports PDF no longer installs
  it (and its `core-js` postinstall script). Install it with `npm install jspdf` to use PDF export; without it the export
  rejects with a clear message.

## [0.4.0] - 2026-11-05

Requires `@inandu-solutions/grid-core` ^0.1.2.

### Fixed

- **Pasting is strict and follows the grid's locale.** A number is read with the locale's separators (`1.234,56` in `es`),
  a numeric date in the order the locale writes it, and a boolean through a dictionary. Text a column cannot hold
  (`Infinity`, `0x10`, an ambiguous date, a word that is no boolean) is skipped instead of clearing the cell.
- **Sorting follows the column type**: text in a number or date column is compared as a number or a date (`'9'` before `'10'`).
- A numeric column shows an empty or blank cell as empty and a boolean as itself, not `0` / `1`; a `min` / `max` of `0` in a
  column filter now filters.

### Added

- `timeZone` on a column definition: the zone dates are shown and filtered in (`'local'`, `'utc'` or an IANA name such as `'America/Bogota'`).
- Date formats accept `MMM` / `MMMM` (month name in the grid's locale) and `[literal text]`.

## [0.3.0] - 2026-11-04

### Changed

- The framework-agnostic core is now the `@inandu-solutions/grid-core` package (a dependency) instead of a copy in
  `src/core`, shared with the Angular and React grids. With it come the fixes made there: a bare `yyyy-mm-dd` cell is
  read as a local calendar day (it showed the previous day west of UTC), CSV cells that start with `=`, `+`, `-`,
  `@`, a tab or a carriage return are prefixed with a quote so a spreadsheet does not run them as formulas, the
  Excel export drops characters XML cannot carry, `downloadBlob` revokes its URL a second after the click, and tree
  flattening terminates on cyclic data.
- `useInanduGridServer` accepts its options as a plain object, a ref or a getter. `url` and `extraParams` are read on
  every request, and changing them requests the current query again, so a reactive tenant id or endpoint now works.
  A plain object behaves as before.
- `extraParams` still replace a parameter of the same name that the grid sends (`page`, `pageSize`, `sort`, a column
  filter), as before, but now log a one-time console warning for that key so an accidental collision is not silent.

### Documentation

- `extraRowFilter` now says that its identity must be stable: a new function on every parent render re-filters and
  re-sorts all rows each time.

### Added

- `rowId` (a field name or a function) on `<InanduGrid>` and `useInanduGrid`: selection, tree expansion and
  master-detail expansion are remembered by that key instead of by the row object. Without it the row's `id`
  field is used when present, otherwise the row object, as before. See the README.

### Fixed

- Selection and expanded rows were lost whenever `rows` held new objects for the same rows (a server-side page
  change, `reload()`, a refetch). They are now kept by key, and the selected rows from other pages stay selected.
- With tree data, a new `rows` array (for example a derived one) undid the user's expand and collapse. Default
  expansion now applies once per node, when its key first appears.
- Row `:key`s fell back to the row index when `id` was missing, so sorting, filtering or drag-reorder could attach
  edit state to the wrong row, and the string id `"1"` collided with index 1. Keys are now unique and stable per row.
- Server-side set filter: a value that contains a comma (`Smith, John`) no longer turns into two values. When any set-filter
  value has a comma, is empty or has leading/trailing spaces, the request sends every `{field}_in` once per value and adds
  `inEncoding=repeat`; otherwise the comma form is unchanged, so older servers keep working.
- Server-side set filter: unticking every value (an empty set) now sends `{field}_none=1` and matches no rows, as it does
  client-side. Before, the empty set was dropped and every row came back. Needs `Inandu.Grid.Extensions` 0.7.0 or later;
  an older server ignores the parameter and behaves as before.

## [0.2.3] - 2026-11-04

### Accessibility

- Column headers expose `aria-sort` (`ascending` / `descending` / `none`).
- Data rows expose `aria-selected` when the grid is `selectable`.
- With `pageSize`, `virtualScroll` or `serverSide`, the table exposes `aria-rowcount` (both header rows
  included), so assistive technology can say "row 3 of 240" although only a page is in the DOM.
- A visually hidden polite live region (`role="status"`) announces an empty result. The message now appears
  twice in the DOM (the visible cell and the live region): in your own tests, query it inside the table
  (`within(screen.getByRole('table'))`).

The table keeps its native `table` role on purpose: `role="grid"` promises arrow-key cell navigation, which this
grid does not implement.

[Unreleased]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.5.3...v0.6.0
[0.5.3]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.4.0...v0.5.0
[0.3.0]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/inandusolutions/inandu-grid-vue/compare/v0.2.2...v0.2.3
