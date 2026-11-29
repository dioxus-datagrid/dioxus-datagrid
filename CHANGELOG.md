# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crates follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security

- Lockfile raised past the RustSec advisories for `url`, `cookie`, `rustix`, `quinn-udp`, `quinn-proto`,
  `tokio`, `webpki-roots` and `rustls-webpki`, all transitive through dioxus. The fullstack example moves to
  `rusqlite` 0.41 (patched SQLite) and so to Rust 1.89; the library crates keep their MSRV of 1.88. The
  `chrono` "unmaintained" notice is acknowledged until it is replaced (`docs/DECISIONS.md` ADR-0049).

## [0.13.1] - 2026-10-19

Excel export, which completes Phase 13: `rust_xlsxwriter` 0.100 moved to `zip` 9, so it resolves again
(`docs/DECISIONS.md` ADR-0040, ADR-0048). Additive: nothing in 0.13.0 changes, so this is a patch release.

`data_grid_export` needs the new `datagrid-export` feature and `save_bytes`, so its `component.json` asks for
`0.13.1`; the other registry components still ask for `0.13`.

### Added

- Excel export. `datagrid_export::to_xlsx` (feature `xlsx`) writes the table an export builds as a workbook:
  numbers, booleans and dates as such, so a column sums and sorts in Excel; a column's number format (grouping,
  decimals, percent, a currency symbol before or after the number as the grid put it, a date pattern); the
  header in bold, kept in view and filterable; groups as an outline Excel can fold, with their aggregates and
  the totals; one header row per level of column group. Text is always text, never a formula, so nothing
  needs defusing as in a CSV. `dioxus_datagrid::save_bytes` hands a binary file to the browser like
  `save_file` does a text one, and `data_grid_export` gains an "Export as Excel" button (`excel`, `xlsx`
  options; `GridLocale::export_xlsx`) (`docs/DECISIONS.md` ADR-0048). Read back with ExcelJS in Chromium and
  WebKit; not opened in Excel itself.
- `Value::date_parts` and `Value::iso_date` in `datagrid-core`, and the type `DateParts`: a way to read a date
  without `chrono`.

### Fixed

- A date reached the CSV and Excel writers as the text shown, not as a date, when the application enabled
  `chrono` for `dioxus-datagrid` but not for `datagrid-export` (features add up across a build, and the
  writers looked for a variant of their own feature). They read dates through `Value::date_parts` and
  `iso_date` now, so `chrono` on `datagrid-export` is no longer needed for dates.

## [0.13.0] - 2026-10-17

The UI around the grid: Phase 14. A context menu, a toolbar, right-to-left text and a layout for narrow
screens. Excel export, the rest of Phase 13, follows in a later minor release, once `rust_xlsxwriter` can be
resolved again (`docs/DECISIONS.md` ADR-0040).

`data_grid_toolbar` and `data_grid_context_menu` are new registry components, and every registry component
now requires 0.13: they use the new `dioxus-datagrid` APIs, so none resolves until the crates are on
crates.io. One change to what you may have styled: the list the column picker opens is
`[data-columns-menu]` inside `.dg-columns`, not `.dg-columns-menu`.

### Added

- A layout for narrow screens. `GridOptions::compact_below(width)`, or the `compact_below` prop of `data_grid`,
  lays rows out as cards when the grid is narrower than `width` pixels: each cell says which column it is
  (`data-label`), the header stays for a screen reader but out of sight, nothing is pinned or scrolls sideways,
  and the column filters move behind a "Filters" button into a sheet from the bottom edge. The form that
  edits a row comes up from the bottom edge too. It follows the width of the grid, not of the window, and
  is off unless asked for. A grid that virtualizes its rows or its columns is never compact
  (`docs/DECISIONS.md` ADR-0047). New: `GridHandle::is_compact`, the primitives `GridSheet` and
  `GridCompactSheet`, `data-compact` on the grid's root and on its two dialogs; `GridLocale` gains
  `filters` and `close`.
- A toolbar: the registry component `data_grid_toolbar` puts the search box, the add, edit and delete buttons,
  entries of your own and, at the end, the row count and the column picker in one row above the table. Your
  entries are its `children`, so a `DataGridExport` or a plain button stands in it; every part has a prop to
  switch it off. It is a `group`, not a `toolbar`, so a search box inside it keeps its arrow keys
  (`docs/DECISIONS.md` ADR-0046). New in `dioxus-datagrid`: the primitives `GridCount` and
  `GridColumnPicker`; `GridLocale` gains `toolbar`. `data_grid` now builds its own count and picker from
  them, and the list the picker opens is `[data-columns-menu]` instead of `.dg-columns-menu`. The grid's own
  `searchable` and `column_picker` and the editor's `toolbar` stay; turn them off when you use the component.
