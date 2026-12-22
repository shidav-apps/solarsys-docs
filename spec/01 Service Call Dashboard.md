# Service Call Dashboard

The dashboard is the Service Calls module's home screen. It is used to find and open calls; editing occurs in the call modal.

![Annotated dashboard layout](./final-design/01-annotation-dashboard-layout.svg)

![Dashboard overview](./final-design/01-dashboard-overview.svg)

## Screen structure

1. **Module toolbar** — title, New service call, and Export CSV.
2. **Summary cards** — global operational counts and filter presets.
3. **Status controls** — single-status tabs plus a picker for multiple statuses or Awaiting subtypes.
4. **Filter bar** — free-text and field-filter chips.
5. **Grid** — sortable matching calls.

The initial status, filters, and sort are configuration decisions to be finalized later. Whatever defaults are chosen must be represented by the visible controls; the dashboard never starts with a hidden filter or sort.

## Summary cards

Card counts cover all calls visible to the user and do not change with the current dashboard filter.

| Card | Filter preset |
|---|---|
| Active calls | Awaiting, Scheduling, or Handled. |
| SLA breached / at risk | Awaiting or Scheduling and either the SLA target is in the past or the server marks the call as at risk. |
| Unassigned | Awaiting or Scheduling and no technician. |
| Scheduled today | Scheduling and scheduled date is today. |
| Handled awaiting closure | Handled. |

Selecting a card clears the free-text and existing field/status filters, then applies the card's conditions through the visible controls. The card remains highlighted only while the controls exactly match its preset.

![Active-calls preset](./final-design/01-dashboard-preset.svg)

## Filtering concept

The current filter is completely represented by:

- Selected statuses or Awaiting subtypes.
- Free-text value.
- Selected values in each field filter.

There are no hidden filter conditions.

### Combination rules

- Multiple values in one field combine with **OR**.
- Different fields, free text, and status selection combine with **AND**.
- Changing one control does not reset the others.
- **Clear all** selects All statuses and clears free text and field filters. It keeps the sort.
- Selected values remain visible and removable even when they produce no results.

### Status controls

Tabs provide All, Awaiting, Scheduling, Handled, Closed, and Reopened. Awaiting includes all Awaiting subtypes. The adjacent status picker supports multiple stages and individual Awaiting subtypes.

Tab counts are global counts for the user, independent of other filters.

### Free-text filter

Free text is one of the chips in the **Filter by** bar; it is not a second always-visible search box. Selecting **Free text** opens a small popup containing the text input, Apply, and Clear actions. After applying, the chip displays the entered value and can be reopened or removed like every other filter.

The value matches displayed call number, site name/code/region, customer, type/diagnosis, status, priority, and technician. Matching is partial and case-insensitive.

Quick access can explicitly apply this same free-text filter. Merely typing in quick access does not filter the dashboard.

### Field filters

| Filter | Values |
|---|---|
| Priority | Any of the four priority levels. |
| SLA | Has target, No SLA, Past target, At risk. At risk is supplied by the server. |
| Site | One or more exact sites. |
| Region | One or more site regions. |
| Customer | One or more exact customers. |
| Call type | One or more service-call types. |
| Technician | One or more technicians and/or Unassigned. |
| Billable | Billable or Not billable. |
| Scheduled date | Open or closed date range, Today, Last 7 days, or Last 30 days. |
| Free text | Partial text matched against displayed grid fields. |

Controls follow roughly the grid-column order. The Filter Bar starts at one row and grows to as many rows as the active chips require. It does not hide filters behind an overflow control; additional rows push the grid downward.

### Filter-chip summaries

- The selected-value summary has a 30-character display budget; the field name and separate remove action do not count toward that budget.
- One selected value of up to 30 characters is shown in full.
- One selected value longer than 30 characters is truncated within that budget and ends with an ellipsis. Its full value remains available in the popup.
- With multiple selected values, the chip shows as many complete value names as fit. When values remain, the **+N** suffix is included within the 30-character budget, where N is the number of additional selected values.
- Remove is a separate icon with a fixed position at the physical left edge of every active chip. It never participates in the RTL label or changes sides when the label contains numbers or Latin text.
- Chip summaries never change the applied filter. Opening the chip always shows every selected value.
- **Clear all** remains visible when the bar wraps. The Filter Bar does not repeat the result count.

