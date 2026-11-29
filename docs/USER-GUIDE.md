# User guide (for researchers)

A 2-minute walkthrough. No coding, no admin rights.

## 1. Get the app
Current version: **2.2.0**. Pick the one file that matches your computer and click to download it.

| Your computer | Download | What it is |
| --- | --- | --- |
| **Windows** (most people) | [Installer](https://github.com/zmobariz/bulk-uploader-for-figshare/releases/download/v2.2.0/BulkUploaderForFigshare-2.2.0-setup-win.exe) | Installs for you only (no admin rights), adds a Start-menu shortcut and **updates itself**. |
| Windows, can't install software | [Portable app](https://github.com/zmobariz/bulk-uploader-for-figshare/releases/download/v2.2.0/BulkUploaderForFigshare-2.2.0-portable-win.exe) | One file you just double-click. Nothing is installed; you download new versions yourself. |
| **Mac** with Apple Silicon (M1 or later) | [Mac app (.dmg)](https://github.com/zmobariz/bulk-uploader-for-figshare/releases/download/v2.2.0/BulkUploaderForFigshare-2.2.0-mac.dmg) | Open it and drag the app into **Applications**. |
| **Linux** | [AppImage](https://github.com/zmobariz/bulk-uploader-for-figshare/releases/download/v2.2.0/BulkUploaderForFigshare-2.2.0-linux.AppImage) | One file; make it executable (`chmod +x`) and run it. Updates itself. |

Not sure which Mac you have? Apple menu → **About This Mac**: if it says *Chip: Apple M…*, use the
download above. Intel Macs (*Processor: Intel…*) aren't supported by the desktop app yet; use the
web version instead (see the [README](../README.md#quick-start-web-app)) or ask your IT team.

Older versions are on the [Releases page](https://github.com/zmobariz/bulk-uploader-for-figshare/releases).

### First launch: the security warning is expected
The app is free and isn't code-signed (that needs a paid certificate), so your computer will warn
you the first time. This happens once. You don't need administrator rights.

- **Windows:** if you see *"Windows protected your PC"*, click **More info**, then **Run anyway**.
  If your browser says the download "isn't commonly downloaded", choose **Keep**.
  **If it says "Smart App Control blocked an app that may be unsafe"** there is no *Run anyway*
  button: Smart App Control blocks every app that isn't code-signed, with no per-app exception.
  Don't switch Smart App Control off just for this app (on some Windows versions it can't easily
  be switched back on). Use the [web version](../README.md#quick-start-web-app) instead, or ask
  your IT team. A code-signed Windows build is planned.
- **Mac:** open the app once. When macOS says it can't be opened, click **Done**, go to
  **System Settings → Privacy & Security**, scroll down and click **Open Anyway**, then confirm.
  (On older macOS versions you can instead right-click the app → **Open** → **Open**.)
- **Linux:** right-click the file → **Properties → Permissions → Allow executing**, or run
  `chmod +x BulkUploaderForFigshare-2.2.0-linux.AppImage`, then double-click it.

Work computer blocks it? Send your IT team the
[Deployment & security notes](DEPLOYMENT-AND-SECURITY.md); they can approve the file by its checksum.

### Updating
- **Windows installer and Linux:** the app downloads new versions in the background and shows a
  **Restart to update** button. Nothing installs until you click it.
- **Windows portable and Mac:** the app shows a banner when a new version is out. Download the new
  file from the [Releases page](https://github.com/zmobariz/bulk-uploader-for-figshare/releases/latest)
  and replace the old one.

### Optional: check your download is genuine
Each release lists a SHA-256 fingerprint for every file in `SHA256SUMS.txt` on the
[Releases page](https://github.com/zmobariz/bulk-uploader-for-figshare/releases). On Windows,
open PowerShell in your Downloads folder and run `Get-FileHash .\<file name>`; on Mac or Linux,
run `shasum -a 256 <file name>`. The result should match the line for that file.

## 2. Connect
In Figshare: **Account settings → Applications → Personal tokens → Create**. Copy the token,
paste it into the app, and click **Test connection**.

## 3. Load your spreadsheet
One row per item; the first row holds your column headers. Use **Download template** in the app
to start from an example. Your column names can be anything — you map them next.

## 4. Map columns
The app auto-matches columns to Figshare fields on load; adjust the dropdowns if needed.
Click **Save** to store the mapping as a reusable template.

## 5. Pre-flight check
Click **Pre-flight check**. It reads your existing Figshare items and flags, per row:
duplicates (in your sheet *and* already on Figshare), invalid category/licence IDs, unmatched
files and missing IDs. **Start stays disabled until all blocking errors are fixed.**

## 6. Run
Pick **Save as draft** (recommended) or **Publish live**, then **Start**. Watch per-row progress,
**Retry failed** if needed, and **Download sheet + IDs/DOIs** for your records.

## Tips
- Keep items as **drafts** until you've checked them in Figshare; publishing mints a public DOI.
- Re-running a sheet? Set **"If a title already exists"** to *Skip* or *Update* to avoid duplicates.
- To attach data files, switch to **Metadata + files** and drag in the files your sheet references.