- A context menu: a right click, `Shift+F10` or the menu key on a cell or a column header.
  `GridContextMenu` in `dioxus-datagrid` and the registry component `data_grid_context_menu`. A header
  offers what the column menu offers; a cell offers Copy, Copy row and, where the grid can, Select or
  Deselect row, Show or Hide details, Edit and Delete; an application adds entries of its own with
  `ContextEntry::new` and a callback. It follows the WAI-ARIA menu pattern, opens at the pointer or under
  the focused cell, and moves back inside the window on either axis. Where a target has nothing on
  offer, or no menu is mounted, the browser keeps its own (`docs/DECISIONS.md` ADR-0045). New:
  `ContextTarget`, `ContextEntry`, `ContextMenuState`, `GridHandle::context_menu_entries`,
  `open_context_menu`, `close_context_menu`, `run_context_entry`; `GridLocale` gains `context_menu`,
  `context_copy`, `context_copy_row` and `context_deselect_row`.
- Right-to-left text. `GridOptions::direction(Direction::Rtl)` — or the `direction` prop on `data_grid`,
  which also sets `dir` on the whole component — tells the grid which way it reads, which it cannot read
  from the page (`docs/DECISIONS.md` ADR-0044). It mirrors the arrow keys (`NavKey::in_direction`), the
  keys that open and close a group, `Alt`+arrow on a header, the edge a column is dragged by, and the
  sign of the keyboard's sideways scroll, which was wrong the first time in right-to-left text; and it
  puts the line at the edge of a pinned block on the side that faces the other columns, and the resize
  handle and the column menu at the end of the line. `Direction` is new in `datagrid-core`,
  `GridHandle::direction` and `is_rtl` in `dioxus-datagrid`. Without it nothing changes. Measured in
  Chromium and WebKit; not checked: Firefox, detail rows, the editor dialog, real Arabic or Hebrew text.

## [0.12.0] - 2026-10-16

Export and print: most of Phase 13. Excel is not in it: `rust_xlsxwriter` needs `zip` 8, every 7.x and
8.x of which is yanked, so it cannot be resolved today (`docs/DECISIONS.md` ADR-0040); it follows when
upstream moves to `zip` 9. PDF is the browser's "Save as PDF" on the printed table (ADR-0042).

### Added

- Export, the first part of Phase 13. `datagrid_core::export_table` builds the table an export
  writes — the visible columns in the grid's layout order, the rows as sorted, filtered and
  grouped, every cell as a typed `Value` and as the text the grid shows, group headings, and the
  aggregates — for the current view or for every filtered row (`ExportScope`). `layout_order` is
  that column order, now the one place that knows it. The new crate `datagrid-export` writes it as
  CSV (feature `csv`, no dependency): values or shown text, any delimiter, an opt-in byte order
  mark for Excel, and text that a spreadsheet would run as a formula defused (`docs/DECISIONS.md`
  ADR-0040).
- Saving a file: `dioxus_datagrid::save_file(name, mime, text)` hands text to the browser as a
  download, through `document::eval` (ADR-0041), and `GridHandle::export_table(scope)` builds the
  table from the grid's own rows, columns and state — `None` where it cannot, for every filtered row
  of a grid that loads from a server. The registry component `data_grid_export` puts a button in
  front of both (`GridLocale` gains `export_label`, `export_csv` and `print`). Excel waits for
  `rust_xlsxwriter` to move to `zip` 9, whose 8.x are all yanked.
- Exporting the rows of a grid that loads them from a server. `GridHandle::export_all(max_rows)`
  fetches every row that passes the filters, a thousand at a time, from the same `DataSource`, with
  the sort, filters and search the grid shows, and builds the table an export writes; a grid with
  every row in memory answers at once. More matching rows than `max_rows` is
  `ExportError::TooMany`, found out from the first page; a failed page is `ExportError::Source` and
  no table. The rows come flat, without groups (ADR-0043). `data_grid_export` uses it, disables its
  buttons while it loads, and reports an error (`GridLocale` gains `export_busy`, `export_failed`
  and `export_too_many`); `examples/fullstack` has a "Download CSV" button, tested against SQLite.
- `examples/export`: a grid with groups, totals and awkward values (a comma, a quotation mark, a name
  that is a formula) that downloads and prints its rows, with the CSV it would write shown beside it. It
  depends on `dioxus-datagrid` and `datagrid-export` alone, the way an application does.