![Filter Bar wrapping and chip summaries](./final-design/01-dashboard-filter-bar-wrapping.svg)

### Filter popup patterns

![Annotated filter-popup layout](./final-design/01-annotation-filter-popup.svg)

Every chip opens an anchored popup. Changes remain local to the popup until **Apply** is selected. **Clear** removes that field's selections without affecting other filters. Closing without applying keeps the previously applied filter.

#### Short-list multi-selection

Priority, SLA, region, call type, and Billable use a checkbox list without an internal search field. Multiple values can be selected, and the active chip shows the selected count or values.

![Short-list multi-selection](./final-design/01-dashboard-filter-short-list.svg)

#### Long-list multi-selection

Technician, site, and customer use a searchable multi-select popup:

- Search runs against the complete accessible option list, not only loaded grid rows.
- Selected values stay visible and removable while searching.
- Selection is preserved across different searches and loaded option batches.
- Each result includes enough context to distinguish duplicate names.

![Searchable long-list multi-selection](./final-design/01-dashboard-filter-long-list.svg)

#### Free text

The popup contains one text input. Apply stores the text in the active chip; Clear removes it.

![Free-text popup](./final-design/01-dashboard-filter-free-text.svg)

#### Dates

The scheduled-date popup supports:

- **Today**, **Last 7 days**, and **Last 30 days** presets.
- A closed range with both From and To.
- An open range with only From or only To.

Range boundaries are inclusive. From cannot be later than To. Selecting a preset replaces a custom range; editing either date replaces the preset.

![Date range and presets](./final-design/01-dashboard-filter-dates.svg)

## Grid

| Column | Contents |
|---|---|
| Call | Call number and opening date. |
| Priority | Text plus four-level color marker. |
| SLA | Time remaining, overdue time, or No SLA. A server-calculated at-risk call keeps the remaining-time text and uses the warning color without an additional label. |
| Status | Exact current status, including Awaiting subtype. |
| Site | Site name, code, and region. |
| Customer | Customer name. |
| Type / diagnosis | Call type and diagnosis, plus a Billable badge when applicable. Billable is not a separate column. |
| Technician | Technician or Unassigned. |
| Scheduled | Scheduled date/time or dash. |

Every filterable field is represented in the row even when it is not currently filtered.

Selecting a row or call number opens the call modal. Keyboard focus and hover visibly identify the active row.

The grid has no per-row quick actions, selection checkboxes, or bulk-action bar. Users open a call to perform its available actions.

## Sorting

Call number, priority, SLA target, status, site, call type, and scheduled date/time are sortable. Selecting the active heading reverses direction. The Type / diagnosis column sorts by call type; its diagnosis and Billable badge do not affect sorting.

- Null SLA and missing scheduled dates sort last in either direction.
- Priority follows its severity order.
- Call number descending is the stable tie-breaker.
- Sorting never changes the filter.

## Server queries and loading

Filtering and sorting run on the server across the complete accessible dataset.

- Each query returns up to 1,000 rows.
- **Load more** appends the next batch only when more matches exist.
- The grid footer shows **Showing X of Y calls**, where X is the loaded count and Y is the total matching count.
- A filter or sort change starts a fresh query and scrolls the grid to the top.
- Only the latest query may update results; late responses from earlier queries are ignored.
- A Load more failure keeps the rows already loaded and offers Retry.

![Load more](./final-design/01-dashboard-load-more.svg)

## Empty, loading, and error states

![No matching calls](./final-design/01-dashboard-empty.svg)

- **No matches** keeps controls and headings visible and offers Clear all.
- **No calls exist** shows New service call instead of implying that a filter removed results.
- **Loading** keeps the dashboard frame visible and replaces result content with a loading state.
- **Error** keeps the selected controls, explains the failure, and offers Retry.

![Dashboard loading](./final-design/01-dashboard-loading.svg)

![Dashboard error](./final-design/01-dashboard-error.svg)

## Export CSV

Export CSV downloads every call matching the current filter and sort, including rows not yet loaded.

- Columns and Hebrew headers match the grid.
- File is UTF-8.
- Identifiers are preserved when opened in spreadsheet software.
- Fields are escaped and user-controlled values are protected from formula execution.
- While the export is prepared, duplicate requests are disabled; failure is shown explicitly.
