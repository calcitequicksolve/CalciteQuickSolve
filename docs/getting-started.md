# Your first few minutes.

Open the app, save a calculation, and make the workspace feel like yours.

<a id="open"></a>

## Open CalciteQuickSolve

Download and launch the Windows desktop app from the home page or Releases page. The calculator is ready without an account.

- Type 125 * 24 in Expression. The result updates as you type.
- Press Enter to save the expression and result in History. The input clears for your next calculation.
- Use the full workspace for history, variables, and graphs.

![Open CalciteQuickSolve](images/first-calculation.png)

<a id="library"></a>

## Choose a home for your notes

Keep your notes in General, or create separate workspace folders for different projects and devices.

- Open Settings → Workspaces to create or connect a workspace. Activate one or more and choose the New notes default.
- Share only the complete workspace folders you want on another device using your sync tool. Keep files available offline.
- The workspace bubble beside a note’s byte count shows where it belongs. Choosing a folder does not start the Notes trial.

[Set up a library and a second computer](sync.md)

![Choose a home for your notes](images/workspace-settings.png)

<a id="quick"></a>

## Keep Quick Calc nearby

Press Ctrl + Alt + Space to open the small calculator from your desktop. Press Escape when you are finished. You can customize shortcuts in Settings.

- Enter saves the calculation and clears the quick input.
- Ctrl + Shift + C copies the result.
- The arrow keys recall earlier expressions; Ctrl + L clears the input.

> On a fresh installation, the first launch enables Start with Windows so the app starts in the tray when you sign in. Change it in Settings → Desktop and save your settings. Existing users keep their saved choice. With startup off, open CalciteQuickSolve manually before using global shortcuts. Closing the window keeps the app in the tray; Quit stops the shortcuts.

![Keep Quick Calc nearby](images/quick-calculation.png)

## Sync while the window is hidden

On Windows, you can leave the app in the tray and continue syncing. Connected servers send WebSocket notifications when something changes. If a connection cannot use WebSockets, the app checks at the interval you set in Sync settings. Local edits still autosave on your usual schedule.

For shared folders, keep **Watch external files** enabled. Windows tells the app about changes. A safety scan every five minutes catches missed notifications. If a folder cannot be watched, the app checks it every five seconds while it retries.

<a id="tray-and-quit"></a>

## Choose what a tray click does

Open Settings → Desktop and set Tray left-click, then choose Save. Right-click always opens the tray menu.

| Left-click choice | What opens |
| --- | --- |
| Menu | The existing tray menu. This is the default. |
| Calc | The full calculator window. |
| Notes | The full Notes window. If Notes is unavailable, the calculator opens instead. |

> Closing the main window keeps CalciteQuickSolve running in the tray. To exit, use Quit at the bottom of any settings category. The confirmation warns that global shortcut keys will no longer work until you launch the app again. Choose Cancel to keep it running, or Save and quit to save your settings and current note before exiting.

<a id="notes"></a>

## Try Notes

Open Settings → License and start the 30-day Notes trial. Switch to Notes, choose New note, and give your note a title.

> Notes is a $19.00 USD one-time upgrade, with a 30-day trial. Scientific calculations and graphs stay free.

[Insert, attach, and import files](note-files.md)
[Set up live exports](note-exports.md)
[Trials and offline activation](licensing.md)
[Open Notes and calculations from browser links](browser-links.md)

![Try Notes](images/notes-file-workflow.png)

<a id="updates"></a>

## Choose how to update

On Windows, Settings → Updates checks the public CalciteQuickSolve GitHub repository and shows the current version. Preferences apply immediately. Automatic checks run at startup and every six hours while the app is open; checking needs no GitHub account. Android APK updates are downloaded from GitHub Releases and installed using Android’s package installer.

- Installed copies can choose Install now and reopen or Update on next restart. Update automatically downloads an eligible update in the background and installs it at the next app launch.
- Standalone copies check GitHub for updates and open GitHub Releases to download a replacement EXE.
- Windows can check for updates through GitHub or calcitequicksolve.app. If a download fails because of a network error, the app tries the other source once. The app verifies the update signature and SHA-256 checksum for the same installer from either source.
- If you have 0.1.7 installed on Windows, choose Check for updates again. If the error persists, save your work, quit the app and run the latest Windows installer over your existing copy.
- Update to betas is off by default. Turn it on and choose Check for updates to try beta releases. You still receive newer production releases. Changing this option cancels queued updates. Turning it off never downgrades the app.
- Turning off Enable updates stops checks, downloads, queued installation, and notifications. Automatic checks and notifications can also be controlled separately.
- Dismiss hides the current version's update notice until a newer version is found; the release remains visible in Settings.
- Closing the main window leaves the app running in the tray. A queued update waits until you quit and launch the app again.

<a id="settings"></a>

## Choose what to enable

Settings contains themes, layout options, security, semantic search, and MCP access. Semantic search and MCP are both off by default; enable them only when you want those workflows.

- Enable semantic search to make Begin download and Import model folder available. Enabling alone never starts a download.
- MCP needs a configured vault and an unlocked UI to create agent grants.
- Choose a backup location and make a first export before building a large library.
- Settings → About shows the running executable’s path.

<a id="help"></a>

## Read the documentation in the app

Open Settings → Help & Docs. Search the bundled guides or choose a document from the list. Guides and screenshots are available offline; external links open your browser.

![Read the documentation in the app](images/help-docs.png)
