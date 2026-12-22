# Browser links and Windows tray controls

Browser links bring the main app window forward and open the requested page or note. The note’s workspace must be connected on that computer.

[Start a calculation or a new note](browser-links.md#prefill)

## Enable or repair browser links

The Windows installer registers CalciteQuickSolve links for your Windows user. A standalone copy can register itself on its first launch when no existing registration is present. Put the standalone EXE in its permanent folder before launching it.

For an existing setup, open **Settings → Desktop → Enable browser links**. This applies immediately. Turning it off keeps links disabled on later launches. After moving a standalone EXE, open it and choose **Repair browser links**. **Refresh status** checks the current registration.

Your browser may ask permission to open the app. If a link does nothing, launch CalciteQuickSolve manually and check these settings.

## Available links

| Link | Opens |
| --- | --- |
| `calcitequicksolve://settings/license` | Settings → License. It opens the page without activating anything. |
| `calcitequicksolve://open/calc` | The calculator, keeping the current expression. |
| `calcitequicksolve://open/calc/2%2B3*4` | The calculator with `2+3*4` filled in. Evaluate it to save the result. |
| `calcitequicksolve://open/notes` | Notes in the main app. |
| `calcitequicksolve://open/search` | Advanced search. |
| `calcitequicksolve://open/note/<id>` | An existing note in a connected workspace. Replace `<id>` with its UUID. |

Note links do not transfer notes, connect missing workspaces, or unlock protected content. Creation and editing still require Notes access.

[Create a note from a browser link](browser-links.md#create-note)

## Keep drafts when following links

Opening License settings keeps your note and calculator drafts. Reopening the same note keeps its current draft. When switching to another note with unsaved changes, choose **Save and continue** or **Cancel**. A link that would replace a calculator expression asks first.

## Tray clicks and new notes

Set **Settings → Desktop → Tray left-click** to **Menu**, **Calc**, or **Notes**, then save settings. Right-click always opens the tray menu. If Notes is unavailable, the Notes choice opens Calc.

Opening Notes from the tray or the global Notes shortcut starts a fresh note by default and preserves the previous draft. Turn off **Create a new note when opening Notes from a hotkey or tray** in **Settings → Notes** to continue the previous note instead.

## Close or quit

Closing the main window keeps CalciteQuickSolve running in the tray, so global shortcuts remain available.

To stop the app, choose **Quit**. **Cancel** keeps it running; **Save and quit** saves settings and your current writable note before exiting. If saving fails, the app stays open. Global shortcuts work again after you launch the app.
