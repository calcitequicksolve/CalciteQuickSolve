# Library folders and external synchronization

Keep your library on this computer or choose a folder managed by Syncthing, Google Drive, or another sync app. CalciteQuickSolve works offline; the sync app transfers the files.

Keep the full history and attachments folders together. Windows and Android support shared workspace folders. On Android, choose **Shared folder** when creating a workspace, grant access through the folder picker, and select the created subfolder in Syncthing. Keep Calcite running while exchanging changes. Private local and QR-received workspaces stay app-private until you move or copy their notes into a shared workspace. Main-library/profile switching and full-profile restore remain unavailable on Android. See [Android setup and folder permissions](android.md#shared-folders) and [QR transfers](qr-transfers.md).

Folder sync alone does not transfer calculations. A calculation link works on another device once the matching record is available there.

## Select workspace folders

Open **Settings → Workspaces**. Enter a name such as **Phone** and choose **Create empty workspace**. Select a parent directory; Calcite creates a separate `Calcite-Workspace-<name>-<UUID>` folder. To use a received folder, choose **Connect workspace folder** and select its root containing `cqs-library.json`.

- Activate one or more workspaces using the checkboxes in Settings or the history sidebar. History, search and Trash show their combined notes.
- Choose the default save workspace for new notes, imports and calculations. Existing notes, drafts and calculations keep their workspace.
- The workspace bubble beside the editor's byte count identifies the note's destination or owner. Workspace names also appear in search results. Window and tab titles show only the note name.
- Use **Rename** beside a workspace in **Workspaces** to change its display name on this device. Folders and note ownership stay the same.
- An inactive workspace stays connected and included in backups. Existing open editors keep working. Activation changes the view, not what Syncthing transfers.

To keep **General** only on desktop, create **Phone** separately and share only Phone's entire folder with Syncthing. Keep General's folder and the parent directory out of that sync share. Connect the received Phone folder on the other device. Activate General and Phone on desktop, and choose Phone as the other device's default.

With two or more active workspaces and note metadata visible, expand **Workspace** below **Tags** for **Move to workspace…** and **Copy to workspace…**. Move keeps its ID, attachments and history together. Copy creates an independent note and attachments with new IDs; edits do not propagate to the original. Both save current edits first. Encryption is preserved; signatures must be applied again after changing the workspace. A moved note is available only on devices with its destination workspace. Wait for synchronization to finish before editing on another device.

Workspace connections, active selections and default destinations stay local to each device. Protected workspaces carry their own password-encrypted key bundle.

## Protect a workspace on PC and phone

Create and unlock a local vault in **Settings → Security**. In **Workspaces**, choose **Protect workspace** and set a workspace password. Each protected workspace gets its own random encryption key. Protection covers its notes, attachments, history and Trash, including future notes. Wait for encryption to finish before sharing the folder.

On another device, set up and unlock its local vault, connect the shared folder, then use **Unlock workspace** with the workspace password. Its key is saved inside that device's local vault. Android biometrics or the device PIN can then unlock those local keys. Biometric credentials do not travel to the PC.

For QR sharing, both vaults must be unlocked. Send the protected workspace with **Password** encryption and enter that transfer password on the receiver. The key is encrypted before it enters the QR data and is saved only after **Import and merge**. Receiving without a configured, unlocked vault is rejected. Auto-lock pauses through transfer and review, then restarts when you finish or cancel; manual locking still ends the transfer.

The local master password, workspace password and QR transfer password are separate settings. Changing a workspace password rewraps the same key; it does not revoke existing key copies. Changing the local master password requires Android device unlock to be enrolled again. See [Security and backups](security-and-backups.md) for the complete flow and recovery options.

## Original library profile controls

The **Library location** controls below switch the entire primary profile and restart the app. Use **Workspaces** to connect multiple folders at once.

## Choose a library

Open **Settings → Files & storage → Library location**.

- **Create a library folder:** choose a parent folder. Calcite creates a `Calcite-Library-<UUID>` folder and copies your saved notes, attachments, versions, and Trash. Your original library remains intact.
- **Open an existing library:** choose the library folder containing `cqs-library.json`. Check its name and note count before continuing. This opens that library; it does not merge it with the previous one.
- **Return to original local library:** opens the original library again. Changes made in the selected folder are not copied back automatically.

Review the path, then choose **Use library and restart**. Resolve any save errors before switching. You can dismiss the first-start suggestion with **Not now** and set up a library later.

## Use the same library on two computers

1. On computer A, create a library folder and configure your sync app to share the entire generated folder.
2. Include `cqs-library.json`, `cqs-workspace-vault.json` when present, and everything inside `notes`. Keep the files available offline, not just as cloud placeholders.
3. Wait for the first transfer to finish. On computer B, choose **Open an existing library**, select that same synchronized library, then **Use library and restart**.
4. For a protected workspace, unlock the receiving local vault, then choose **Unlock workspace** with the workspace password. Older selective per-note encryption still uses **Settings → Security → My private identities & shared keys → Encrypted key backup & transfer**. Each device keeps its own local master password.

Configure your provider for synchronization between the intended computers. Backing up a folder to a cloud account alone may not synchronize edits in both directions.

[Follow the Syncthing example](syncthing.md)

## What syncs

Notes, attachments, versions, Trash, assigned labels, tags, note links, and note protection information travel with the library.

Settings, shortcuts, window positions, calculator history, variables, graphs, saved searches, local vault files, private identities, Notes activation, and export destinations stay on each computer. A protected workspace shares only its password-encrypted workspace key. A link to a saved calculation needs that calculation's history on the other computer too.

## Updates and conflicts

Enable **Watch external files** and **Automatically apply non-conflicting note updates** in Workspaces. Allow saves and transfers to finish before changing computers.

Complete incoming changes appear automatically when they can be applied safely. Missing attachments or decryption keys can delay them. Unsaved edits remain available for conflict review. Simultaneous edits are not automatically merged; review conflicts and keep the versions you need.

If the selected folder is missing or unavailable, reconnect it or choose another library in Settings. Calcite does not silently replace it with an empty folder.

## Back up and check your setup

Sync also transfers deletions. Backups include every connected workspace, including inactive ones. Keep **All — full library backup** and **Notes, images & keys** backups outside the Phone share: they can contain General and encrypted key stores too. Save drafts and review pending incoming changes first; unsaved edits and unaccepted files are excluded. Follow **RESTORE.txt**: restore the primary profile with Calcite closed, unlock its restored keys, then copy each additional **workspaces/&lt;workspace-id&gt;** folder to an empty location and connect it. Do not overwrite a live synced folder. Choose active workspaces and the default destination again on each device.

Create a test note on A, edit it on B, and confirm the change returns to A. Repeat with an attachment and an encrypted note if you use them.

[Security and backups](security-and-backups.md)

# Recover an unavailable workspace

QR-received copies retain the same workspace identity. New shared manifests use that stable ID; older device-local folder IDs may differ without blocking sync.

If cqs-library.json or the notes folder is missing, use Reinitialise workspace below the warning or in workspace Details. Check the exact folder and cached-file counts, read the data-loss warning, and confirm. Metadata is backed up locally; only missing cached files are restored. Existing received files, cached history and keys are kept. A wrong workspace or stale confirmation is rejected. Android restores its shared folder metadata and resets its transport deletion baseline only after confirmation.

Activating Phone does not move notes into it or change the default save destination. Move a note from a device-only workspace into the shared workspace before expecting folder synchronization.

For a note that has never been saved, expand Workspace below Tags and choose Save new note in. The picker disappears after the first save; Move to workspace and Copy to workspace remain available. Changing the draft destination retains its note ID and attachments without adding a history entry.

Use the refresh icon beside History after file sync to scan received files and reload the list and open note. Unsaved changes stay protected. Android hides Live Markdown / text and Live encrypted export because persistent export destinations are not supported there; one-time exports remain available. Desktop live-export format controls appear below their checkbox only while enabled.
