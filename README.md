# Captix — Releases

**Capture once. Document everything.**

Captix is a local-first Windows system tray companion and Chromium MV3 sensor built for manual QA documentation. Press a global hotkey from any window to freeze and capture screenshots, automatically attach web app metadata, recorded steps to reproduce, console errors, and failed network requests, annotate with burned-in blur, and export directly to local Markdown folders, GitHub Issues/Repos, Notion, or Google Docs (`.docx`).

- **Website:** [https://rocketpuncher1000.github.io/captix-releases/](https://rocketpuncher1000.github.io/captix-releases/)
- **Latest Release:** [Download Latest](https://github.com/rocketpuncher1000/captix-releases/releases/latest)
- **Bug Reports & Feedback:** [Open an Issue](https://github.com/rocketpuncher1000/captix-releases/issues)

---

## Downloads (Windows x64)

Every release publishes three verified artifacts on the [Releases page](https://github.com/rocketpuncher1000/captix-releases/releases):

| Artifact | Description |
|---|---|
| `Captix_<version>_x64-setup.exe` | Windows x64 NSIS desktop tray app installer |
| `captix-companion-<version>-chrome.zip` | Thin Chromium MV3 companion extension (Chrome, Edge, Brave) |
| `SHA256SUMS.txt` | SHA-256 checksums for verifying downloads |

### Verify Checksums (PowerShell)

```powershell
Get-FileHash .\Captix_*_x64-setup.exe -Algorithm SHA256
```

> **Windows SmartScreen Note:** Early builds are unsigned while code signing is being set up. If Windows Defender SmartScreen prompts on first install, click **More info → Run anyway** after verifying the SHA-256 hash against `SHA256SUMS.txt`.

---

## Quick Setup (Under 2 Minutes)

1. **Install Captix Desktop:** Run `Captix_<version>_x64-setup.exe` and launch Captix from the Start Menu or system tray.
2. **Load the Chromium Companion:**
   - Unzip `captix-companion-<version>-chrome.zip`.
   - Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, and click **Load unpacked** → select the unzipped folder.
3. **Pair Once:**
   - In Captix Desktop, open **Settings → Browser Companion → Generate Code**.
   - Click the Captix Companion icon in your browser toolbar and enter the 6-character code.
4. **Capture Anywhere:**
   - Turn on **Record steps & diagnostics** on any testing site in the companion popup.
   - Use global hotkeys from any window:
     - `Alt+Shift+S` — Capture active screen / browser tab
     - `Alt+Shift+R` — Freeze display & snip region
     - `Alt+Shift+E` — Pick a specific web element & DOM selector

---

## Privacy & Security Guarantees

- **Zero third-party cloud:** Captix has no hosted backend. Your screenshots, steps, and diagnostics stay on your machine until you explicitly export them to your own local folder, GitHub repo, Notion workspace, or `.docx` file.
- **No typed input values or HTTP bodies:** The step recorder captures field labels only—never passwords, typed values, request headers, or response payloads.
- **Locked auto-redaction:** Password inputs, credit-card fields, and `[data-qa-redact]` regions open with locked blur overlays that are permanently burned into exported PNG pixels.
- **OS Credential Storage:** GitHub tokens, Notion integration tokens, and the localhost bridge secret are stored exclusively in **Windows Credential Manager**.
- **On-demand updates only:** Captix never phones home in the background. Checking for updates only occurs when you click **Settings → Check for Updates**.
