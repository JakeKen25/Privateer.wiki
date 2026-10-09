Checked October 8, 2026.

## Current published release

**Privateer 0.9.9.1** is the current published release and the version documented by this wiki. [Download 0.9.9.1](https://github.com/JakeKen25/Privateer/releases/tag/v0.9.9.1). The former 0.9.8.1 development changes are included in this release.

| Area | Previous release 0.9.8 | Current release 0.9.9.1 |
| --- | --- | --- |
| Appearance | Light interface | Persistent Dark mode option in Settings |
| Relationships | Ordinary tension editing | Alliance creation, treaty breaking, tension reset, supported player war and ceasefire, compact shared relations matrix and indicators |
| Technology | Area sliders and individual unlock checkboxes | Adds striped rows and synchronized selection radio buttons |
| Colonies | Broader home-area protection | Locks individual home provinces with saved Value at least 200; other possessions in a home area remain transferable |
| Ship transfers | Transfers existing hulls and preserves original builder | Corrected status labels and museum-status handling |
| Aircraft | Model creation requires an existing saved model | Manager opens with empty model lists and can create the first model using built-in defaults; fixed bottom controls and repeated creation using Create/Close; in-game validation pending |
| Submarines | Read-only inventory | Menu label adds (WIP); remains read-only |
| Budget | Numeric estimates and ±10% balance planning range | Removes bottom information panel and assumption editor; default calculations and ±10% range unchanged; calculations still under review |

## Development 0.9.9.7 (not yet published)

Submarine changes now remain pending until Apply; Cancel discards them. Right-click actions add Rename, Delete, and Repair (Availability=135). Submarine Type selects built-in references from completed Game6 boats S-120 through S-125. Spawning no longer requires submarines in the destination save or Game6 at runtime. Supports empty/missing rosters, editable Privateer X names, and destination home/service locations. The single minelayer entry uses Accuracy=0; the extra variant was removed. Stats retain the Game6 reference values without technology/year scaling. 30 targeted tests and an empty-destination GUI check passed; in-game validation remains pending. See [Submarine Manager](https://github.com/JakeKen25/Privateer/wiki/Submarine-Manager).

## Validation status

- War/alliance verification and implementation are complete for the supported tested workflows: [verification #28](https://github.com/JakeKen25/Privateer/issues/28), [implementation #21](https://github.com/JakeKen25/Privateer/issues/21).
- Fortification validation is complete. [Issue #27](https://github.com/JakeKen25/Privateer/issues/27) stays open for aircraft validation.
- Aircraft creation is available, but in-game validation remains pending.
- [Budget calculator #22](https://github.com/JakeKen25/Privateer/issues/22) remains open. Developer clarification is pending, with no ETA. Its 10% planning range is not a measured confidence interval.
- [Tutorials #16](https://github.com/JakeKen25/Privateer/issues/16) remain in progress. This wiki is a first pass, with screenshots and further walkthrough refinement still to come.

## Supported boundaries

War and ceasefire actions support player relationships, with a single opponent required for ceasefire. AI-only wars and multi-opponent settlements are unavailable. War-budget adjustments are outside scope. Aircraft models do not create squadrons. Carrier transfers are blocked. Submarine editing, cross-save ship spawning, and custom-nation creation are not included.

Keep release instructions and development additions clearly labeled when updating these pages. The repository's technical research documents retain the underlying evidence; unresolved research should not be described as an implemented or verified feature.

[Home](https://github.com/JakeKen25/Privateer/wiki/Home)
