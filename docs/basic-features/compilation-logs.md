---
sidebar_position: 3
---

# Compilation logs

## Description

The logs hold **what the compiler said about the run you just launched**, one entry per script, output included.

Open them with the **Logs** button at the bottom of the left sidebar.

:::note
The logs cover **one run**, not a history. Starting a new compilation, or emptying the script list, clears them.
:::

## The button tells you how it went

Without opening anything, its colour reports the outcome of the last run:

| Colour | Meaning |
| --- | --- |
| _Green_ | Every script compiled |
| _Red_ | At least one failed |
| Neutral | Nothing has run yet, or a run is in progress |

## What an entry holds

- The script, with a **Success** or **Failure** badge — the result of *this* run.
- The **compiler output**, verbatim, line by line. This is where the actual error message is. The location of each error is a link, see below.
- A button to **open the folder the `.pex` was written to**, [namespaces](../advanced-features/namespaces) included. Greyed out when nothing was produced.
- A button to **copy** the entry — the script, its path and the whole output — ready to paste into a bug report.
- A button to **delete** that entry, when you want the failures alone in front of you.

## Open an error in your editor

The compiler reports an error as `MyQuest.psc(42,8): variable foo is undefined`. In the logs, the `MyQuest.psc(42,8)` part is a **link**: click it, and the script opens in your editor, at line 42, column 8.

Pick the editor in the settings, under **Preferences > Script editor**:

| Choice | What a click does |
| --- | --- |
| **Default application** | Opens the `.psc` with the application Windows associates with it. It does not jump to the line. |
| **Visual Studio Code** | Opens the script in VS Code, at the line and column of the error. |
| **Custom command** | Runs the command line of your choice. `{file}`, `{line}` and `{column}` are replaced with the script, its line and its column. |

Some custom commands:

| Editor | Command |
| --- | --- |
| Notepad++ | `"C:\Program Files\Notepad++\notepad++.exe" -n{line} -c{column} "{file}"` |
| Sublime Text | `subl "{file}:{line}:{column}"` |

Without `{file}`, the script is added at the end of the command. Keep the double quotes around paths that contain spaces.

When the script cannot be opened, a message tells you to check the editor chosen in the settings.

## Finding the failure

Two switches at the top of the dialog:

- **Errors only** hides everything that compiled. On a run of forty scripts where one broke, this is the fastest way to it. When nothing failed, it says so.
- **Full path** replaces each script name with its full path. Useful when two mods ship a script with the same name and you need to know which one ran.

**Clear** at the bottom empties the logs without waiting for the next run.

## Reporting a bug

The copy button is the point of the exercise: it produces the script, its path and the compiler output in one paste.

For a bug in PCA itself rather than in your script, add the log file too — see [Support](../support).
