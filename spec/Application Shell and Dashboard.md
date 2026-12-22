# Application Shell, Login, and Service-Call Dashboard

## Status and scope

This is a **requirements proposal for discussion**, not an approved specification. Quick-access is a separate shell feature. The dashboard has status selection, field filters, a keyword filter, and sorting; their interaction and incremental loading reflect the discussion below. Default dashboard view, filters, and sort remain **undecided**. Examples in the designs are illustrative, not default settings or real data.

[High Level Design v2](./High%20Level%20Design%20v2.md) is authoritative for the service-call modal, its fields and lifecycle. The [Graphic Concept](./Graphic%20Concept.md) guides the appearance. The [earlier demo](../liel-spec/SolarSys-Service-Calls-Demo.html) and [frontend specification](../liel-spec/SolarSys-Service-Calls-Frontend-Spec.md) provide ideas, not approved behavior. Where they conflict, the current high-level design wins.

The designs below adapt the demo's dashboard, search, filters, summaries, and grid to the current lifecycle. The old demo does not include a login screen; that screen and its authentication flow are new suggestions. The UI is Hebrew and right-to-left; the SolarSys logo remains in English.

The MVP has three parts:

1. **Login and logout.**
2. **Application shell:** shared navigation, user menu, and quick-access.
3. **Service Calls module:** its dashboard, new-call wizard, and view/edit window.

The Service Calls dashboard is one module-specific view, not the dashboard of the entire application. Future modules may have their own dashboards and share the application shell.

**Outside this phase:** the functionality and screens of other modules; billing functionality; and email functionality. The navigation will indicate that more modules are expected, but it does not make them available. Site, customer, and contact information may still be read for the service-call workflow. The designs do not propose site or contact management screens.

Some existing service-call illustrations show the old multi-module navigation behind the modal. Treat that background as illustrative; it does not bring those modules into scope.

## 1. Application shell and flow

### 1.1 Shell

- A thin four-color brand stripe sits at the top. Below it, a white top bar contains the SolarSys logo, the current Service Calls area, quick-access, and the signed-in user's account control.
- Service Calls is the only available module. The navigation should accommodate additional modules; its exact appearance and any entries for future modules remain to be decided. The current illustrations show only the available module.
- The user menu displays the signed-in user's name and a Sign out action.
- The main content is a light blue-grey workspace with white bordered cards. The target is a wide FHD desktop display; longer grids or modal content may scroll.
- The interface mirrors layout, alignment, and controls for RTL. Phone numbers, identifiers, dates, and mixed Hebrew/Latin text remain legible in their natural order. Color is accompanied by text.
- Whether this shell is standalone or integrated into an existing shell remains an integration decision.

### 1.2 Quick-access

![Quick-access results in the application shell](./final-design/00-dashboard-search.svg)

Quick-access is a **shell-level feature**, separate from the Service Calls dashboard's filters. It finds objects and offers shortcuts to actions or navigation; typing in it does not automatically filter the grid. It is intended to be shared by future modules and may later find other kinds of objects or navigate elsewhere. Those modules and their quick-access results are outside this phase.

The demo opens a dropdown from the top search bar. The proposal keeps this pattern but limits results and destinations for now to the service-call workflow:

- Partial, case-insensitive matching covers call number, site name and code, site address, customer name, and site contact name or phone. Phone matching ignores spaces and common punctuation. Matches on a site or contact identify calls associated with that site; contact matches may correspond to multiple sites.
- The dropdown groups results as **Calls**, **Sites**, **Contacts**, and **Actions**. A call result shows number, site, type, current status, and SLA when available. Site and contact results show enough context to distinguish them; they are references into the service-call workflow, not links to separate management modules.
- Selecting a call opens its modal. A site result can start the creation flow with that site selected. The site remains locked after creation as specified in the HLD. Contact results and their available actions need further discussion.
- Quick-access can explicitly hand off to the dashboard: **Filter dashboard by this text** sets the dashboard's own keyword filter, and selecting a site can show calls for that exact site. These are navigation actions, not a second filter state. Each handoff clears the existing status, field filters, and keyword, selects All statuses, and applies the requested keyword or site; the sort remains unchanged. The text handoff uses the grid's search fields in section 4.1, which differ from quick-access search fields. Merely typing in quick-access does not change the dashboard. Search inside the create-call site picker remains governed by the HLD.
- Highlight the matching text; support arrow keys, Enter, and Escape. If a Latin-keyboard query yields no results, the demo suggests trying the corresponding Hebrew keyboard layout and visibly explaining the substitution. This is proposed rather than a confirmed requirement.
- Show an explicit no-results message in the dropdown and a loading or error state for an unavailable search. Do not show stale results as if they were current. Exact result limits and debounce timing can be settled during implementation.

