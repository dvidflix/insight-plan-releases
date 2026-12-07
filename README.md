# Insight Plan

Downloads of Insight Plan for Windows. The app's source code is kept elsewhere; this page only holds the releases.

## Install
1. Open the [latest release](https://github.com/dvidflix/insight-plan-releases/releases/latest) and download **InsightPlan-Setup-&lt;version&gt;.exe**.
2. Run it. It installs for you only (no admin rights needed) and adds **Insight Plan** to the Start menu.
3. Windows may say "Windows protected your PC" because the installer is not signed yet: click **More info**, then **Run anyway**.

Your projects stay on your computer, in the folder you choose in the app. It works without an internet connection.

## Updates
The app checks this page for a new version. When there is one, **Update available** appears at the top of the app: click it, then
**Restart and update**. Only the app part is downloaded (a few MB); your projects are not touched.

## The other files of a release
- `InsightPlan-app-<version>.zip` and `latest.json`: the update the app downloads by itself (signed). You do not need to download them.
- `InsightPlan-file-formats-<version>.zip`: the description of Insight Plan's settings files, for writing them yourself or with an AI assistant. See below. You do not need it to use the app.

## Writing settings files yourself (InsightPlan-file-formats zip)

Insight Plan can export and import its settings as small text files (`.json`): search sets, appearance profiles, viewpoints, colours, dashboards, generator rules and more. The zip explains exactly what goes in each file, so you can make or change one **without the app**, for example by asking ChatGPT, Claude or Copilot to write it for you.

**What is inside** (a folder called `insight-plan-file-formats`):
- `README.md`: start here. It lists every kind of file and explains how importing works.
- A page per kind, such as `sets.md`: what each field means, in words.
- `insight-plan-<kind>.schema.json`: the exact rules of the file (a "schema"). Tools and AI assistants use it to check a file is right.
- `insight-plan-<kind>.example.json`: a complete example that uses every field.

**How to use it**
1. Download `InsightPlan-file-formats-<version>.zip` from the **same release as the app you have** (the version is shown at the bottom of the app's Home page), and unzip it.
2. Pick the kind of file you want, for example *Appearance Profiles*: `appearance.md`, `insight-plan-appearance.schema.json` and `insight-plan-appearance.example.json`.
3. Give those three files to your AI assistant and say what you want in plain words, for example: *"Write an insight-plan-appearance file with a profile for concrete that turns cyan while it is built and grey when done. Check it against the schema. Return only the JSON."*
4. Save the answer as a `.json` file.
5. In Insight Plan, open **Details › Scene › Import / Export** and click **Import** on that row, or just drop the file on the list.

**Good to know**
- Importing **never deletes anything**. An item with the same id as one you already have replaces it; anything else is added.
- If something in the file is wrong, **nothing is imported** and the app says which line is wrong. Paste that message back to the assistant and ask it to fix the file.
- Easiest start: **export your own settings first**, change that file, and import it again. The names of your properties and sets are then already right.
- Files made for an older version still import. A file made for a newer version is refused: update the app first.
