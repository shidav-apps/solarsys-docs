# High Level Design

## Overview

GreenPanel - Company that performs technical services on solar systems.

Nofar - Like GreenPanel, performs technical services on solar systems.

SolarEdge - Internation public company that creates optimaizers - tool that helps to improve the efficiency of solar systems.

GreenPanel has an agreement with SolarEdge to support and maintain their service calls.

SolarSys - Company that creates software that helps the companies that provide services.

## Main Process

Service call starts in one of the following ways:
Green Panel - Manual
1. Customer Calls the greenpanl service phone and asks for technician (20% - 40%)
2. Green Panel Monitoring receives an alert and opens a service call (60% - 80%)

Solar Edge - Automatic
1. Every morning GreenPanel software calls an API provided by SolarEdge to check for new alerts and opens service calls accordingly and then opens local services calls in the greenpanel database


Monitoring Agent Fills the new service call
In the manual process, this is how a service call is created:
1. Identifies the site (and the owning customer)
2. Checks History of the site and previous service calls and is there already an open service call or if it is a repeating issue
3. choose service call type - most of them are "breakdown". Some are "periodic maintenance", "work", "annual inspection" and there are plenty more
4. Choose Diagnosis from a list of possible diagnoses
5. Choose possible "customer diagnosis" from a list of possible customer-reported issues
6. Writing additional description - here is where the agent directs the technicians on what exactly needs to be done. they point to a specific component or panel in the site and what seems to be the issue or what needs to be checked or repaired.
7. Possibly chooses faulty inverters from a list of installed inverters at the site
8. Sets the status as "Awaiting Assignment" (ממתין לשיבוץ) (waiting for assignment)

Regional Managers receive the service call
1. Manager chooses the technician that will take the issue
2. Service call moves to status "Scheduled for execution" (לביצוע)


Technician
1. Receives the service call and reviews the details provided by the monitoring agent.
2. Takes photos of the site for documentation and evidence of the current state.
3. Fixes the issue
4. Adds Description of the fix
5. Adds photos of "after" the fix for documentation and evidence of the completed work.
6. Closes the service call (status changes to "Done - to close") (טופל)

Monitoring Agent
1. Reviews the service call and checks that the documentation was made properly
2. Verifies the fix using the monitoring tools and make sure that all measures are back to normal
3. Service call moves to status "Closed" (סגור) 



Nothing -> Awaiting Assignment -> Awaiting Execution -> Done - to close -> Closed

Nothing -> Awaiting Assignment -> Awaiting Execution -> Done - to close -> Closed