- Printing. `datagrid_export::to_html` (feature `html`, no dependency) writes the export as an HTML
  table whose header repeats on every sheet, with every cell escaped; `dioxus_datagrid::print_html`
  prints it in place of the page; `data_grid_export` has a Print button for it. What is printed is
  the export, not the grid, so a paged or virtualized grid prints every row for `ExportScope::Filtered`
  (ADR-0042). Checked by hand: "Save as PDF" in a browser, where the header shows on every page, and the download in a Windows desktop build, which shows a dialog. Not checked: a printer, macOS and Linux webviews.

## [0.11.0] - 2026-10-16

Wide grids, and what a paste leaves out. Not a roadmap phase: column virtualization was taken ahead
of its turn in Phase 15 (`docs/DECISIONS.md` ADR-0039), which is why 0.11.0 is not Phase 13.

### Added

- Column virtualization, for grids with more columns than a screen holds.
  `GridOptions::virtual_columns(overscan)` — or `virtual_columns` and `column_overscan` on
  `data_grid` — renders only the columns in view, the overscan beside them and the pinned ones; the
  scrollbar, `aria-colcount` and the keyboard still cover every column. Every cell, header and
  footer cell then names its own track with `grid-column`, because the rows are CSS subgrids and a
  missing cell would otherwise shift the ones after it (`docs/VERIFICATION.md` §20). New:
  `ColumnWindow`, `GridHandle::column_window`, `renders_cell`, `cell_placement`, `auto_track` and
  `record_viewport_width`, `Layout::viewport_width`, `ColumnSpec::floor_width`,
  `DEFAULT_AUTO_COLUMN_WIDTH`, and in `datagrid-core` `visible_columns`, `column_offset` and
  `reveal_scroll_left`. Columns need widths the grid can know without laying them out: a fixed one
  is itself, an automatic or fractional one counts as its `min_width` (96px for an automatic one
  with none). Taken ahead of its turn in Phase 15 (`docs/DECISIONS.md` ADR-0039).
- A paste says what did not fit. `PasteReport` has a new field, `dropped`: the rows of a pasted
  block that found no row to land on, because a paste never adds rows and never reaches onto the
  next page. The status line names them, from the new `GridLocale::paste_dropped` and
  `paste_dropped_one`, next to the refused rows it already named. Found by hand: pasting two rows
  onto the last row of a page wrote one and said "Saved" (`docs/VERIFICATION.md` §15).

### Changed

- `PasteReport` has a new public field and `GridLocale` two, which is a breaking change only for
  code that builds either with a struct literal rather than from `..Default::default()`. So have
  `GridOptions` (`virtual_columns`) and `Layout` (`viewport_width`).

### Fixed

- Under a multi-level header, the keyboard revealed the wrong row of a grid with `row_height`:
  `reveal_focus` took the focused row minus one header row, where the header has two or more. A cell
  moved to with the arrow keys could stay under the sticky header. It now counts the header rows the
  grid has (`GridHandle::focus_data_row`); found while building column virtualization.

### Removed

- The Phase 12 clipboard spike (`playground/src/clipboard_spike.rs`,
  `tests/e2e/clipboard-spike.spec.ts`). Its four questions are answered, the last of them by hand
  on 2026-10-15: a real `Ctrl+V` does deliver a `paste` event to a page whose focus is on a grid
  cell, in the browser and in a desktop build. What it measured stays in `docs/VERIFICATION.md` §15.

## [0.10.0] - 2026-10-05

### Added

- Cell selection, separate from row selection: `GridOptions::cell_selection(CellSelectionMode::Range)`
  — or the `cell_selection` prop on `data_grid` — lets a click, `Shift`+click and `Shift` with the
  arrow keys grow a rectangle of cells. `CellRange` in `datagrid-core` holds it as an anchor and a
  moving end, so the same rectangle grows and shrinks; every data cell carries `aria-selected` and
  `data-cell-selected`. `GridHandle` gains `cell_selection_mode`, `cell_range`, `is_cell_selected`,
  `selected_cell_count`, `select_cell`, `extend_cell_selection` and `clear_cell_selection`.
- Copying. `Ctrl+C` (`Cmd+C` on macOS) puts the selection on the clipboard as tab-separated text: the
  selected rectangle, else the selected rows with every visible column, else the focused cell. Cells
  are copied as the grid shows them, formatted by its locale, and a cell holding a tab, a line break
  or a quotation mark is quoted so a spreadsheet reads the block back unchanged. `to_tsv` and
  `tsv_field` in `datagrid-core` build the text; `GridHandle::copy_text`, `copy_selection`,
  `cell_text` and `can_copy` are the grid's side of it.
