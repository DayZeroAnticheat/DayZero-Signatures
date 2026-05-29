# DayZero Signatures

The open, community‑driven cheat signature database for the [DayZero Anti‑Cheat](https://github.com/DayZeroAnticheat).

This repository holds the fingerprints of known cheat files, window titles, and process names, contributed by gamers and reverse engineers worldwide.

## How to Contribute a Signature

1. **Use the [DayZero HashCollector](https://github.com/DayZeroAnticheat/DayZero-HashCollector)** to generate a SHA‑256 hash of a cheat file.
2. Click **"Copy Hash"** and you’ll get something like:
   ```json
   {
     "file_name": "aimbot.exe",
     "sha256": "30bd7b974f6c0ef93830af2265203dae36370749011194d730f414bbcc67f8a8"
   }
   ```
3. Add your submission:
 > Create a new file in the file_hashes/ folder with a descriptive name, e.g. 2025-05-29-aimbot.json.
 > Paste the JSON as the content.
 > Optionally add extra fields: "submitted_by": "yourname", "notes": "Found on xyz forum".
4. Open a Pull Request. A maintainer will review and merge it. Once merged, your signature is officially part of DayZero.

## Signature Formats

**File hashes** (`file_hashes/*.json`)
```json
{
  "file_name": "cheat.exe",
  "sha256": "abcdef1234567890...",
  "submitted_by": "optional",
  "notes": "optional"
}
```

**Window titles** (`window_titles.json`)
A simple array of partial case‑insensitive matches:
```json
[
  "Aimbot Overlay",
  "ESP Radar",
  "HackMenu"
]
```

**Process names** (`process_names.json`)
Array of executable names (partial matches):
```json
[
  "cheat.exe",
  "injector.exe"
]
```

## Vision
This database is the first pillar of the DayZero open anti‑cheat ecosystem.
 > DayZero HashCollector builds the signatures.
 > DayZero Signatures stores them.
 > DayZero Anticheat (coming soon) will use this database to detect cheats on live game clients.

All data is free and open for any game studio to use.
Together we can make day‑zero detection a reality for every game.