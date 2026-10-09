> Documentation checked against **0.9.9**, October 7, 2026. [Versions and feature status](https://github.com/JakeKen25/Privateer/wiki/Versions-and-feature-status).

## Development 0.9.9.7 — reference-based spawning

Choose **Submarine Type** to spawn a completed boat using built-in references from Game6's completed S-120 through S-125. **The destination save does not need any existing submarines, and Game6 is not required at runtime.**

1. Choose SSC Coastal, SS Submarine, SSM Minelaying, SSL Long range, or SSG Missile. There is one minelayer entry, using the S-123 reference with Accuracy=0.
2. Review the editable **Privateer X** name, which uses the first unused positive number in the nation's roster and advances after each spawn.
3. Select a **Spawn location**: the nation's saved home area or an existing submarine service location.
4. Select **Spawn**. The boat appears in service immediately with zero build time and the destination campaign's year. Spawns remain pending in this window. Choose **Apply** to accept them, then **Save** or **Save As** in the main window to write them. **Cancel**, Escape, or closing the window discards all pending submarine changes.

The built-in references retain Game6 Availability=135 and their recorded Accuracy (1 for S-125; 0 for the other selectable types). Stats are not scaled to destination technology or year. No US name, ownership or location is copied. Empty and missing rosters are supported when destination metadata is valid.

30 targeted tests and an empty-destination GUI check passed. **In-game validation is pending**, including deployment, maintenance, turn progression, naming continuity and use across eras. Availability/Accuracy semantics remain unresolved. The menu retains (WIP).

### Right-click actions

Right-click a submarine row to select it, then choose **Rename**, **Delete**, or **Repair**. Rename requires a unique name. Delete removes the record and updates the roster count; it remains reversible with Cancel until applied. Repair sets **Availability to 135** and changes no other fields or lifecycle state. All three actions remain pending until **Apply**, alongside any spawned boats.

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
