> Documentation checked against **0.9.9**, October 7, 2026. [Versions and feature status](https://github.com/JakeKen25/Privateer/wiki/Versions-and-feature-status).

## Development 0.9.9.4 — submarine spawning

The local/development build adds **Spawn** for completed submarines. It replaces the earlier construction-only implementation. Published **0.9.9.1** remains read-only as described below.

1. Choose a **Submarine template** from the selected nation's **in-service boats only**. Construction and historical records are excluded.
2. The **New name** defaults to **Privateer X**, using the first unused positive number in this nation’s submarine roster (including historical boats). It advances after each successful spawn and remains editable. Review the name and select a **Spawn location** from locations already used by this nation's in-service submarines.
3. Choose **Spawn**. The new boat appears in service immediately, with zero remaining construction time and the current campaign year as its build year. The window stays open.
4. Choose **Close**, then **Save** or **Save As** in the main window to write the spawned boats.

The template supplies the type and saved stats. Spawning does not queue construction or directly charge construction costs. At least one suitable in-service template and service location are required; empty-roster spawning is not available.

Game6’s completed **S-120 through S-125** are now eligible in-service templates, covering all five types and both observed minelayer stat variants.

Identified types: **0 = SS (Submarine), 1 = SSM (Minelaying), 2 = SSC (Coastal), 3 = SSL (Long range), 4 = SSG (Missile)**.

**In-game validation remains pending:** check loading, readiness/deployment, maintenance, turn progression and a subsequent ordinary submarine order for naming continuity. Availability/Accuracy semantics and naming-counter behavior remain unresolved. The menu retains **(WIP)**; editing, transfer and deletion remain unavailable.

## Published 0.9.9.1 inventory

Submarine Manager provides a **read-only inventory** of the selected nation's submarine records, including construction and historical entries. Viewing records does not change the campaign and requires no save.

1. Use **Search** to find a name or other saved value.
2. Choose a state filter such as **In service**, **Under construction**, **Construction halted**, **Historical / sunk**, or **Unknown**. Choose All and clear Search to restore the full list.
3. Click a column heading to sort. Use the horizontal scrollbar for additional location and raw-value columns.
4. Select a row to inspect its exact saved fields below the table.
5. Choose **Close** when finished.

**Save slot** in this roster means the record's position in that nation's submarine list. It is not the campaign's Game folder number or a permanent submarine ID. Repeated names remain separate records, and missing locations remain blank.

**In service** does not establish deployment or readiness. Type 3 is identified as Long range from a verified example; other types retain their number and an unverified label. Availability, Accuracy, and Build time are raw saved values, not fully decoded readiness ratings or percentages.

Creating, renaming, transferring, removing, and editing submarines are not available.

> **Screenshot to add:** Submarine Manager with a state filter, selected submarine, and exact saved fields.

In **0.9.9**, choose **Submarine Manager (WIP)** in the nation right-click menu. The WIP label marks the unfinished editing features; the existing read-only inventory still works.

---
[Home](https://github.com/JakeKen25/Privateer/wiki/Home) · [Troubleshooting and current limits](https://github.com/JakeKen25/Privateer/wiki/Troubleshooting-and-current-limits)
