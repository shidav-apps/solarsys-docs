# SolarSys Service Calls — Application Overview

This is the entry point to the final application specification. The SVGs show the UI that will be built: Hebrew, right-to-left, on a wide desktop display.

## Application structure

The application has three layers:

1. **Authentication** — login and logout.
2. **Application shell** — the shared top bar, module navigation, quick access, and user menu.
3. **Service Calls module** — the dashboard and the modal workflows used to create, view, and edit calls.

Service Calls is the only module in this release. The shell can accommodate future modules, but it does not display unavailable modules.

## Illustration naming

- `NN-<screen-or-state>.svg` is an exact application UI screen.
- `NN-annotation-<screen>.svg` is a documentation-only layout board. Its purple callouts name screen regions and are not part of the application UI.

## Detailed specifications

| Specification | Covers |
|---|---|
| [01 Service Call Dashboard](./01%20Service%20Call%20Dashboard.md) | Dashboard layout, summary cards, filtering, sorting, loading, export, and list states. |
| [02 Service Call Dialogs](./02%20Service%20Call%20Dialogs.md) | New-call wizard, call fields, lifecycle, editability, transitions, and terminal states. |
| [03 Quick Access](./03%20Quick%20Access.md) | Shell search, grouped results, keyboard behavior, and dashboard handoff. |

## Login

![Annotated login layout](./final-design/00-annotation-login-layout.svg)

![Login](./final-design/00-login-screen.svg)

- Email address and password are required.
- Enter or **Sign in** submits the form.
- While authentication is running, the button shows progress and cannot be submitted again.
- Invalid credentials keep the email address, clear the password, and show an inline error.
- A service failure shows a retryable service error instead of an invalid-credentials message.
- Users who cannot sign in are directed to the system administrator.
- A user without a valid session is returned to login.

![Invalid login](./final-design/00-login-validation.svg)

## Application shell

![Annotated application shell](./final-design/00-annotation-application-shell.svg)

![Application shell and user menu](./final-design/00-application-shell-user-menu.svg)

The shell is present after login and contains:

- The SolarSys logo and four-color brand stripe.
- The active **Service Calls** module.
- **Quick access**, which finds calls, sites, and contacts and offers relevant shortcuts. Customer names participate in matching calls and sites. Detailed behavior is in [03 Quick Access](./03%20Quick%20Access.md).
- The signed-in user menu with **Sign out**.

Signing out ends the session and returns to login. Session expiry never implies that unsaved work was saved.

## Main flow

```text
Login
  -> Service Calls dashboard
       |-> Quick access -> call, site, contact, or dashboard action
       |-> New service call -> choose site -> call details -> created call
       |-> Select call -> view/edit modal -> legal lifecycle action
       `-> User menu -> sign out -> Login
```

Calls and the creation wizard open in modal dialogs above the dashboard. The dashboard and its client-side state remain in memory while a dialog is open.

- Closing without a saved change returns to the same loaded rows and scroll position.
- Closing with unsaved edits requires confirmation.
- After a successful create, edit, or status transition, the dashboard reruns its current query, loads its first batch, and scrolls to the top while keeping its filters and sort.
- A direct authorized call link opens the dashboard with that call's modal on top. Browser Back closes the modal before leaving the dashboard.

## Visual and interaction rules

- UI language is Hebrew and layout is RTL. The SolarSys logo remains LTR.
- Background is light blue-grey; cards and dialogs are white with blue-grey borders.
- Blue is primary, green is success/handled, amber is scheduling/attention, red is overdue/error, grey is terminal, and magenta is reopened.
- Color is never the only signal; statuses, priorities, and errors always include text.
- All interactive controls have visible keyboard focus.
- Identifiers, dates, phone numbers, and mixed Hebrew/Latin values preserve their natural reading direction.
- The target display is FHD desktop. Dashboard grids and long dialogs scroll internally when needed.

## Scope

This release includes login/logout, the shared shell, quick access, and the Service Calls module.

It does not include billing, email, bulk status changes, customer/site/contact management, or other application modules. Customer, site, region, and contact data are read by the service-call workflows.
