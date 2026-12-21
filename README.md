# BRBTrack

BRBTrack reads a saved Zoom chat and lists participants who said they stepped away.

## Quick start

On macOS 13 or later, open `BRBTrack.xcodeproj` in Xcode 15 or later. Press **⌘R**. Open the door icon in the menu bar and drop a saved Zoom chat onto the panel.

## Features

- **Absences.** Check how long each participant has been away.
- **Time window.** Adjust how far back BRBTrack reads.

## Usage notes

A return message can clear a name. The list reflects chat messages, so confirm attendance before relying on it.

## How it works

BRBTrack never connects to Zoom's API. It works entirely offline with the plain-text chat file Zoom can save locally.

**Parsing** — `ChatTranscriptParser` reads lines in the `HH:MM:SS From <sender> to <recipient>: <body>` format Zoom uses, with support for multi-line messages and Windows line endings.

**Detection** — `BRBDetector` runs a small scoring pass over each message body. Phrases like `brb`, `be back`, `quick shower`, or `need to grab` add points; permanent-exit phrases like `gotta go` or `signing off` subtract them. A score ≥ 3 counts as a BRB.

**Presence tracking** — `PresenceTracker` walks the full message history and maintains per-sender BRB state. "Now" is the timestamp of the last message in the file, not the machine clock, so replaying old logs gives consistent results.

## Usage

1. In Zoom, save your meeting chat: **Chat → Save Chat** (produces a `.txt` file).
2. Click the door icon in your menu bar to open the panel.
3. Drag the `.txt` file onto the panel, or click **Open file…** to browse.
4. BRBTrack shows everyone currently away, oldest first, with how long ago they left.
5. Use the **window** slider to change how far back to look (5–120 minutes).
6. Click **Copy list** to copy the names and times to your clipboard.

## License

MIT
