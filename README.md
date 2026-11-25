# PufferPanel NeoForge templates

A dedicated [NeoForge](https://neoforged.net/) Minecraft server template for [PufferPanel](https://pufferpanel.com/) 3.x. Official PufferPanel template packs do not ship a standalone NeoForge template, so this repository is meant to be added as a custom template repository.

The JSON schema matches the official [PufferPanel/templates](https://github.com/PufferPanel/templates) v3 format (the same layout PufferPanel clones when you use **Add Template Repository**).

## Repository layout

PufferPanel 3.x (`services/templates.go`) clones the branch you enter, then:

- scans only first-level directories (skips hidden folders such as `.git`)
- loads every `*.json` file in those folders except `data.json`
- uses the filename without `.json` as the template name
- attaches a sibling `README.md` as the template readme in the panel

This repository follows that layout:

```
.
├── LICENSE
├── README.md
└── minecraft-neoforge/
    ├── minecraft-neoforge.json
    └── README.md
```

Keep this structure at the root of the GitHub repository you add. Do not nest the template folder one level deeper, and do not put the JSON file at the repo root — the panel will not see it.

## Add this as a template repository

1. Push this folder to a **public** GitHub repository (or another Git host PufferPanel can clone). The default branch should be `main`.
2. In PufferPanel, open **Templates** and click **Add Template Repository**.
3. Fill in the dialog:

   - **Repository Name:** `NeoForge` (any unique name is fine)
   - **Repository URL:** `https://github.com/<you>/<repo>.git`
   - **Repository Branch:** `main`

4. Save the repository, open it, and import or use **NeoForge - Minecraft** (`minecraft-neoforge`).
5. Create a server from that template, set the EULA to true, then click **Install** and **Start**.

PufferPanel clones `refs/heads/<branch>` only, so the branch name must exist and is case-sensitive. Use `main`, not `v3` (that branch name is for the official templates repo).

## Import a single template instead

If you do not want to host a Git repo, open **Templates** → **Import** (or **New**), paste the contents of `minecraft-neoforge/minecraft-neoforge.json`, and save it as a local template.

## Requirements

- PufferPanel 3.x (written against the v3 template schema used by PufferPanel **v3.0.9**, the current stable release)
- Java 21 for NeoForge 1.20.5+ / Minecraft 1.21.1 (the default). Minecraft 26.x / NeoForge 26.x needs Java 25
- An agreed Minecraft EULA (`eula` must be true or the server will refuse to start)

## License

Apache License 2.0, the same license as the official PufferPanel templates.
