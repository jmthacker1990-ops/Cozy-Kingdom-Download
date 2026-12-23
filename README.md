# Cozy Kingdoms downloads

**Current release: v0.25.0 — Living Kingdoms and Frontline Update**

| Download | What to do |
|---|---|
| [Windows client ZIP](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.25.0/CozyKingdoms-v0.25.0-Windows-Client.zip) | Extract all files into a writable folder. Run CozyKingdoms.exe and keep the EXE, console companion, and PCK together. |
| [Android APK (ARM64)](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.25.0/CozyKingdoms-v0.25.0-Android-debug.apk) | Install over your existing app; do not uninstall or clear data. Back up important saves. |

[Release notes](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/tag/v0.25.0) · [Checksums](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases/download/v0.25.0/SHA256SUMS.txt) · [Previous releases](https://github.com/jmthacker1990-ops/Cozy-Kingdom-Download/releases)

## Multiplayer
Use matching 0.25.0 clients. Windows supports both 5×5 Campaign and Single Map hosting. Choose **Host Game** to start a server and play automatically, or **Host without joining** to leave a server running while you are away. Use Server Hosting to review the host dashboard; Leave Game (Keep Server Running) disconnects your character without stopping the server. Keep the PC awake and the server window running. Save and Return to Menu shuts down the server safely.

Choose **Join Game** to browse servers. Advanced connection settings supports direct join. Internet hosts still need appropriate inbound UDP 17174 routing; there is no relay or automatic port forwarding.

## Known limits
The campaign allows at most five simultaneously loaded native regions. Concurrent cold-region crossings under heavy multiplayer load can still stall loading. Smaller localhost tests passed, but real internet multiplayer and physical Android gameplay remain unverified. See the release notes. Preserve backups.

The Android package com.jmthacker1990.cozykingdoms retains its signing certificate (version code 437). Windows binaries are unsigned. Source is maintained in a separate private repository.