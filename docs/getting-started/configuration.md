---
sidebar_position: 1
---

# Configuration

On the very first launch, the [setup wizard](../introduction/installation#first-launch) walks you through the essentials.
Everything it asks — and more — lives in the settings page, reachable at any time.

Every change is saved as you type. The [Creation Kit report](creation-kit) refreshes with it.

## Game

| Setting | What it does | Default |
| --- | --- | --- |
| `game` | The game you compile for: Skyrim SE, Skyrim LE, Skyrim VR, Fallout 4 or Starfield | Skyrim SE |
| `game folder` | The folder holding the game executable | _empty_ |
| `papyrus compiler` | The path to `PapyrusCompiler.exe` | Filled in from the game folder |

The Creation Kit installs the compiler in the `Papyrus Compiler` folder of the game — `Tools\Papyrus Compiler` for Starfield.
PCA fills the path in on its own once the game folder is right.

Below those fields, the [Creation Kit report](creation-kit) tells you what is still missing.

## Compilation

| Setting | What it does | Default |
| --- | --- | --- |
| `concurrent scripts` | How many scripts are compiled at the same time | `15` |
| `output folder` | Where the compiled `.pex` are written | _empty_ — the game's `Data\Scripts` |
| `anonymize compiled scripts` | Strips your path, user name and computer name from the `.pex` header | On |

Every folder picker opens on the field's current path — on the game folder for an empty `output folder` — rather than on the last folder Windows remembers.

Lower `concurrent scripts` if your machine stalls when a compilation starts.

With a [namespace](../advanced-features/namespaces), the `.pex` still goes into its namespace subfolder of the output folder.

Anonymization is detailed in [Anonymization](../advanced-features/anonymization).

## Preferences

| Setting | What it does | Default |
| --- | --- | --- |
| `theme` | System, light or dark | System |
| `language` | English or French | Follows your system |
| `log level` | `error`, `warn`, `info` or `debug` | `info` |
| `script editor` | Where a click on a compiler error opens the script: the default application, Visual Studio Code, or a custom command | Default application |
| `editor command` | The command of a custom editor, with `{file}`, `{line}` and `{column}`. Shown for a custom command only | _empty_ |

Examples of commands are in [Compilation logs](../basic-features/compilation-logs#open-an-error-in-your-editor).

Set the log level to `debug` before reproducing a bug, see [Support](../support).

## Mod Organizer 2

| Setting | What it does | Default |
| --- | --- | --- |
| `enable` | Nothing since 5.9.0 — PCA only warns while it is on | Off |

The integration was removed. Refer to [MO2](mo2).

## Usage data

| Setting | What it does | Default |
| --- | --- | --- |
| `enable` | Sends anonymous data about how you use PCA | Off, until you answer |

Usage data is **opt-in**. A dialog asks for your consent once the setup is done, and nothing is sent until you accept. If you decline, nothing is sent at all. You can change your mind at any time in the settings.

When enabled, PCA sends the features you use — for example the number of scripts compiled, the game picked, the theme, the PCA version — and the errors of the app.

It never sends an identifier, the content of your scripts, a file path or your user name. PCA strips paths and user names from error messages and stack traces before sending them, and the telemetry server applies the same rules again when it stores and shows them.

**The collected data is public**, and browsable at [telemetry.pca.kiyozz.com](https://telemetry.pca.kiyozz.com/): a dashboard per app, and an explorer of the events.

:::info[Changed in 5.9.2]
Usage data used to be on by default. Every existing install was switched off, and PCA asks again.
:::

## About

Shows the version you are running, and lets you **run the setup wizard again**.

## Several game instances

If you juggle several instances or several games, PCA can be started with the whole configuration on the command line.
Refer to [Application Parameters](../advanced-features/application-parameters).
