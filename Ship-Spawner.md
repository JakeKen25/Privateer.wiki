**Available in Privateer 0.9.10.2 Beta.** [Download Privateer 0.9.10.2 Beta](https://github.com/JakeKen25/Privateer/releases/tag/v0.9.10.2-beta). The published 0.9.10 download still has a Ship Spawner placeholder.

Ship Spawner copies ships from a different campaign into the nation you select. It leaves the source campaign unchanged.

## Choose a source

1. Open the **destination** campaign in Privateer.
2. Right-click the nation that should receive the copies and choose **Ship Spawner (WIP)**.
3. Choose **Copy from another save**. The second option, **Use built-in designs**, is not available yet.
4. Choose **Browse source…** and select a different campaign's complete Game folder.
5. Choose the **Source nation**, then use **Search** to find ships by name, class, type, or other displayed information. Click column headings to sort.

## Select and save copies

1. Select one or more ships. Use Ctrl-click for separate rows or Shift-click for a range.
2. Choose **Stage selected**. The Pending copy column shows your choices. You can stage ships from several source nations in the same batch.
3. Use **Unstage selected** to remove particular choices, or **Reset changes** to clear the batch.
4. Choose **Apply** to accept all pending copies and close the manager.
5. Use **Save** or **Save As** in the main window to write the destination campaign.

**Cancel**, Escape, or closing the copy window discards pending choices. Changing the source campaign asks before discarding a pending batch. Nothing is written to the source save.

## What the copy keeps and changes

Copies use the receiving nation as their builder. They keep the class, equipment, crew, history, build year, damage, fleet status, and construction progress. Equipment is not scaled to the destination's technology or date. A ship under construction remains under construction and may incur construction costs in-game.

Each copy receives a new identity and the required design data. It appears in the receiving nation's home area, without a commander or movement orders. Its original name is retained unless already used by that nation's roster; duplicates receive a suffix such as **(copy 2)**.

Existing history text is retained. Ordinary transfers within a save still preserve the original builder.

The operation does not directly change funds, technology, or the campaign date. It does not copy officers or fleet divisions.

## Current limits

Carriers and other ships with aircraft capacity cannot be copied. Sunk, scrapped, museum, and other historical ships are unavailable. Unsupported save formats or missing dependencies produce an error without applying part of the batch.

Keep a backup and check the result in RTW3 before continuing your campaign, particularly when copying later equipment into an earlier era.

[Home](Home) · [Validation and saving](Validation-and-saving)
