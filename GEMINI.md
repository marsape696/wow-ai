# WoW: Forever Addon & AI Development (wow-ai)

## Environment & Paths
- **Upstream Repo:** chelinho139/wow-ai (local repo root)
- **Live Addon Path:** `<WOW_FOREVER_ROOT>\Interface\AddOns\WoWAI`
- **Client Version:** World of Warcraft: Forever 1.60.1 (`## Interface: 16001`)
- **Installed Addons:** EllesmereUI, ForeverAuras, BugGrabber, BugSack, Baganator, Syndicator, Details!, Leatrix Maps, Questie, WoWAI
- **Backup Location:** Local timestamped backup directory outside the repo

## Coding & Safety Rules
1. **Always Back Up First:** Copy modified files to a timestamped local backup directory before overwriting anything in `<WOW_FOREVER_ROOT>`.
2. **Client 1.60.1 Compatibility:** Target Lua 5.1 / Interface 16001 APIs; do not use retail C_* namespaces unless verified in the Forever client.
3. **File Encoding:** Save all .lua, .xml, and .toc files as UTF-8 without BOM.
4. **Verification:** Check !BugGrabber.lua in WTF or run /bugsack in-game after every /reload.
