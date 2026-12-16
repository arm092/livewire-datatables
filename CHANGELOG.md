# Changelog

All notable changes to `livewire-datatables` will be documented in this file

## 4.0.4 ( 2026-12-16 )

### What's Changed

- Require [Livewire 4.4.13](https://github.com/livewire/livewire/releases/tag/v4.4.13) or later in the 4.x series for the December security fixes.
- Refresh any open pages after upgrading to load the updated Livewire scripts.

## 4.0.3 ( 2026-11-28 )

### What's Changed

- Raise the supported Laravel minimums to 12.74.0 and 13.44.1 for the November security fixes.
- Require the full patched Laravel framework for Testbench and audit resolved CI lockfiles on both supported Laravel branches.
- Document the incorrect source revision in the Illuminate validation 13.44.1 split tag and distinguish it from the patched full framework.

## 4.0.2 ( 2026-11-13 )

### What's Changed

- Clear browser-retained MIN/MAX values when removing numeric filters and reject stale debounced input from replaced controls.
- Restore numeric input values from server state and preserve zero and fractional bounds.
- Applications with published views must refresh `filters/number.blade.php`; retain the generation-keyed filter wrapper in `datatable.blade.php`.

## 4.0.1 ( 2026-11-02 )

### What's Changed

- Reuse singular relation joins by their full relation path when resolving multiple columns and rebuilding display/export queries.
- Reuse compatible manual left joins while preserving both developer conditions and relation scopes; reject conflicting joins instead of silently returning another relation's data.
- Sort joined relation columns by their resolved database column rather than treating dotted result aliases as table names.
- Load only base-model attributes for editable and delete actions so self joins cannot replace the target record's identity.
- Cover query rebuilds, nested constrained relations, manual joins, and self-join mutations with executable regressions.

## 4.0.0 ( 2026-11-02 )

### Breaking Changes

- Require PHP 8.3+, Laravel 12 or 13, Laravel Excel 4, and PhpSpreadsheet 5.
- Drop Laravel 10/11 and Laravel Excel 3 support instead of retaining the PhpSpreadsheet 1.30.x branch with active security advisories.
- Update the export value binder, workbook source, styling, and download signatures for Laravel Excel 4.
- Generate a real XLSX workbook in the regression suite and test the supported Laravel 12/13 matrix.

## 3.2.9 ( 2026-10-30 )

### What's Changed

- Fix exports sorted by qualified column names such as `products.id` on SQLite and PostgreSQL.
- Preserve existing raw alias sorting while ensuring qualified identifiers are quoted exactly once.

## 3.2.8 ( 2026-10-11 )

### What's Changed

- Declare the optional sort direction as explicitly nullable for PHP 8.4 compatibility.

## 3.2.7 ( 2026-10-01 )

### What's Changed

- Clear browser-retained filter input values after resetting filters or the whole table.
- Keep full table resets compatible with the typed hidden-column state.

## 3.2.6 ( 2026-09-26 )

### What's Changed

- Show the pointer cursor on table action buttons and every removable filter badge.
- Use the Apricode ink color for text and icons on gray filter badges, with white content on hover.

## 3.2.5 ( 2026-09-26 )

### What's Changed

- Show the pointer cursor on removable select-filter badges.
- Hide clear actions for empty search, number, date, datetime, and time inputs.

## 3.2.4 ( 2026-09-26 )

### What's Changed

- Reset select filter controls after applying a value, removing a value, or clearing all filters.
- Use the Apricode orange accent for the filter panel so active filter badges remain distinct.
- Restyle table actions as clear, icon-led outline buttons with inverted brand colors on hover.
- Add GitHub Sponsors discovery through the README and repository funding metadata.
- Keep the security regression suite compatible with the HTTP exception handling introduced in Livewire 4.4.

## 3.2.3 ( 2026-08-11 )

### What's Changed

- Fix overlapping desktop pagination controls that made the hover background appear shifted.
- Give desktop and mobile pagination controls stable sizing, spacing, focus states, and accessible labels.
- Add a Chromium regression that verifies hover and keyboard focus do not move pagination buttons.
- Refresh the README structure, links, badges, compatibility details, and default Apricode-theme screenshot.

## 3.2.2 ( 2026-08-11 )

### What's Changed

- Keep the default theme inside the datatable's single Livewire root so Livewire 4 attaches `wire:id` and `wire:snapshot` to `.ld-table` instead of the preceding `<style>` element.
- Keep the column picker styles inside its own container rather than emitting a sibling after the partial.
- Add a Laravel 13 / Livewire 4 regression covering the root DOM, sort, search, and pagination interactions.
- Document the view refresh required for applications with published package templates.

## 3.2.1 ( 2026-08-09 )

### What's Changed

- Fix editable-cell input flashes after Livewire hydration and morphing when Livewire CSP-safe mode is enabled.
- Replace CSP-unsafe inline Alpine objects, callbacks, and class maps with an automatically loaded registered Alpine data component.
- Preserve independent editable-cell state, focus, click-away, blur, Enter, and the five-second `fieldEdited` indicator across morphs.
- Add a Chromium regression running the real Livewire CSP bundle under a restrictive Content Security Policy.
- Document the required editable-view refresh for applications that previously published package views.

## 3.2.0 ( 2026-08-07 )

### What's Changed

- Add Laravel validation rules to editable columns through `Column::rules()` and display validation feedback inside the edited cell.
- Support model-aware validation rule closures for record-dependent constraints such as unique values that ignore the current model.
- Add opt-in [strict mutation authorization](README.md#strict-mutation-authorization), which denies built-in editable and delete mutations when the target model has no registered policy.
- Cover editable validation and strict mutation authorization with regression tests.

## 3.1.1 ( 2026-08-07 )

### What's Changed

- Restyle the default datatable views with the Apricode graphite, paper, orange, green, pink, and cyan palette.
- Add a self-contained scoped theme that works without consumer Tailwind configuration and leaves custom callback/view HTML untouched.
- Improve table hierarchy, controls, filter states, row hover feedback, summaries, empty states, pagination, responsive toolbars, focus visibility, and reduced-motion behavior.
- Add accessible labels to previously icon-only or ambiguous toolbar actions.
- Fix malformed markup in the inline-hide header template and cover the default theme tokens with a regression test.

## 3.1.0 ( 2026-08-04 )

### What's Changed

- Harden editable and delete actions by resolving records through the table builder and applying registered model policies.
- Bind selected and pinned record identifiers in database queries and keep pinned records inside the table builder scope.
- Escape plain database values while preserving developer-controlled callback and view HTML.
- Export formula-like spreadsheet values as text.
- Remove the unused public file-export route and controller.
- Support empty model tables and fix optional display hooks and pin action defaults.
- Update to Laravel 13.23+, Livewire 4.3.5+, Laravel Excel 3.1.69+ and relation joins 9.0.1+ on their current major lines.
- Replace the obsolete Travis configuration with a GitHub Actions matrix for Laravel 10–13.
- Remove the obsolete relation-joins patch and Composer patch plugin setup.

## 1.0.0 - 201X-XX-XX ( to be released in the future... )

- initial release

## 0.9.0 ( 2022-03-22 )

- Breaking Change: 'unsortable' has been renamed to 'sortable', which is more intuitive. Please adjust your overwritten views, if any (thyseus).

