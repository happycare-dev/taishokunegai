# 退職願（iPad / FileMaker Go）

## Main goal

Print a correctly formatted **縦書き退職願** from FileMaker Go on iPad.

- **PC (FileMaker Pro):** keep the existing layout `P｜退職願` (Sideways / 縦書き).
- **iPad (FileMaker Go):** FileMaker Go does **not** support Sideways, so show the letter in a Web Viewer using HTML (`writing-mode: vertical-rl`), then open the **native iOS print sheet** so the user can choose **Print** or **Save as PDF**.

After Print or Cancel, close the floating window and return focus to **退職日まで**.

---

## Architecture

```
「退職願を印刷」
        │
        ▼
   P｜退職願
        │
   isiOS?
   ├─ No  → layout P｜退職願 → Print Setup / printer (unchanged)
   └─ Yes → layout P｜退職願｜iPad
              │
              ├─ P｜退職願｜URL構築 → HTTPS URL with employee data
              ├─ Set Web Viewer wvTaishoku
              └─ Pause/Resume Script [ Indefinitely ]
                    │
                    ├─ [印刷]   → P｜退職願｜iOS → printLetter() → iOS print sheet
                    └─ [キャンセル] → resume parent → Close Window → Go to Object「退職日まで」
```

**HTML URL (GitHub Pages):**  
https://happycare-dev.github.io/taishokunegai/taishoku-negai.html

---

## Which way to go (recommended)

| Topic | Decision | Why |
|-------|----------|-----|
| Vertical text on iPad | **HTML Web Viewer** | Go cannot use Sideways |
| Print / Save PDF | **`window.print()` via Perform JavaScript** | Opens native iOS print sheet |
| Do **not** use `Open URL` | Avoid | Opens Go’s mini-browser (Open in Safari / Done) — **not** print preview |
| Do **not** put a Print button inside the HTML | Layout buttons only | Matches `PrintLayout.png` UI |
| Keep parent script paused while printing | **印刷** button option = **Pause** | Closing the window too early kills the Web Viewer before print sheet appears |
| Close / cancel | Resume parent `P｜退職願` | Runs `Close Window` then `Go to Object [ "退職日まで" ]` |

---

## FileMaker setup checklist

### Scripts

| Script | Role |
|--------|------|
| `P｜退職願` | Entry: branch PC / iPad, load Web Viewer, Pause, then Close + Go to Object |
| `P｜退職願｜URL構築` | Build `https://…/taishoku-negai.html?data=<base64 JSON>` |
| `P｜退職願｜iOS` | `Go to Object [ wvTaishoku ]` + `Perform JavaScript … printLetter` |

### Layout `P｜退職願｜iPad`

| Button | Setup |
|--------|--------|
| **印刷** | Perform Script → `P｜退職願｜iOS` · options ▶ **現在のスクリプトを一時停止のまま (Pause)** |
| **キャンセル** | **Method A (recommended):** Single Step → **スクリプト一時停止/続行** (shows as Resume/続行 in button dialog) |

**キャンセル Method B (if Single Step is unclear):**  
Perform Script → empty `P｜退職願｜iOS｜閉じる` · options ▶ **現在のスクリプトを再開 (Resume)**.

> There is **no** top-level button action named “Resume”. Resume is either a **Single Step** (`スクリプト一時停止/続行`) or a **hidden option** under Perform Script (▶).

### HTML (`taishoku-negai.html`)

- Letter only in the Web Viewer (no in-page print bar).
- Global `printLetter()` for FileMaker: clears screen scale, then `window.print()`.

### iOS print sheet tip

Turn **Headers and Footers OFF**, paper **A4 portrait**, scale **100%**.

---

## Paths that were tried and rejected

| Approach | Result |
|----------|--------|
| `Open URL` + external browser | FileMaker Go mini-browser (`IMG_0434.PNG`) — not print preview |
| Auto `window.print()` on load (`print=1`) | Blocked / ignored on iOS without a user gesture |
| In-HTML **印刷** button | Works in Safari, but not the layout UX we want |
| Resume on **印刷** button | Parent closes window immediately → print sheet never appears |

---

## Repo files

| Path | Purpose |
|------|---------|
| `taishoku-negai.html` | Letter UI + `printLetter` |
| `FileMakerScripts/P｜退職願.txt` | Parent script export |
| `FileMakerScripts/P｜退職願｜URL構築.txt` | URL builder |
| `FileMakerScripts/P｜退職願｜iOS.txt` | Print button script |
| `FileMakerScripts/P｜退職願｜iPad｜キャンセルボタン.txt` | Cancel button setup notes (not a runnable script) |
| `FileMakerScripts/P｜退職願｜iOS｜閉じる.txt` | Optional empty script for Cancel Method B |
| `PrintLayout.png` | Target layout UI |
| `IMG_0434.PNG` | Example of wrong Open URL result |

---

## Deploy

After editing HTML:

```bash
git add taishoku-negai.html
git commit -m "…"
git push origin main
```

GitHub Pages may take a few minutes to update.