### 1.3 Navigation and screen flow

```text
Login
  -> Application shell
       |-> User menu -> Sign out -> Login
       |-> Quick-access
       `-> Service Calls module -> Service Calls dashboard
            |-> New service call -> Choose site -> Call details -> Create
            |-> Select a call -> View/edit modal for its current status
            `-> Reopened call -> Linked follow-up call
```

1. A successful login opens the dashboard. Signing out ends the session and returns to login.
2. **New service call** opens the two-step creation modal above the dashboard. Site selection and creation requirements are defined by the high-level design. After successful creation, the proposal is to show the newly created call in its appropriate modal, so the user can continue adding details.
3. Selecting a grid row or a call result in quick-access opens that call's current-status modal above the dashboard. The dashboard and its store remain in memory behind the dimmed overlay. Closing without a saved change keeps its filters, loaded rows, and scroll position; unsaved edits require confirmation before they are discarded.
4. A Reopened original links to its new follow-up. Opening the link replaces the current modal with the follow-up's modal while preserving the dashboard behind it. The original remains terminal and read-only.
5. After a successful create, edit, or transition, rerun the current dashboard query, refresh counts and summaries, replace the loaded rows with the first batch, and return the grid scroller to the top. Preserve status, field filters, keyword, and sort. A call that no longer matches is not shown in the refreshed list. Do not silently drop unsaved edits.
6. **Proposed:** a shareable call link opens the dashboard with that call's modal on top; closing it returns to the dashboard. Browser Back closes the modal before leaving the dashboard. Access and missing-call errors are shown explicitly. Exact URLs and how a direct link reconstructs prior dashboard state remain to be decided.

The status actions, legal transitions, and editability are not redefined here. In particular there is no generic change-status control, no In Execution status, and no editing of contacts from a service call.

## 2. Login and logout

![Proposed login screen](./final-design/00-login.svg)

The proposed screen centers a simple white login card beneath the brand bar, with a title, username, password, and primary **Sign in** action. It is intentionally not a design for self-registration or a separate account-management module.

**Proposed behavior:**

- Both fields are required; password input is masked. Enter submits, and the submit control indicates progress and prevents duplicate submission while the request is in flight.
- Invalid credentials or a failed request produce a clear Hebrew error without clearing the username. A service failure is distinguished from a successful login; the user can retry.
- The screen directs a user who cannot sign in to the system administrator. Password recovery, MFA, SSO, session duration, identity provider, and precise authentication rules are **not decided**. Username/password is a visual and functional proposal, not a confirmed choice of authentication.
- A user without a valid session is taken to login; after login, a requested authorized call link may be resumed. Sign-out and session expiry must not imply that unsaved work was saved.

## 3. Service Calls module: dashboard layout and main actions

![Dashboard overview](./final-design/00-dashboard-overview.svg)

The overview shows an example of a dashboard state, **not the chosen default**:

1. The shared application shell, including quick-access and the user menu, remains visible above the module view.
2. Page heading, **New service call**, and a proposed **Export CSV** button.
3. Five summary cards for operational attention.
4. A grid card containing status controls, a keyword field, filter controls and result count, followed by a sortable table and incremental loading.