- Row reordering. A column declared with `Column::new("order", "").drag_handle()` gives every row a
  handle that drags it into another place, and `Alt+Shift+ArrowUp` / `Alt+Shift+ArrowDown` do the
  same from the keyboard; `Escape` calls off a drag. The grid reports the move and the application
  makes it: `RowMove { row, from, to }` carries indices into the rows the grid was given, `to` is
  where the row ends up, and `RowMove::apply` — or `move_row` in `datagrid-core` — does it to a
  `Vec`. `GridHandle::set_row_move`, `can_reorder_rows`, `move_row_by` and the drag's own
  `start_row_drag`, `drag_row_over`, `finish_row_drag` and `cancel_row_drag` are the grid's side of
  it. Built from pointer events rather than HTML drag and drop, so it works in WebKit; a touch
  scrolls the page instead of dragging (see `docs/DECISIONS.md` ADR-0037). Not offered while the
  grid is sorted or grouped, where the order on screen is not the rows' own.
- Detail rows. A column declared with `Column::new("expand", "").expander()` gives every row a
  button that opens a detail row under it, holding whatever `GridHandle::set_detail_rows` renders
  for that row — a nested grid included. The detail row is a row of the view: it has its own
  `aria-rowindex`, `aria-rowcount` counts it, it follows its row through sorting and filtering, and
  it takes a place on the page. `ViewRow::Detail` and `compute_view_with_details` in
  `datagrid-core` put it there; `toggle_detail`, `is_detail_expanded`, `row_has_detail`,
  `can_expand_details`, `collapse_all_details` and `detail_id` are the grid's side of it. Not
  available in a virtualized or remote grid, where a row of its own height would put every row
  after it in the wrong place.
- A checkbox column: `Column::new("select", "").checkbox()` shows a checkbox in every row that
  selects it and a "select all" in its header, drawn by the grid because only the grid knows what is
  selected. The header's box covers the rows on show — with paging, the current page — and shows the
  third state, a real `indeterminate`, when only some of them are selected. Neither box is a tab
  stop: `Space` on a row toggles it, `Space` on the header cell toggles them all, and a click
  toggles rather than adds. `SelectionExtent` in `datagrid-core` names the three states;
  `GridHandle::visible_selection` and `toggle_select_all` are the grid's side of it. Copying leaves
  the column out — it is a control, not a value.
- Pasting. `Ctrl+V` (`Cmd+V` on macOS) writes tab-separated text into editable cells, starting at the
  corner of the selected rectangle or at the focused cell; a single pasted cell fills the whole
  rectangle. Nothing grows the grid — what hangs over the last column or row is dropped — a column
  that cannot be edited keeps its value but holds its place in the block, and a row whose value is
  refused stays as it was, counted in `PasteReport::refused` and reported in the status line. Each
  written row is saved the way a committed edit is. `from_tsv` in `datagrid-core` reads the text,
  `GridHandle::paste_text` writes it; the clipboard cannot be read on demand, so pasting arrives from
  the real `paste` event (see `docs/DECISIONS.md` ADR-0033).

#### Registry

- `data_grid_detail` and `data_grid_reorder`, two add-ons that say what a detail row shows and what
  a moved row does. Both render nothing of their own: what they turn on is drawn and styled by
  `data_grid`.

### Changed

- `GridLocale` has nine new fields: `paste_refused` and `paste_refused_one` for the message a
  partly refused paste shows, `select_all` and `select_row` for the names of a checkbox column's
  boxes, `expand_row`, `collapse_row` and `detail_column` for a detail row's button and its column,
  and `drag_row` and `reorder_column` for a drag handle and its column. `ColumnSpec` has three new
  public fields, `checkbox`, `expander` and `drag_handle`, and `ViewRow` a new variant, `Detail`.
  Code that builds a locale or a column from `..Default::default()`,
  `GridLocale::german()` or `ColumnSpec::new` is unaffected; a `match` on `ViewRow` needs an arm for
  the new variant, which the enum being `#[non_exhaustive]` already asked for.
- `GridOptions` has a new public field, `cell_selection`. With `CellSelectionMode::Range` set,
  `Shift`+arrow grows the cell rectangle instead of extending the row selection; `Space` still
  selects rows. Without it nothing changes.

### Fixed

