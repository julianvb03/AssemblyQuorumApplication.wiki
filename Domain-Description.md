# Domain Rules

## Academic
- Each degree program (`Degree`) is uniquely identified by its name and stores the total number of enrolled students.
- An assembly (`Assembly`) is linked one-to-one with a degree and keeps track of both the current quorum and the required minimum quorum.
- The minimum quorum is automatically calculated as 5% (rounded up) of the degree’s total student count.
- The current quorum can never be negative nor exceed the total number of students in the degree.

## Roles and Users
- There are two user roles: **Primary** and **Representative**.
- A primary user cannot be associated with any assembly.
- Each assembly can have at most one representative, and every representative must be tied to exactly one assembly.
- Primary users handle the creation and editing of degrees, assemblies, intervention types, and representative accounts.

## Assemblies
- The `is_valid` flag on an assembly is set automatically when the current quorum reaches or exceeds the minimum quorum.
- Once marked valid, the assembly retains the historical record that it achieved the minimum quorum, even if the quorum later drops.
- In the representative dashboard, the visible assembly status (valid or pending) is recalculated dynamically based on the current quorum versus the minimum.

## Interventions
- Interventions (`Intervention`) are logged within an assembly and categorized through `InterventionType`.
- Each intervention stores its description and the number of supporting participants.
- An intervention is marked as valid at the time of registration if the assembly meets the minimum quorum.
- In the representative view, the displayed status of each intervention is recomputed in real time using the current quorum (5% rule).
- Valid interventions can be exported to Excel; the spreadsheet contains only the columns: Type, Description, People in Favor, and Date & Time.

## Core Workflows
- The primary dashboard offers Bootstrap-styled forms to create and manage all core entities.
- The representative dashboard provides quick increment/decrement controls for the quorum, a field to set an exact value, and the ability to register new interventions.
- The Excel export button is enabled only when there are valid interventions stored in the database.
- Authentication routes each user to the dashboard corresponding to their role, and role-based guards prevent unauthorized cross-access.
