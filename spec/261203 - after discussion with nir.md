# The main process

All wireframes in this document show a **modal dialog for viewing and editing a service call**. The main service-calls grid remains visible behind the modal. The application UI is in Hebrew and uses a right-to-left layout; only the SolarSys logo remains in English.

Status transitions are always presented through one explicit **Change Status** action, never as editable fields. Activating the action shows only the legal destination statuses for the current state. This preserves the familiar status-changing mental model from the previous system while preventing invalid transitions. The only exception is the pre-creation screen, where the user selects the initial next status before the service call exists.

The status stepper is shown only after the service call has been created and has an actual status. It is not shown in either pre-creation screen. Once the call exists, the stepper preserves the five principal lifecycle stages, but the active step uses the exact current status name when it is a subtype. For example, the Awaiting step displays "Awaiting Customer" when that is the current status, and the terminal step displays "Reopened" instead of "Closed" for a reopened call.

### Consistent field layout and editability

The regular service-call fields keep the same names, position, order, and interaction pattern from creation through Awaiting, Scheduling, Execution, and Handled. Every field that is editable in Awaiting remains editable throughout those later non-terminal stages. This includes Service Call Type, Diagnosis, the optional Customer Report, Call Description, Photos, faulty inverters, caller details, update recipients, and on-site contacts.

The modal is designed for a wide FHD display and may use vertical scrolling when needed. Secondary information is organized into stable tabs—Call Details, Photos, Contacts, and History—rather than compressing every field into one dense view.

Stage-specific fields are shown in a separate, consistently positioned section:

- Scheduling details are editable only in Scheduling. They are shown read-only in later stages.
- Execution details are editable only in Execution and Handled.
- Closed and Reopened are fully read-only.

Photos are one shared collection throughout the service call lifecycle. Users may upload photos in Awaiting or Scheduling and may continue adding or updating that same collection in Execution and Handled. There are no separate "before", "after", or execution-only photo fields.

### Legal status transitions

| Current state | Legal destinations |
|---|---|
| Before creation | Scheduling or any Awaiting status |
| Awaiting | Another Awaiting status or Scheduling |
| Scheduling | Any Awaiting status or Execution |
| Execution | Handled, Scheduling, or any Awaiting status |
| Handled | Closed or Reopened |
| Closed / Reopened | None |

Moving from Scheduling back to an Awaiting status deletes the scheduling details.

## Status: No Service Call yet

The user clicks "Create Service Call":

1. Choose a site.
2. Enter only the minimum service call details required to create a meaningful call:
   - Service Call Type.
   - Diagnosis.
   - Customer Report, which is optional.
   - Call Description.
3. Select the next status:
   - Scheduling by default.
   - Alternatively, one of the awaiting statuses, such as Awaiting Customer, Awaiting Stock, Awaiting C, Awaiting D, or Awaiting E.
4. Click "Create".

### Wireframe — Step 1: Choose site

![Create Service Call — choose site](./wireframes/01a-create-choose-site.svg)

**Available actions:** Search by site name, code, address, customer, or contact phone; review matching sites; select a site; or cancel. A warning clarifies that the site cannot be changed after the service call is created.

### Wireframe — Step 2: Call details

![Create Service Call — call details](./wireframes/01b-create-call-details.svg)

**Available actions:** Enter only the minimum required information: Service Call Type, Diagnosis, Call Description, and Next Status. An optional Customer Report may also be entered. The four most common service call types are Breakdown, Maintenance, Work, and Annual Inspection. They appear as quick-select options, followed by a searchable list containing additional types such as Cleaning, Inverter Replacement, Electrical Inspection, Thermal Scan, Communication Setup, Monitoring Setup, Warranty Claim, Site Survey, Installation, Relocation / Removal, and others. The next status defaults to Scheduling, but the user may choose an Awaiting status. The side panel shows the selected site and clarifies that it will be locked after creation.

Photos, faulty inverters, caller details, update recipients, on-site contacts, and other non-essential information are intentionally deferred until after the call has been created and persisted. They can be completed safely in the Awaiting or Scheduling views without risking the loss of a long, unsaved creation form.

## Status: Awaiting ***

1. The service call can be edited.
   - Everything apart from the site can be changed:
     - Service Call Type, Diagnosis, Customer Report, Call Description, and Photos.
     - Who called, Who gets updated, and Contacts on site.
2. The Change Status action allows moving to another Awaiting status or to Scheduling.

### Wireframe — Awaiting view

![Service call — Awaiting](./wireframes/02-awaiting.svg)

**Available actions:** Edit every field except the site, including the Service Call Type. The single Change Status action offers another Awaiting status or Scheduling. Status changes are not displayed as form fields. The status path appears at the top of the modal, and recent activity is shown at the bottom.

## Status: Scheduling

1. The manager adds scheduling details:
   - Date and time of the service call.
   - Assigned technician.
2. All other call details remain editable.
3. The Change Status action offers Execution or any Awaiting status.
4. Selecting an Awaiting status deletes the scheduling details.

### Wireframe — Scheduling view

![Service call — Scheduling](./wireframes/03-scheduling.svg)

**Available actions:** Enter the scheduling details and edit the original call details, including the Service Call Type. The single Change Status action offers Execution or a specific Awaiting status. Execution is available only when all required scheduling fields are valid. Returning to Awaiting requires confirmation because it deletes the scheduling details.

## Status: Execution

1. The technician performs the service as scheduled.
2. All existing service-call fields remain editable, including Service Call Type, Diagnosis, Customer Report, Call Description, the shared Photos collection, and Contacts.
3. The Site and Scheduling details are read-only:
   - The site has been locked since creation.
   - The scheduling details cannot be edited while the call is in Execution.
4. Execution-specific fields are added alongside the existing call fields:
   - Execution Description.
5. The Change Status action offers Handled, Scheduling, or an Awaiting status.

### Wireframe — Execution view

![Service call — Execution](./wireframes/04-execution.svg)

**Available actions:** Edit the regular service-call details, including Service Call Type, Diagnosis, Customer Report, Call Description, the shared Photos collection, and Contacts; add or update the Execution Description; and use the Change Status action to move to Handled, Scheduling, or an Awaiting status. The Site and Scheduling details are displayed as locked, read-only information.

## Status: Handled

1. The manager reviews the service call.
2. The manager ensures that all necessary actions were completed.
3. The regular service-call fields and the execution details can still be modified.
4. The Change Status action offers only the closure outcomes:
   - Closed.
   - Reopened, which automatically opens a new linked service call.

### Wireframe — Handled view

![Service call — Handled](./wireframes/05-handled.svg)

**Available actions:** Review and edit the execution description and photos, expand the original call details, complete the review checklist, and use the Change Status action to select Closed or Reopened. Returning to Awaiting, Scheduling, or Execution is not allowed.

## Status: Closed

Closed is a terminal state. The complete service call remains available for viewing, but all fields are read-only and no Change Status action is displayed.

### Wireframe — Closed

![Service call — Closed](./wireframes/06-closed.svg)

## Status: Reopened

Reopened is also a terminal state for the original service call. Its complete details remain read-only, and the screen provides a link to the automatically created follow-up service call. No Change Status action is displayed.

### Wireframe — Reopened

![Service call — Reopened](./wireframes/07-reopened.svg)