Call numbers are links and each row opens the call modal. The grid itself is for discovery and navigation: changes to an individual call are made in its modal. There is no billing banner, billing filter, email action, multi-select bar, or bulk status-change control in this proposal.

### Dashboard anatomy

![Annotated Service Calls dashboard anatomy](./final-design/00-dashboard-anatomy.svg)

The purple numbered callouts are annotations for this document, not elements of the application.

| # | English name | Purpose |
|---|---|---|
| 1 | **Application Shell** | Shared navigation, quick-access, and user menu. It surrounds the module view and is not part of the dashboard itself. |
| 2 | **Module Toolbar** | The Service Calls heading and actions such as New service call and the proposed CSV export. |
| 3 | **Summary Cards** | Show global counts and apply visible filter presets. They do not add a separate hidden condition. |
| 4 | **Status Tabs** | The upper row controls the status selection; the tabs provide single-stage shortcuts and the status picker supports multiple stages or Awaiting subtypes. |
| 5 | **Filter Bar** | The lower area contains the grid keyword field and field filters. Together with the status selection it fully describes the current filter. |
| 6 | **Sortable Grid Header** | Column headings identify the data; selecting a sortable heading changes the ordering, not which calls match. |
| 7 | **Service Calls Grid** | The table of matching service calls. Selecting a row opens the call window. |

Values selected within a field combine with **OR**; different fields and the status selection combine with **AND**. Sorting is independent of filtering. Individual filter choices and data availability remain subject to review.

### 3.1 Summary cards

The old demo's cards are retained as proposed presets, adapted to the current lifecycle. Counts cover all calls the user is allowed to see, independently of the current grid filter. Selecting a card **replaces** the status selection, field filters, and keyword with that preset; it does not change the sort. Every preset condition is visible and editable in the status controls or Filter Bar. A card is highlighted only while the current filter exactly matches its preset; manually changing a condition removes the highlight without resetting the remaining conditions.

| Card | Proposed count / filter |
|---|---|
| Active calls | Statuses: all Awaiting subtypes, Scheduling, and Handled; no other conditions. |
| Past SLA target | Statuses: Awaiting and Scheduling; SLA: past target. No-SLA calls are excluded. |
| Unassigned | Statuses: Awaiting and Scheduling; Technician: Unassigned. |
| Scheduled today | Status: Scheduling; Scheduled date: Today in the application's local time zone. |
| Handled awaiting closure | Status: Handled; no other conditions. |

Show zero rather than hiding a card. Actual SLA handling and time-zone policy remain subject to agreement; **at-risk thresholds and terminal-call SLA outcomes are not specified by the current HLD**. Do not infer either from the old demo. The relationship between the cards and user permissions also needs confirmation.

### 3.2 Status tabs

Tabs provide **All**, **Awaiting**, **Scheduling**, **Handled**, **Closed**, and **Reopened** shortcuts. Awaiting includes every awaiting subtype; rows show the exact subtype. Each tab count covers the user's accessible calls for that status regardless of the current filters. All includes terminal calls. Selecting a tab replaces only the status selection; it does not reset other filters or sort.

A status picker in the same row supports selecting multiple stages and, when needed, individual Awaiting subtypes. Multiple selected stages are visibly indicated in the tabs; selected subtypes are named in the status control, wrapping as needed. Selecting all Awaiting subtypes is equivalent to selecting Awaiting. This makes multi-status presets visible without putting a second status field in the Filter Bar. The initial selection is to be decided.

![A summary-card preset applied](./final-design/00-dashboard-preset.svg)

## 4. Service Calls dashboard: filtering and sorting

![Filtered and sorted dashboard with a filter menu](./final-design/00-dashboard-filtered.svg)

### 4.1 Filters

The Filter Bar retains the demo's filter chips and adds a visible keyword field. The proposed fields below are available independently of the status selection:

