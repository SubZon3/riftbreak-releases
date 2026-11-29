# RIFTBREAK: builds and patch notes

This repository holds **game builds only** (in [Releases](../../releases)) and the public changelog.
The game's source code is private.

**To play:** run the RIFTBREAK launcher. It installs the newest build from this page, shows the patch notes
and updates the game automatically whenever a new build is published.

Manual install: download `riftbreak-windows.zip` from the latest release, unzip, run `RIFTBREAK/RIFTBREAK.exe`.

Commits here mirror the game's development commits (messages only), so the launcher's "Latest commits" tab
shows what changed.

## Playing online with friends (easiest: Epic online, no setup)

1. **Host:** start RIFTBREAK, wait for "Epic online: ready" under the host buttons (a few seconds), set Bots and
   press **HOST ONLINE (EPIC)**. Your 32-character **invite code** is copied to the clipboard. Paste it to your
   friends. It stays the same on your PC. In a match, hold TAB to see it, or press F8 to copy it again.
2. **Friends:** paste the invite code into the box above **JOIN SERVER** and press it.

No Epic account and no router or port setup is needed. The connection runs through Epic's free relays.

## Playing online with an address (playit.gg / LAN), the alternative

One player **hosts** the match on their own PC and everyone else **joins** that host. It's free, and nobody
needs to change router settings. The host uses [playit.gg](https://playit.gg), a free tunnel that gives their
PC a public address.

### Joining a friend
1. Get the host's **server address** from them. It looks like `name.ply.gg:12345`.
2. Start the game, paste the address in the box above **JOIN SERVER**, then press **JOIN SERVER**.
   The game remembers the address for next time.

### Hosting a match (one-time setup, about 5 minutes)
1. Install playit: download it from https://playit.gg/download, or run `winget install DevelopedMethods.playit`.
2. Start playit. It shows a **claim link**. Open it, sign in or create a free account, and approve the agent.
3. On the playit website, click **Add Tunnel**:
   - Tunnel type: **UDP**
   - Local address: `127.0.0.1`, local port: **27015**
4. playit shows your public address (`something.ply.gg:12345`). This is your permanent server address,
   so you only send it to friends once.

### Hosting each time you play
1. Make sure playit is running. It's a Windows service, so it starts with your PC.
2. Start RIFTBREAK, set **Bots**, and press **HOST LISTEN SERVER**.
3. Friends join with your playit address. The match runs as long as you stay in it.

### Troubleshooting
- **"Version mismatch"**: open the launcher and let it update. Everyone must be on the same build.
- **Can't connect**: check the host is in a match and the tunnel shows *online* on playit.gg.
- **Same house or LAN**: join the host's local IP instead (for example `192.168.1.20`).
- **High ping**: playit's free relay adds a little latency. The player with the best connection should host.
