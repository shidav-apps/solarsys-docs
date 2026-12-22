# Service Call Creation and Editing

Service calls are created, viewed, and edited in wide modal dialogs above the dashboard. The site and its contacts stay in a fixed side column; call fields stay in consistent positions throughout the lifecycle.

![Annotated service-call dialog layout](./final-design/02-annotation-call-dialog.svg)

## Lifecycle

```text
Create -> Awaiting <-> Scheduling -> Handled -> Closed
                                      `-------> Reopened + linked follow-up
```

There is no In Execution status.

| Current state | Legal destinations |
|---|---|
| Before creation | Scheduling or an Awaiting subtype. |
| Awaiting | Another Awaiting subtype or Scheduling. |
| Scheduling | An Awaiting subtype or Handled. |
| Handled | Closed or Reopened. |
| Closed / Reopened | None. |

Each legal destination has a dedicated button. There is no generic editable status field. Awaiting destinations share one button that opens the configured Awaiting-subtype list.

The lifecycle stepper spans the full usable width of every service-call dialog. Its stages divide that width evenly; it does not shrink to the combined minimum width of its labels.

## Create call wizard

![Annotated create-call wizard](./final-design/02-annotation-create-wizard.svg)

### Step 1 — choose site

![Choose site](./final-design/02-call-create-site.svg)

- Search by site name, code, address, customer, contact name, or contact phone.
- Select exactly one site.
- The selected site summary and read-only contacts are shown.
- The site cannot be changed after creation.
- Next remains disabled until a site is selected.

### Step 2 — call details

![Enter call details](./final-design/02-call-create-details.svg)

Required fields are Call type, Diagnosis, Call description, and Next status. Customer report is an optional predefined-list selection. Priority always has a selected value.

- Common call types appear as quick choices; the full list is searchable.
- Next status defaults to Scheduling and can be changed to an Awaiting subtype.
- Scheduling date/time and technician are not collected or required in the wizard, even when Next status is Scheduling. They are completed after creation in the Scheduling dialog.
- Priority is a four-level list. It defaults to Medium and can be changed before creation.
- Back returns to site selection without losing entered data.
- Create validates all required fields inline.
- On success, SLA is calculated and the created call opens immediately in its new state.
- Photos are added after creation.

![Create validation](./final-design/02-call-create-validation.svg)

## Call dialog tabs

The call dialog has three tabs in this order: Call details, Photos, and Activity.

### Call details tab

![Call details tab](./final-design/02-call-awaiting.svg)

![Annotated call-details layout](./final-design/02-annotation-call-dialog.svg)

Call details is the primary tab when a call opens. It contains the lifecycle stepper and actions, the fixed site/contact context, the regular call fields, and any fields added by the current lifecycle state.

- Regular form changes are staged locally and persist through **Save changes**. Closing with unsaved form changes opens the discard confirmation.
- Awaiting, Scheduling, and Handled expose the fields allowed in that state. Closed and Reopened render the same information using read-only controls.
- Scheduling fields and execution description occupy fixed sections below the regular call fields when they apply.
- Photos are not edited inline in Call details; the tab can show only the photo count.
- The compact recent-activity area shows the latest audit entries and links to the complete Activity tab.

#### Shared call information

- **Site** is locked after creation.
- **Site contacts** are read-only and sourced from the site record.
- **SLA** is calculated on creation and never editable. It shows time remaining, overdue time, or No SLA.
- **Priority** has four levels, defaults to Medium during creation, and is editable during creation, Awaiting, Scheduling, and Handled.
- **Billable** is calculated by the server, read-only, and shown in the header area of every edit/view dialog. It has no editing or billing workflow in this module.
- Call type, diagnosis, customer report, call description, priority, and shared photos stay in the same positions and remain editable in all non-terminal states.
- Photos are one shared collection; there are no categories or separate before/after collections. Each photo can have an optional caption.

### Photos tab

![Photos tab](./final-design/02-call-photos-tab.svg)

![Annotated Photos-tab layout](./final-design/02-annotation-photos-tab.svg)

- Photos are available only after the call has been created.
- The tab shows the upload area first, followed by a responsive gallery of thumbnails.
- Every thumbnail shows the optional caption, uploader, and upload time. A photo without a caption displays **No caption**.
- Dragging files onto the upload area or selecting **Browse** uploads one or more JPG/PNG images.
- Each file has independent upload progress. A failed file remains visible with its error and a Retry action; successful files are not rolled back because another file failed.
- Uploads persist immediately. Closing the dialog after a successful upload does not remove the photo.
- Selecting a thumbnail opens the photo modal. The Photos tab itself never displays an inline selection/details pane.
- The gallery updates immediately after a successful upload, caption change, or deletion.
- Upload controls are hidden in Closed and Reopened; their gallery remains available for viewing.

### Photo modal

![Annotated photo-modal layout](./final-design/02-annotation-photo-edit-modal.svg)

- The photo modal contains the large preview, optional caption, uploader, upload time, and **Delete photo** action. Closing it returns to the unchanged Photos tab.
- Changing the caption in the modal persists immediately when the field loses focus or Enter is pressed. While saving, the modal shows a saving state; an error keeps the edited text and offers Retry.
- **Delete photo** in the modal opens a confirmation naming the photo. Confirming deletes it immediately, closes the photo modal, removes its thumbnail, and records the deletion in Activity.
- Upload, caption, and delete controls are available in Awaiting, Scheduling, and Handled. Closed and Reopened show the same gallery and metadata read-only.
- Duplicate upload, caption-save, and delete requests are disabled while their request is running.

### Activity tab

![Annotated Activity tab](./final-design/02-annotation-activity-tab.svg)

- Activity is a read-only, newest-first audit trail for the current service call.
- Each entry shows timestamp, actor or System, action, and relevant before/after values.
- It includes creation, field edits, status transitions, scheduling changes, photo uploads/deletions/caption changes, and linked follow-up creation.
- Site history and other calls never appear in this tab.
- Entries are loaded in batches. A loading failure keeps already loaded entries and offers Retry.

## Awaiting

![Awaiting call](./final-design/02-call-awaiting.svg)

All regular call fields except site and SLA are editable. Actions:

- **Move to Scheduling**.
- **Another Awaiting status**.

The status stepper uses the exact Awaiting subtype.

## Scheduling

![Scheduling call](./final-design/02-call-scheduling.svg)

Scheduling adds:

- One scheduled date and time.
- Assigned technician.
- Execution description.

Date/time and technician remain editable while Scheduling. The technician performs the work while the call is still Scheduling and records the execution description.

Actions:

- **Move to Handled**, enabled when required scheduling data is valid.
- **Return to Awaiting**, which requires confirmation because it deletes scheduling data.

![Return to Awaiting confirmation](./final-design/02-call-return-awaiting-confirmation.svg)

## Handled

![Handled call](./final-design/02-call-handled.svg)

Scheduling details are read-only. Execution description, regular call details, priority, and photos remain editable.

Actions:

- **Close** makes the call terminal.
- **Reopen** makes the original call terminal and automatically creates a linked follow-up call.

## Closed

![Closed call](./final-design/02-call-closed.svg)

Closed is fully read-only and has no status actions. The complete call, scheduling data, execution data, photos, and activity remain visible.

## Reopened

![Reopened call](./final-design/02-call-reopened.svg)

Reopened is terminal and fully read-only. A prominent link opens the automatically created follow-up call in the same modal layer.

## Closing and errors

- Closing a dirty dialog opens a discard confirmation.
- Confirming discards changes and returns to the unchanged dashboard.
- Cancel keeps the dialog open.
- Save and transition failures keep entered values, show the error beside the action area, and allow Retry.
- Duplicate submissions are disabled while a request is running.

![Unsaved changes confirmation](./final-design/02-call-unsaved-changes.svg)
