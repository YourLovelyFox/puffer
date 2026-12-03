# PufferPanel templates

Custom [PufferPanel](https://pufferpanel.com/) 3.x server templates. The JSON schema matches the official [PufferPanel/templates](https://github.com/PufferPanel/templates) v3 format (the same layout PufferPanel clones when you use **Add Template Repository**).

## Templates

| Folder | Panel name | What it runs |
| --- | --- | --- |
| `youer` | Youer 1.21.1 - Minecraft | [Youer](https://mohistmc.com/downloadSoftware?project=youer&projectVersion=1.21.1) 1.21.1, a NeoForge + Bukkit/Spigot hybrid. Java 21. |
| `minecraft-arclight-neoforge` | Arclight (NeoForge) - Minecraft | [Arclight](https://arclight.izzel.io/) NeoForge for Minecraft 1.21.1. Java 21. The NeoForge pin is unsupported; see that template's README. |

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
├── youer/
│   ├── youer.json
│   └── README.md
└── minecraft-arclight-neoforge/
    ├── minecraft-arclight-neoforge.json
    └── README.md
```

Keep this structure at the root of the GitHub repository you add. Do not nest a template folder one level deeper, and do not put a JSON file at the repo root — the panel will not see it.

## Add this as a template repository

1. This repository is already public: `https://github.com/YourLovelyFox/puffer.git`. The default branch is `main`.
2. In PufferPanel, open **Templates** and click **Add Template Repository**.
3. Fill in the dialog:

   - **Repository Name:** `YourLovelyFox templates` (any unique name is fine)
   - **Repository URL:** `https://github.com/YourLovelyFox/puffer.git`
   - **Repository Branch:** `main`

4. Save the repository, open it, and import the template you want.
5. Create a server from that template, set the EULA to true, then click **Install** and **Start**. The first start can take several minutes.

PufferPanel clones `refs/heads/<branch>` only, so the branch name must exist and is case-sensitive. Use `main`, not `v3` (that branch name is for the official templates repo).

## Import a single template instead

If you do not want to use the repository, open **Templates** → **Import** (or **New**), paste the contents of the template JSON, and save it as a local template.

## Requirements

- PufferPanel 3.x (written against the v3 template schema used by PufferPanel **v3.0.9**, the current stable release)
- Java 21 for these Minecraft 1.21.1 builds
- An agreed Minecraft EULA (`eula` must be true or the server will refuse to start)

## License

Apache License 2.0, the same license as the official PufferPanel templates.
