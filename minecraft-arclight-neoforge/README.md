# Arclight (NeoForge) - Minecraft

Installs and runs an [Arclight](https://arclight.izzel.io/) dedicated server on the **NeoForge** loader. Arclight is a hybrid that runs Bukkit/Spigot/Paper plugins and NeoForge mods together. The default Arclight build is `1.0.2-SNAPSHOT-a3e2991` for **Minecraft 1.21.1**.

## Unsupported NeoForge pin (read this)

Arclight `1.0.2-SNAPSHOT-a3e2991` officially bundles **NeoForge 21.1.264**. There is no supported `arclight.conf` setting or launch flag to change that.

This template still **forces NeoForge 21.1.267 by default** (`neoforgeversion`), because that was requested. That pin is **unsupported** by Arclight. It can break mods or plugins, and a future Arclight update may ignore or overwrite it. Use it only if you accept that risk.

The template does three things, on install and again in the pre-start hook (because Arclight may restore its bundled args on restart):

1. Download and run the official NeoForge installer: `java -jar neoforge-<version>-installer.jar --installServer`.
2. Patch `META-INF/installer.json` inside `arclight.jar` so Arclight will not reinstall 21.1.264 on first start.
3. Apply the [official FAQ args-file workaround](https://wiki.izzel.io/s/arclight-docs/doc/faq-ApcZ25PXVT): copy `libraries/net/neoforged/neoforge/21.1.267/*_args.txt` over the bundled `libraries/net/neoforged/neoforge/21.1.264/*_args.txt`.

To use Arclight's bundled loader instead, set `neoforgeversion` to `21.1.264` and re-install.

## Settings

| Variable | Default | Notes |
| --- | --- | --- |
| Arclight Version (`version`) | `1.0.2-SNAPSHOT-a3e2991` | Official FeudalKings NeoForge snapshot build id. Other builds of the same form can be typed in. |
| NeoForge Version (`neoforgeversion`) | `21.1.267` | **Unsupported pin.** Officially bundled is 21.1.264. Changing this requires a re-install so the new installer can run. |
| Memory (`memory`) | `2048` | Heap size in MB (`-Xms` and `-Xmx`). |
| EULA Agreement (`eula`) | `false` | Must be set to `true` or the server will exit. Writes `eula.txt`. |
| Port (`port`) | `25565` | Written into `server.properties` on first install only. |
| IP (`ip`) | `0.0.0.0` | Bind address, also written on first install only. |
| Java Version (`javaversion`) | `21` | Required for Minecraft 1.21.1. On a host environment PufferPanel downloads this JDK (`java21`). Docker uses `eclipse-temurin:${javaversion}`. |
| MOTD (`motd`) | a short default | Written into `server.properties` on first install only. |

After the first install, edit `server.properties` in the file manager (or delete it and re-install) to change IP, port, or MOTD.

## Minecraft, NeoForge, and Java

Default build (`1.0.2-SNAPSHOT-a3e2991`):

- **Minecraft 1.21.1**
- **NeoForge 21.1.264** officially bundled; this template pins **21.1.267** (unsupported)
- **Java 21**

## How install and launch work

1. Download `https://files.hypertention.cn/v1/files/arclight/branches/FeudalKings/versions-snapshot/<version>/neoforge` and rename it to `arclight.jar`.
2. Download `https://maven.neoforged.net/releases/net/neoforged/neoforge/<neoforgeversion>/neoforge-<neoforgeversion>-installer.jar` and run `--installServer`.
3. Patch Arclight and apply the FAQ args-file swap (and do that again before every start).
4. Write `eula.txt` and `server.properties`.
5. Start with `java -Xms${memory}M -Xmx${memory}M -jar arclight.jar nogui`. The stop command is `stop`.

Run the Arclight jar directly, not the `run.sh` / `run.bat` that NeoForge may generate, or plugins may not load.

Mods go in the `mods` folder and plugins in the `plugins` folder after the first start.

## Download source

Nightly and snapshot builds, including this one, are published at [arclight.izzel.io](https://arclight.izzel.io/) and through the [official download API](https://wiki.izzel.io/s/arclight-docs/doc/download-api-1W0HqasYyl) at `https://files.hypertention.cn` (the files are served from `files.hypoglycemia.icu`). This exact NeoForge jar is **not** attached to a GitHub Release; GitHub’s latest FeudalKings release is older (`1.0.1-8ec9529`).