- `dioxus-datagrid` re-exports everything `datagrid-core` makes public, so an application needs
  this one dependency. A type that cannot be named is no help: `GridQuery::sort` is a
  `Vec<SortState>`, so writing a `DataSource` meant depending on the core crate as well. `SortState`,
  `PageState`, `ColumnSpec`, `Selection`, `SelectionExtent`, `GroupSpan`, `RowSpans`, `move_row`,
  `to_tsv` and `from_tsv` among others now have a name here, and `dioxus_datagrid::datagrid_core`
  is the whole crate for anything this list has not caught up with.
- A `class` on `data_grid` joins the component's own instead of being dropped. A component that
  writes a class *and* spreads the caller's attributes onto the same element puts two `class`
  attributes on it, and then one of them loses: a browser reading server-rendered HTML keeps the
  first, `setAttribute` keeps the last. `merge_class` in `dioxus-datagrid` joins them; `data_grid`,
  `data_grid_editor` and `data_grid_group_panel` all use it.
- A `ColumnWidth::Fraction` column no longer collapses where the fixed columns already fill the
  grid. A bare `1fr` is `minmax(auto, 1fr)`, and a cell that hides its overflow has an automatic
  minimum of nothing, so the column vanished rather than shrinking. It is laid out as
  `minmax(<min_width>px, <n>fr)` now, from the column's `min_width` or else
  `DEFAULT_MIN_COLUMN_WIDTH`, and the grid scrolls as it does for any column too narrow for its
  rows.

## [0.9.0] - 2026-09-27

### Added

- Column order. `GridState::column_order` decides what order the columns are shown in, and survives
  columns being added, renamed or dropped. `GridHeader { reorderable: true }` makes headers
  draggable onto one another and answers `Alt+Shift+ArrowLeft` / `Alt+Shift+ArrowRight`, which take
  the focus along; `data_grid` has a `reorderable_columns` prop.
- Pinned columns. `.pin(Pinned::Start)` on a column, or `GridState::pinned_columns` at runtime,
  holds it at an edge while the grid scrolls sideways. Pinned columns are laid out as a block at
  their edge whatever the column order says, and `aria-colindex` counts them where they are shown.
- Multi-level column headers. `.group("Customer")` puts a column under a group, nesting when called
  more than once; the header above the columns is derived from those groups, so reordering, hiding
  or pinning a column rearranges it too. `GridHandle::header_rows` and `focus_data_row` are what
  everything else counts rows from.
- `data_grid_column_menu`: a menu at every column header — sort, group, pin, hide, size back to
  content — following the WAI-ARIA menu pattern, opened with a click or `Alt+ArrowDown`. What a
  column offers is public as `column_menu_entries`, and `ColumnAction::apply` carries one out.
- `GridState::set_sort` and `clear_sort`, for picking a direction rather than cycling through them.
- Cells over several columns. `.span(|row| 3)` lets a column's cell cover the columns after it, row
  by row; they render no cell of their own. The wide cell carries `aria-colspan`, `aria-colindex`
  keeps counting in columns, and a span never leaves its pinned block or the row. `RowSpans` in
  `datagrid-core` resolves one row and is what the keyboard moves through.

### Changed

- **The minimum supported Rust version is now 1.88**, up from 1.85. `time` 0.3.47 fixes
  RUSTSEC-2026-0009 and needs 1.88, and an advisory with a fix available should be fixed rather
  than waved through; `docs/DECISIONS.md` ADR-0032 has the reasoning. No dependency in the
  lockfile needs more than 1.88.
- A cell over several columns, and a group over several column headers, is one stop for the arrow
  keys: `ArrowRight` moves to the cell after it instead of standing still, and a move that lands on
  a covered column lands on the cell covering it. Multi-level headers behaved differently in 0.8.0,
  where the arrow keys were silent inside a wide group.

### Fixed

- Column widths are measured from the grid root, once the DOM is committed, instead of by each
  header cell: Dioxus dispatches its resize event only on the element `GridRoot` sits on, so every
  auto-sized column had been recording the same page-wide number. `docs/VERIFICATION.md` §14 has
  the measurements.
- A header moved with the keyboard keeps DOM focus, so a second key press is not swallowed.
- A column header names itself with `aria-label`, so a button inside it does not end up in the
  column's name.
- Group rows, group footers and the totals row counted on the header being one row. With a
  multi-level header above a grouped grid, their `aria-rowindex` and the row the keyboard put them
  on were off by the number of group levels.

## [0.8.0] - 2026-09-21

### Added

- Grouping. `GridState::group_by` groups rows by one or more columns, outermost first; groups follow
  their column's sort and expand and collapse one at a time (`toggle_group`) or all at once. The
  state is serializable like the rest. `GridHandle` has `group_by_column`, `ungroup_column`,
  `set_group_by`, `toggle_group`, `set_all_groups_expanded` and `group_at`.