| Filter | Proposed options |
|---|---|
| Call type | One or more service-call types, using the same values as the call form. |
| Technician | One or more technicians and/or Unassigned. |
| Region | One or more regions, subject to availability of the site's region data. |
| Priority | One or more of the four HLD levels. |
| SLA | Has a target, no SLA, or past target; past-target comparison uses the current time. |
| Customer | One or more exact customers. |
| Site | One or more exact sites; the site filter can also be set by a quick-access action. |
| Scheduled date | A date or range, including the relative option Today. |

For each field, selected values combine with **OR**; different fields, the keyword, and status selection combine with **AND**. A field without selections imposes no condition. Arrange field controls in roughly the same order as the corresponding columns; vertical or width alignment is not required. All selected values must remain visible and editable, including in an empty result state; controls may wrap to accommodate long names or many selections. Users can remove individual values, remove a whole field, or use **Clear all** to reset the status to All, clear all field filters and the keyword, and keep the sort. Changing a status or field alone never resets the others.

The grid's keyword input narrows the current filtered list; it is separate from shell quick-access but is the **same keyword state** used by the explicit quick-access handoff. Its proposed partial, case-insensitive search covers displayed call number, site name/code/region, customer, type/diagnosis, status, priority, and technician. It does not silently search undisplayed address or description fields. Clearing the keyword leaves the other filters intact.

The result count reports **all matching accessible calls**, not just the loaded rows. Status-tab and summary-card counts are global as described above; whether and how to show counts for options inside individual filter menus remains undecided. Selected options must remain removable even when their combination has zero results.

### 4.2 Sorting and incremental loading

- Clicking a sortable column sorts by it; clicking it again reverses the direction. The active heading shows its direction; sorting does not modify grid filters.
- Proposed sortable columns are call number, priority, SLA target, status, site, and scheduled date/time. Priority uses the four HLD priority levels in severity order; SLA sorts by its target timestamp, with null targets last in either direction. A missing scheduled date also sorts last. Use call number as a stable tie-breaker.
- The server filters and sorts the complete accessible dataset, not only the rows already downloaded. The first request returns up to **1,000** matching rows; this is a batch size, not a limit on the total result set. At the bottom of the grid scroller, **Load more** requests and appends the next batch of up to 1,000 only when additional matches exist. There are no numbered pages or page-size controls. Show the number loaded and the total matching count; encourage users to narrow large result sets with filters.
- Each filter or sort change starts a new query, replaces the previously loaded rows with its first batch, and returns the grid scroller to the top. Requests are asynchronous: only the latest query may update the list and count, even if an earlier response arrives later. Cancelling obsolete requests, for example with `switchMap`, is one possible implementation; correctness must not depend on cancellation succeeding.
- The server's continuation for Load more must use the same filter and deterministic sort, including the stable tie-breaker, rather than filtering or sorting the loaded subset. Do not mix results from a superseded query. If the continuation cannot be used, report the failure and offer a fresh query rather than silently presenting an incomplete list as complete.
- After a successful create, edit, or status transition, refresh as described in section 1.3: rerun the current query, load its first batch, and scroll to the top while retaining filters and sort. Closing a modal without a saved change does not reload or move the scroller.

The following illustration uses a separate, larger example dataset to show Load more; the other dashboard illustrations share the smaller example dataset.

![Loading more matching calls](./final-design/00-dashboard-more.svg)

## 5. Service Calls dashboard: grid contents and presentation

The proposed columns are shown in RTL order. The exact column set is open to review; data and lifecycle semantics come from the HLD.

| Column | Contents |
|---|---|
| Call | Call number; opening date below. |
| Priority | One of the four levels, with a small colored marker and text. |
| SLA | Remaining time, overdue time, or **NO SLA** for a null target; read-only. The target is not an editable grid field. Display for Handled and terminal calls is subject to the SLA outcome decision. |
| Status | Exact current status, including Awaiting subtype or Reopened. |
| Site | Site name; site code and region below. Region is shown on every row, not only when filtered. |
| Customer | Customer name. |
| Type / diagnosis | Service-call type and diagnosis. |
| Technician | Assigned technician, or **Unassigned** when absent. |
| Scheduled | Scheduled date and time, or a dash when absent. |

