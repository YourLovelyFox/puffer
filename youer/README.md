# Youer 1.21.1 - Minecraft

Installs and runs a [Youer](https://mohistmc.com/downloadSoftware?project=youer&projectVersion=1.21.1) dedicated server. Youer is a MohistMC hybrid: NeoForge mods and Bukkit/Spigot plugins on **Minecraft 1.21.1**. It requires **Java 21**.

## Settings

| Variable | Default | Notes |
| --- | --- | --- |
| Youer Build (`build`) | `latest` | `latest`, or a numeric build id from the [builds API](https://api.mohistmc.com/project/youer/1.21.1/builds) (the `id` field, for example `1032`). The short commit hash on the download page is not a build id. |
| Memory (`memory`) | `4096` | Heap size in MB (`-Xmx`). Youer's own start script uses 4 GB. Modded servers usually need more. |
| EULA Agreement (`eula`) | `false` | Must be set to `true` or the server will exit. Writes `eula.txt`. |
| Port (`port`) | `25565` | Written into `server.properties` on first install only. |
| IP (`ip`) | `0.0.0.0` | Bind address, also written on first install only. |
| MOTD (`motd`) | a short default | Written into `server.properties` on first install only. |
| JVM Arguments (`jvmArgs`) | empty | Extra arguments inserted before `-jar`. |

After the first install, edit `server.properties` in the file manager (or delete it and re-install) to change IP, port, or MOTD. Changing the build requires a re-install so the new jar is downloaded.

## Minecraft and Java

- **Minecraft 1.21.1** (the only Youer version this template installs)
- **Java 21**
- On a host environment PufferPanel downloads Java 21 (`java21`). Docker uses `eclipse-temurin:21`.

## How install and launch work

1. Download `https://api.mohistmc.com/project/youer/1.21.1/builds/${build}/download`. Mohist redirects that URL to a jar named `youer-1.21.1-<commit>-server.jar`.
2. Rename that jar to `server.jar`.
3. Create `mods` and `plugins`.
4. Write `eula.txt`, and write `server.properties` only if it does not already exist.
5. Start with `java -Xmx${memory}M -jar server.jar nogui`. The stop command is `stop`.

The first start downloads NeoForge libraries, so the machine needs outbound network access and the console stays busy for a while.

Mods go in `mods`. Plugins go in `plugins`.

## Download source

Builds are published by [MohistMC](https://mohistmc.com/downloadSoftware?project=youer&projectVersion=1.21.1). The panel download uses `https://api.mohistmc.com/project/youer/1.21.1/builds/<build>/download`.
