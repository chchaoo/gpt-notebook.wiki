# Save & history

## Choose the right action

| Action | What happens |
| --- | --- |
| Stage edits | Updates the draft in this window |
| Save | Writes a checkpoint to the current source when supported |
| Save as folder / ZIP | Writes a copy to the destination you choose |
| Export | Creates output from the draft; does not save the source |
| Restore a version | Loads history into the draft; save afterward to keep it |

While a save is writing, you can keep editing. The checkpoint chosen at the start is written; later edits remain unsaved. Cancelled or failed writes are not successful saves. Some environments use a download-and-confirm flow instead of direct writing.

## Inspect before restoring

Open **Backups → Incremental backup management**, or click the history icon beside a conversation. Each row shows the kind of change and an excerpt. Expand **View details** to compare a historical state with the following retained saved state. Full historical content is available on demand.

![Read-only historical comparison using fictional data](https://raw.githubusercontent.com/chchaoo/gpt-notebook/main/docs/images/en/history.png)

History records net changes between successful saves, rather than every keystroke. Previews use saved states and do not include your current unsaved draft. Deleting history is permanent through the app; restoring and deleting are different operations.

## Keep these files together

| Location | Purpose |
| --- | --- |
| Export JSON and attachments | Current saved conversations and media |
| `.viewer-state/` | History index, backup preference and ordering |
| `.viewer-backups/segments/` | Incremental records needed for restoration |
| Browser local storage | Language, theme, reading position and last-opened chat |

Copy both sidecar directories with an archive if you want to keep its history. Use the app to clean history, rather than deleting one side by hand. A leading dot does not automatically hide a folder on Windows. Browser preferences do not travel with the archive.

Folder saves span multiple files and are not power-loss-atomic. Keep an independent copy of important exports.
