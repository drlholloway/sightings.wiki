# Data, backup and export

All readings, sweeps, parts, bins and notes live in one SQLite file on the device. Nothing is sent anywhere; the app has no accounts or analytics.

| Platform | Location |
|---|---|
| macOS | `~/Library/Application Support/dev.laneholloway.workbench/dca75_workbench.sqlite` |
| Linux | `~/.local/share/dev.laneholloway.workbench/dca75_workbench.sqlite` |
| Android | app‑private storage (use Backup to get a copy) |

**Backup** (Settings) takes a consistent snapshot and opens a save dialog for it (on Android it opens the share sheet instead, so you can send it to Drive, a file manager or another device); **Restore** replaces the database with a chosen backup (the current one is kept as `.bak`). The file is plain SQLite and can be opened with any SQLite tool; readings keep the raw 64‑byte frame from the unit, so the app can **re‑decode** old readings after a decoder fix without losing your tags.

*macOS builds before 0.3.2 lost the file‑access entitlement during signing, so the Backup and Restore dialogs silently failed to open. Upgrade to 0.3.2 or newer.*

**CSV:** History exports the readings shown, a bin page exports its members, and the Curves tab exports the plotted traces (`trace,x,y`). **PNG:** the plot.