- Aggregates. `.aggregate(Aggregate::Sum)` — or `Average`, `Min`, `Max`, `Count`, or
  `Aggregate::custom` over the rows — under every group and under the whole grid.
  `GridLocale::format_aggregate` formats results in the column's format.
- A grouped grid is a WAI-ARIA treegrid: group headers carry `aria-level`, `aria-expanded`,
  `aria-posinset` and `aria-setsize`, and `ArrowRight`, `ArrowLeft`, `Enter` and `Space` expand and
  collapse them. `GridRow` renders group headers (`GridGroupRow`) and footers
  (`GridGroupFooterRow`) where the view has them.
- `GridFooter` shows the totals, stays reachable by keyboard as the last row, and reports its
  height so a virtualized body keeps rows out from under it.
- `GridGroupPanel`: drag a column header onto it, or pick a column from its list, to group; move and
  remove grouped columns, expand or collapse everything.
- Grouping on the server. `GridQuery` carries `group_by`, the expanded groups and the aggregates
  wanted; `Page` can carry a layout of group rows, the groups, the row count and the totals.
  `GridQuery::state`, `Aggregate::apply_query` and `Page::from_view` answer from rows in memory;
  `GroupedPage::plan` lays out a page from group counts, for SQL. Older servers and clients still
  understand each other.
- The `data_grid_group_panel` registry component, and totals in `data_grid`.
- `examples/server` groups in memory; `examples/fullstack` groups in SQLite, one `GROUP BY` per
  level, fetching only the rows the page shows.

### Changed

- The view is a list of rows of kinds (`View::rows`, `ViewRow`), which everything that addresses
  rows by position walks; `View::indices` stays as the data rows. `View::row_count` and
  `View::row_offset` are what `aria-rowcount` and `aria-rowindex` count. With grouping, pages
  count group headers and footers as rows.

## [0.7.0] - 2026-09-19

### Added

- Editing. Columns become editable with a setter of the field's own type,
  `.editable(|row, age: u32| row.age = age)`; what a user types is read as the column's kind of
  value and converted with the new `FromValue` trait, and refused with a message if it does not
  fit. `.edit` takes the raw `Value`, `.validate` checks a row after a column changed, `.choices`
  offers a list, and `.editor` replaces the editor with your own (`CellEditor`).
- Four ways to edit, set with `GridHandle::set_editing` and `Editing`: one cell at a time
  (`EditMode::Cell`), a whole row inline (`Row`), a row in a form dialog (`Dialog`), and cells
  collected into a batch (`Batch`). `Enter` or `F2` starts, `Enter` and `Tab` commit and move on,
  `Escape` cancels, `Delete` deletes.
  `GridHandle::clear_editing` makes the grid read-only again; changing the mode drops an unsaved
  batch.
- The grid never writes the data. `on_save`, `on_create`, `on_delete` and `on_batch_save` receive a
  token with the rows (`Save`, `Create`, `Delete`, `SaveBatch`); dropping it means success, `fail`
  reports an error. The callbacks may be `async`. While a save runs the grid shows the edited row,
  and takes it back if the save fails.
- Primitives: editors in `GridCell` (`GridCellEditor`), `GridEditDialog` for forms and new rows,
  `GridDeleteConfirm`, `GridEditToolbar` and `GridEditStatus`. Cells carry `data-editing`,
  `data-changed` and, in an editable grid, `aria-readonly`; rows carry `data-editing`,
  `data-deleted` and `data-saving`.
- In the core: `ColumnSpec::edit`, `editable`, `validate`, `choices`, `apply_edit` and
  `edit_text`, `EditError`, `FromValue`, `Changes` for batches and `changed_columns`.
- `GridLocale` has the texts for editing, in English and German.
- The `data_grid_editor` registry component: `DataGridEditor` inside a `DataGrid` makes it
  editable, with a toolbar, status line, form dialog and delete confirmation.
- `data_grid` takes children and provides its `GridHandle` as context, for add-ons like the editor.
- `examples/fullstack` saves edits through a server function that has rules of its own.

### Changed

- `FilterValue` is now `Value`, since edits write it too. `FilterValue` remains as a deprecated
  alias.

### Fixed

- The filter menu's panel no longer sticks out of the screen on phones: when it would, it is
  moved back inside with an inline `translate`.

## [0.6.0] - 2026-09-18

### Added

- Typed column filters: `ColumnFilter` holds conditions (`Condition`, with a `FilterOp` and
  `FilterValue` operands) joined by and or or. Operators per kind of value: contains, starts
  with, ends with, equals, not equals, less, at most, greater, at least, between, empty, not
  empty, and one of. Kept per column in `GridState::filters`, next to the filter bar's text.
