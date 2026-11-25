# NeoForge - Minecraft

Installs and runs a [NeoForge](https://neoforged.net/) dedicated server. Pick a NeoForge version (or `latest`), agree to the Minecraft EULA, and the template downloads the official installer from Maven, runs `--installServer`, and launches with NeoForge's `@user_jvm_args.txt` + `@unix_args.txt` (or `@win_args.txt` on Windows) arguments.

## Settings

| Variable | Default | Notes |
| --- | --- | --- |
| NeoForge Version (`version`) | `21.1.267` | Recent stable build for Minecraft **1.21.1**. Use a specific Maven version such as `21.1.267`, or `latest` to resolve the newest stable release from `https://maven.neoforged.net/api/maven/versions/releases/net/neoforged/neoforge`. `latest` may target a newer Minecraft version. |
| Memory (`memory`) | `2048` | Heap size in MB. Written to `user_jvm_args.txt` on install and again each time the server starts, so memory changes apply without reinstalling. |
| EULA Agreement (`eula`) | `false` | Must be set to `true` or the server will exit. Writes `eula.txt`. |
| Port (`port`) | `25565` | Written into `server.properties` on first install only. |
| IP (`ip`) | `0.0.0.0` | Bind address, also written on first install only. |
| Java Version (`javaversion`) | `21` | On a host environment PufferPanel downloads this JDK (`java21`, `java25`, …). Docker uses `eclipse-temurin:${javaversion}`. NeoForge 1.20.5+ needs Java 21; NeoForge 26.x needs Java 25. |
| MOTD (`motd`) | a short default | Written into `server.properties` on first install only. |

After the first install, edit `server.properties` in the file manager (or re-install after deleting it) to change IP, port, or MOTD.

## Java

- Minecraft 1.20.5 and 1.21.x / NeoForge 20.5+ and 21.x: **Java 21**
- Minecraft 26.x / NeoForge 26.x: **Java 25**

If you set `version` to `latest`, check which Minecraft line that build targets and raise `javaversion` if needed.

## Environments

Host and Docker are both supported, matching the official Minecraft templates. The default environment is host. Docker uses `eclipse-temurin:${javaversion}` and publishes `${port}`.

## How install and launch work

1. Download `https://maven.neoforged.net/releases/net/neoforged/neoforge/<ver>/neoforge-<ver>-installer.jar` (or resolve `latest` from the Maven versions API, then download).
2. Run `java -jar installer.jar --installServer`.
3. Copy the installed `unix_args.txt` or `win_args.txt` into the server root and write memory into `user_jvm_args.txt`.
4. Start with `java @user_jvm_args.txt @unix_args.txt nogui` (Windows: `@win_args.txt`). The stop command is `stop`.

Mods go in the `mods` folder after install.
