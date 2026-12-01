# Cozy Kingdoms downloads

**Current playtest: v0.21.0 update · pending manual gameplay verification · multiplayer protocol 10**

| Download | What to do |
|---|---|
| [Windows client ZIP](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.21.0-playtest.2/CozyKingdoms-v0.21.0-Windows-Client.zip) | Extract all files to a writable folder, then run `CozyKingdoms.exe`. Keep the EXE, console companion and PCK together. |
| [Android APK (ARM64)](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.21.0-playtest.2/CozyKingdoms-v0.21.0-Android-debug.apk) | Install over the existing app; do not uninstall or clear its data. |

[Release notes](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/tag/v0.21.0-playtest.2) · [Checksums](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.21.0-playtest.2/SHA256SUMS.txt) · [Previous releases](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases)

## Play multiplayer

Open Cozy Kingdoms and choose **Multiplayer > Host Game**. The Windows game starts the local Stage 10 server and opens a connected client. Keep the host window open while playing, then use **Save and Return to Menu** before closing it.

Choose **Multiplayer > Join Game** to browse public and local campaigns, see player counts, and join one. The last successful connection remains available as a recent server. **Advanced connection settings** supports direct entry. Internet hosts still need inbound UDP 17174 routing; there is no relay or automatic port forwarding.

The older v0.19.0 dedicated-server ZIP belongs to the older playtest flow. Use matching v0.21.0 games for a Stage 10 campaign. Keep real saves and backups; this update does not delete them.

## Release scope

This build includes the Stage 9/10 campaign, border reinforcement logic, public and local server browsing, recent Android controls and other game updates. Standard Godot Windows and Android exports completed. The custom hardware safeguard system was removed from the source project. The NPC routing fix, wall-to-cliff placement, directory hosting and joining, released-binary multiplayer behavior and physical Android gameplay still need manual verification.

Android package `com.jmthacker1990.cozykingdoms` retains its previous signing certificate, with versionCode 210. Windows binaries are unsigned. Source code is maintained in a separate private repository.