- The filter bar understands `>100`, `<=`, `!=`, `=` and `a..b`. Plain text stays a substring
  test on text columns and means "equals" on number, date and boolean columns.
  `ColumnFilter::from_bar_text` gives servers the same reading.
- `GridFilterMenu`, an unstyled filter menu per column: one or two conditions, or a searchable
  value list with counts. The `data_grid` component shows it with `filter_menu: true`.
- `distinct_values` and `DistinctValues` for value lists, among the rows that pass every other
  filter. `DataSource::distinct_values` answers them remotely; it has a default, so existing
  sources compile unchanged.
- `GridHandle::set_column_filter`, `column_filter`, `clear_column_filters`, `is_filtered`,
  `value_kind`, `distinct_values`, `column_template` and `pickable_columns`.
- `ValueKind`, and `ColumnSpec::kind` / `Column::kind` to declare it. Otherwise it is read from
  the rows.
- `GridLocale` has the filter menu's texts and operator names, in English and German.
- Filtered header cells carry `data-filtered`.
- `examples/fullstack` translates every operator, and/or and value lists into SQL, tested
  against the grid's own filtering.

### Changed

- A column with a value is filterable even without `filter_by`, so it gets a filter bar input.
  Search still looks only at `filter_by` text.
- `GridQuery` has a `filters` field; it is `serde(default)`, so queries from older clients still
  parse.

### Fixed

- `dioxus-datagrid` compiles when another crate enables `chrono` in `datagrid-core` only.


## [0.5.0] - 2026-09-18

### Added

- Typed cell values: `ColumnSpec::value` / `Column::value` (with `value_text` and `value_of`) reads
  a `CellValue` from a row. The column sorts by it and, without a `.cell()` renderer, shows it.
- Formatting per column: `CellFormat` (`number`, `currency`, `percent`, `Date`, `DateTime`,
  `date_pattern`), `CellAlign` and `CellOverflow` (`Truncate`, `TruncateWithTooltip`, `Wrap`).
  Header and data cells carry `data-align` and `data-overflow`; numeric formats align at the end.
- `GridLocale` with every text the grid writes and its number and date formats; English by
  default, `GridLocale::german()` included. `GridOptions::locale`, `GridHandle::locale` and
  `set_locale`; the `data_grid` component takes a `locale` prop.
- Optional `chrono` feature on both crates: `CellValue::Date` and `CellValue::DateTime`.
- The playground switches between English and German and shows a currency and a date column.

### Changed

- `ColumnSpec::sort_key` is now `ColumnSpec::value`, with a separate `sortable` flag.
  `SortValue` is an alias of `CellValue`; `sort_by`, `sort_by_text` and `sort_by_value` remain as
  shortcuts and sort exactly as before.
- `Column::render_cell` takes the locale.
- Text props are `Option<String>` and default to the locale: `GridSearch::placeholder`,
  `GridStatus::loading_label` and `retry_label`, and the component's `search_placeholder`,
  `empty_message` and `column_picker_label`. Passing a plain string still works.
- The row count reads "1 row" for a single row.

### Fixed

- A local grid drops selected rows that are removed from the data, instead of keeping them
  selected and counted.


## [0.4.0] - 2026-09-17

### Added

- Server-side data: `use_grid_remote` takes a `DataSource` and returns the same `GridHandle` as
  `use_grid`, so every primitive works with it. Typing in search or filters is debounced
  (`GridOptions::debounce`, 300ms by default); sorting and paging load at once. A slower response
  to an older request never overwrites a newer one.
- `GridHandle::is_loading`, `load_error` and `reload`; `GridRoot` sets `aria-busy` while loading.
- `GridStatus`, a live region showing the loading state or the error with a retry button.
- `datagrid-core`: `GridQuery`, `Page`, the `DataSource` trait, `RequestTracker` and
  `DEFAULT_REMOTE_PAGE_SIZE`.
- `examples/server`: a simulated server with adjustable latency and a request log.
- `examples/fullstack`: a Dioxus server function answering grid queries from SQLite, with the
  translation of `GridQuery` into SQL and a column allow-list.

### Changed

- `GridOptions` has a new public field, `debounce`.
- `dioxus-datagrid` depends on `tokio` (`time` only) outside WASM and on `gloo-timers` on WASM,
  for the debounce. Both are already in the tree of the renderer for that platform.

## [0.3.0] - 2026-09-17

### Added