Show the information represented by field filters in every row, even when those filters are inactive: status/subtype, type, technician, region, priority, SLA, customer, site, and scheduled date. The illustrations assume a region associated with each site; its availability and source need confirmation. If a site's region is unavailable, display an explicit unknown value rather than inventing one.

Use the Graphic Concept's semantic colors and text labels. A row is highlighted on hover and keyboard focus; clicking it opens the modal. Dates, identifiers, and phone numbers must remain readable in mixed-direction text. The SVGs use example numbers and dates, not a prescribed call-number format.

### 5.1 Empty, loading, and error states

![No matching calls](./final-design/00-dashboard-empty.svg)

- **No matching results:** keep the filters, sort, column headings, and counts visible; explain that no calls match and offer **Clear all**. This resets status and filters as described above, but not sort.
- **No calls exist:** show a distinct message and the New service call action, subject to permission. Do not claim that a filtered empty view means the database is empty.
- **Loading:** show the dashboard structure with an accessible loading indication; avoid presenting stale rows or counts as results of the new query. While loading more, keep already loaded rows and indicate progress at the bottom; prevent duplicate load-more requests.
- **Failure:** show a meaningful error and Retry. Search, grid, counts, create, and export failures must not be presented as successful empty results. Keep the current selections. If loading more fails, retain the already loaded rows and offer retry; distinguish them from the complete result set.

## 6. CSV export and other actions

**Proposed, not yet approved:** Export CSV downloads all calls matching the current status and grid filters, in the selected sort order, including matches not yet loaded. Export the grid's columns with Hebrew headers, UTF-8 encoding, and values that preserve Hebrew text and identifiers when opened in spreadsheet software. Escape CSV fields and protect spreadsheet applications from interpreting user-controlled values as formulas. Disable repeated requests while preparing the file; show a clear failure if export fails. Export of extra fields and its permissions remain to be decided.

The old demo offers multi-select and bulk assignment, rescheduling, status changes, billing, email, and copy. These are **not part of this proposal**. This is a proposed scope boundary for discussion, not a claim that every one of those features was explicitly rejected. Billing and email have been ruled out for this phase.

## 7. Review checklist and open decisions

1. Confirm or change the login method, account controls, and shell integration.
2. Review quick-access results and actions, the keyword search fields, and the dashboard columns, status controls, filters, and sortable columns. Confirm the source and availability of site region and how customers and sites are selected.
3. Confirm the five summary-card definitions and counts, including the treatment of Handled and unassigned Awaiting calls. Decide whether filter-menu options should show counts and, if so, their scope.
4. Decide SLA display for Handled and terminal calls, at-risk thresholds if needed, and time-zone policy.
5. Decide whether CSV export, shareable call links, keyboard-layout correction, and the proposed absence of bulk actions are wanted.
6. Decide roles, permissions, and behavior on session expiry. Default dashboard view, filters, and sort can be chosen later.

### Acceptance examples for the proposal

- Selecting Scheduling and the types Breakdown and Maintenance shows Scheduling calls of either type; changing sort does not remove either filter.
- Selecting Active calls clears the previous keyword and filters, then visibly selects Awaiting, Scheduling, and Handled. Changing one of those conditions does not silently clear the others.
- Typing in quick-access alone does not filter the grid. An explicit matching-calls action sets the grid keyword, and an exact-site action sets the site filter.
- Selecting a call in quick-access opens its modal. Closing without saving preserves loaded rows and scroll; after a successful change, the same query reloads its first batch and returns to the top.
- When more than 1,000 calls match, Load more appends the next batch; changing a filter starts a fresh query. A late response from the old query cannot overwrite the new results.
- An unmatched grid filter shows the no-results state, not an error or an empty-database claim.
- Reopening a Handled call follows the HLD: the original becomes Reopened, a linked follow-up is created, and the original is read-only.
- If CSV export is approved, exporting a filtered grid includes matches beyond the loaded rows and excludes calls outside the current conditions.