- Column resizing: `ColumnResizeHandle`, enabled with `GridHeader { resizable: true }`. Drag a
  header's edge, press it twice to reset, or use `Alt+ArrowLeft` / `Alt+ArrowRight` on a focused
  header. The drag keeps following the pointer outside the grid.
- `datagrid-core`: `ColumnSpec::resizable`, `resize_min_width`, `clamp_width` and
  `effective_width`; `DEFAULT_MIN_COLUMN_WIDTH`; `GridState::reset_column_width`.
- `dioxus-datagrid`: `GridHandle::column_width`, `set_column_width`, `resize_column_by`,
  `is_column_visible` and the resize gesture methods; `COLUMN_RESIZE_STEP`.
- `data_grid` component: `resizable_columns` (on by default), `column_picker`,
  `column_picker_label`, `initial_state` and `on_state_change`.
- A property test that any grid state survives a serde round trip with an identical view.
- `data_grid` component: an `overscan` prop, defaulting to 20 rows. On the Android emulator the
  primitive's default of 5 showed blank rows during a fast fling; see ADR-0017.

### Changed

- `GridHandle::set_column_hidden` refuses to hide the last visible column.
- `GridHandle::focus` is clamped to the cells that exist, so filtering rows or hiding columns
  never leaves the grid without a tab stop.
- `GridState::set_column_width` ignores non-finite widths.
- `ColumnSpec` has a new public field, `resizable`.

### Fixed

- `data_grid` component: the header row stays in view while a height-limited grid scrolls. The
  sticky position sat on the header cells, which had no room to stick within their row.

## [0.2.0] - 2026-09-16

### Added

- Virtualization: `VirtualGridBody` renders only the rows in view plus overscan, with fixed row
  heights, for data sets in the hundreds of thousands. `aria-rowindex` stays tied to the data.
- Keyboard navigation in a virtualized grid scrolls the focused row into view by the minimum amount,
  and `PageUp` / `PageDown` move by one viewport.
- The grid root parks keyboard focus when the focused row scrolls out of the DOM, and hands it back
  to that row when the user tabs in again.
- `datagrid-core`: `reveal_scroll_top` and `rows_per_viewport`.
- `dioxus-datagrid`: `GridHandle` layout tracking (`Layout`, `rendered_range`, `reveal_focus`).
- `data_grid` component: `row_height` and `height` props.

### Changed

- `GridRoot` is now the scroll container, reporting scroll position and size through `onscroll` and
  `onresize`. In the `data_grid` component the grid element scrolls instead of a wrapper.
- `GridRoot` carries `tabindex="-1"` so it can hold focus programmatically; it becomes the tab stop
  only while the focused cell is not rendered.

## [0.1.0] - 2026-09-16

The first release.

### Added

#### `datagrid-core`

- `compute_view`: filter, stable multi-column sort and paging over row indices, cloning no rows.
- `SortValue` with a total order: missing values last, integers and floats comparable with each
  other, `NaN` ordered, text case-insensitive by default with a per-column `TextCollation`.
- Sort keys borrow from the row (`SortValue<'a>`), avoiding an allocation per row per sort column.
- Column filters (case-insensitive substring, combined with AND) and a global search across visible
  filterable columns.
- `GridState` holding sort, filters, search, paging, column widths and hidden columns, with
  optional `serde` support that tolerates missing fields.
- `Selection` with single and multi modes and anchored range selection, keyed by row identity.
- `visible_range`, `total_height` and `offset_of` for virtualization, in bounds for any input.
- `navigate`, the ARIA grid keyboard movement rules as a pure state machine.

#### `dioxus-datagrid`

- `use_grid` returning a `Copy` `GridHandle` that owns grid state and recomputes the view.
- `Column<T>` builder pairing sort and filter keys with cell and header renderers.
- Unstyled primitives implementing the WAI-ARIA data grid pattern: `GridRoot`, `GridHeader`,
  `GridHeaderCell`, `GridBody`, `GridRow`, `GridCell`, `GridPagination`, `GridSearch` and
  `GridColumnFilter`.
- Roving tabindex with arrow, Home/End, Ctrl+Home/End and PageUp/PageDown navigation; Enter and
  Shift+Enter to sort; Space, Shift+Space and Shift+Arrow to select.
- `aria-rowcount` and `aria-rowindex` that count the header row and stay correct across pages.

#### Registry

- The `data_grid` component, installable with `dx components add data_grid`, styled entirely with
  the dx-components theme variables, with optional search, per-column filters and paging.

[Unreleased]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.13.1...HEAD
[0.13.1]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/dioxus-datagrid/dioxus-datagrid/releases/tag/v0.1.0
