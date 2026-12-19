# Hisense Dynamic Engine (`v2.9.0`) — Hisense C5 Projector

Real-time **Fade-to-Black (FFTB) laser blackout**, **SDR & HDR10 dynamic laser dimming**, **SDR 5-step hardware dynamic gamma**, **star-safe HDR10 Dynamic EOTF + Active Contrast curves**, and an independent **Hybrid Motorized Iris** system for the **Hisense C5** (`MT5877` / VIDAA Android 14).

- **100% RAM-only real-time operation** — zero flash/SQLite wear during playback; stopping or uninstalling cleanly restores your factory laser, curve, brightness, and iris baselines.
- **No Shizuku or root required** — runs natively as a standard Android app and automatically restarts after projector reboots (including FFTB-only and Iris-only modes).
- **Zero-clutter UI** — every SDR and HDR control maps 1-to-1 to a verified, working hardware lever on the Hisense C5.

---

## What's New (`v2.9.0`)

- **31-Level Fine Laser Dimming (`FineLaser`):** Smooth dimming on manual iris stops (`f/2.0`–`f/4.5`) via the firmware's `CLO`/`OLP` current table, with `47 °C` thermal hand-back (`44 °C` resume), read-back verification, and crash recovery. Toggleable directly in the TV app, Quick-Tune Overlay, and Web Remote (**ON** by default).
- **SDR & HDR Pop (`Off` / `Low` / `Medium` / `High`):** Keeps highlights bright (`85%` / `92%` / `97%` laser) while deepening gamma/contrast on dark high-contrast scenes (city nights/neon), automatically sparing murky shadow-detail scenes and starfields (**Medium** by default).
- **Scene-Aware Gamma (`SceneGamma`) & Dissolve Detection (`DissolveDetector`):** Eliminates mid-shot gamma/Active Contrast pulsing — curve changes happen strictly on confirmed hard cuts, completed dissolves/fades, or black frames (plus instant one-way starfield protection, including in Static HDR curve modes).
- **Conformed Web Remote (`http://<PROJECTOR_IP>:8787`) & Overlay PIN:**
  - **Live Luma Waveform + Histogram Toggle:** 64×32 phosphor luma waveform density + Peak-RGB trace alongside the 64-bin histogram, `APL` / `P99.5` lines, and a 15-second scrubbable timeline with shot-cut and FFTB/bypass markers + `Record WebM`.
  - **3-Tab Layout (`HDR10` / `SDR` / `Global` + `Auto-Follow`):** Automatically follows the live projector signal or lets you edit the inactive profile with a clear status banner.
  - **Instant RAM-Only `A/B Bypass`:** One-tap bypass restores curves, laser, and motorized iris baseline while keeping live scope capture active.
  - **Named Picture Presets & PIN-Free JSON Backup/Restore:** Up to 12 presets (`My Settings`, `Sports`, `Daytime` starter set) auto-saving `"Unsaved tweaks"` while isolating iris, 31-level fine laser, HUD, and hotkey. Also cyclable from the TV app and Quick-Tune Overlay.
  - **Live HDR10 PQ & SDR Gamma Curve Canvases:** Real-time ST.2084 PQ vs. active C5 EOTF/AC/Brightness curve and SDR Gamma 2.2 vs. active hardware Gamma/AC/Brightness curve.
  - **Smooth Brightness Trim Sliders & Global Controls:** `-10..+10` sliders (tap value to reset to `0`), `0% / 8% / 14% / 20%` Subtitle Mask buttons, Dimming Floor (`10..350`), and live 31-Level Fine Laser status/toggle.
  - **Quick-Tune Overlay URL & PIN:** Displayed right under **Control Menu ▸** below **31-Lvl Fine Laser**.
- **Dimmer-by-Default Laser Curve (`JointLaserCurveEngine`, `versionCode=38`):** Decoupled curve math from the manual-iris `FineLaser` hardware floor (eliminating upward compression of dark/dim scenes) and reshaped `Subtle` / `Cinema` / `Deep` (`0.34 / 0.22 / 0.14` HDR budget floors) so the laser stays dimmer unless genuine brightness is called for while remaining strictly monotonic (`Deep <= Cinema <= Subtle`).
- **LAN IP Detection Fix (`WebControlServer`):** Prioritizes `eth*` / `wlan*` over Wi-Fi Direct (`p2p0` / `192.168.49.*`), VPN, and virtual interfaces so the Quick-Tune Overlay and main app display the real projector LAN IP.
- **Hardware Bridge Hardening:** Retryable fine-DAC probe (12 attempts), strict iris reads, saved-backlight restoration, and fixed `OLP`/`CLO` matching in `hooktest levels`.

---

## Key Features

1. **Instant Fade-to-Black (FFTB) Laser Gate**
   - Hard-cuts the laser completely **OFF (`0` nits)** on true-black frames and wakes with **zero debounce** the millisecond content appears.
   - Runs independently of SDR/HDR dimming and includes a 1.5-second stale-frame failsafe so the laser can never stay stuck off.
2. **Pre-LUT Hardware Frame Analysis (`VSSCapture`)**
   - Evaluates **SDR** frames in **Gamma 2.2** and **HDR10** frames in true **SMPTE ST.2084 PQ nits**, with automatic letterbox and subtitle masking, top HUD & Quick-Tune Sidebar exclusion (so opening menus never inflates APL/P99.5 or triggers false cuts), and 2-frame shot-cut confirmation.
3. **Independent SDR & HDR10 Dynamic Engines**
   - **SDR:** Dynamic laser (`Custom 0..10` or `Stock AI Dyn Black`), 5-step cut-gated hardware Gamma (`2.6 / 2.4 / 2.2 / 2.0 / 1.8`), RAM Contrast + Active Contrast, and static Brightness Trim.
   - **HDR10:** Defaults to **`Stock AI Dyn Black`** so TI `DLPC8445` hardware dynamic black dimming works seamlessly even when a motorized iris stop (`f/2.5`, `f/2.0`, etc.) is engaged, paired with **5 eye-verified HDR EOTF Curve modes** (`Off`, `Standard`, `Bright`, `Dynamic Bright (3-Step)`, and `Dynamic Full (6-Stage)`). Dynamic Full crosses `EOTF 0 ↔ 1` **strictly on confirmed hard shot cuts** (`5 s` cooldown) while bridging mid-shot with star-safe `ActiveContrast (0..2)` plus **Starfield Laser & Zero-Crush Protection** (`AC=0` on true starfields).
   - **Dolby Vision:** Automatically runs laser dimming + FFTB cleanly without fighting Dolby Vision's locked PQ pipeline.
4. **Independent Hybrid Motorized Iris Mode**
   - Defaults to **`Auto SDR/HDR` (`f/2.5` / `f/2.5`)**, and also supports **`Hybrid Dynamic`** (shot-cut-masked stop-down on dark cuts / deep fades with optical-invariant laser counter-compensation so highlights stay steady while the black floor drops optically).
5. **Perceptual Anti-Pump & Chroma Dimming Upgrades (`v2.4.0`)**
   - **Peak-Channel `max(R,G,B)` Chroma Headroom:** Tracks both luma `Y` and peak `max(R,G,B)` 256-bin histograms so saturated red/blue highlights in dark scenes keep laser headroom without clipping.
   - **Weber JND Steady Slew + Variance Anti-Pump:** Caps non-cut log-luminance changes below the Weber Just Noticeable Difference (`0.22/s` down, `0.45/s` up) while dynamically lengthening steady smoothing (`900 ms → 2500 ms`) during flickering firelight/strobes, and leaving confirmed shot cuts crisp.
   - **Shadow-Density (`nearBlackDetailFrac`) Fog Guard:** Preserves low-contrast misty/foggy shadow gradations without lifting crisp blacks.
   - **Travel-Matched Hybrid Iris Laser Ramp:** Smoothstep optical counter-compensation aligned to physical iris travel (`175 ms` per stop).
6. **On-Screen Quick-Tune Overlay**
   - Open and adjust any setting live over your movie with **`2× Mute`** or **`Hold Menu`** on the remote.
7. **PIN-Protected Phone/Tablet Web App & Live Scope (`http://<PROJECTOR_IP>:8787`)**
   - Live 64-bin **Luma `Y` + Peak-RGB `max(R,G,B)`** histogram and **64×32 phosphor Luma Waveform** (`Histogram | Waveform` toggle, `~8 Hz`) with synchronized **Laser Output**, **Dynamic Step**, and **Motorized Iris** HUD burn-in, a **15-second scrubbable timeline** with shot-cut and FFTB/bypass markers, **Pause / Frame Scrubbing**, and client-side **`Record WebM`** clip export.
   - **3-Tab UI (`HDR10` / `SDR` / `Global` + `Auto-Follow`)**, live **HDR10 PQ & SDR Gamma curve canvases**, instant RAM-only **`A/B Bypass`**, **Named Picture Presets** (up to 12) + **PIN-free JSON Backup/Restore**, smooth `-10..+10` Brightness Trim sliders, `0%/8%/14%/20%` Subtitle Mask buttons, Dimming Floor (`10..350`), and 31-Level Fine Laser status/toggle.
   - 6-digit `SecureRandom` PIN login (`MessageDigest.isEqual`, 5-attempt 60 s `429` lockout, `HttpOnly; SameSite=Strict` 24 h cookie) and one-click **Rotate Web PIN** invalidation. The URL and PIN are also shown inside the Quick-Tune Overlay under **Control Menu ▸**.

---

## Installation Instructions

### Step 1: Enable ADB Debugging on Your Hisense C5
1. On the projector, open **Settings → System → About**.
2. Click **Android TV / OS Build** 7 times until *Developer options* is unlocked.
3. Go to **Settings → System → Developer options** and turn **ON** **USB debugging** (and **Network/Wireless debugging** if shown).
4. Find your projector's IP address in **Settings → Network & Internet** (for example, `192.168.7.227`).

### Step 2: Install & Grant Permissions from a PC (One-Time Setup)
Connect from a Windows PC on the same network using [Android Platform-Tools (`adb`)](https://developer.android.com/tools/releases/platform-tools):

```powershell
# 1. Connect to your Hisense C5 (accept the "Allow USB debugging" popup on the projector screen)
adb connect 192.168.7.227:5555

# 2. Install Hisense Dynamic Engine v2.9.0
adb -s 192.168.7.227:5555 install -r HisenseDynamicEngine-v2.9.0.apk

# 3. Grant Overlay permission (allows the quick-tune panel over HDMI/apps)
adb -s 192.168.7.227:5555 shell appops set com.hisense.dynamicengine SYSTEM_ALERT_WINDOW allow

# 4. Enable the remote hotkey Accessibility Service (append cleanly to existing services if needed)
$cur = adb -s 192.168.7.227:5555 shell settings get secure enabled_accessibility_services
$svc = "com.hisense.dynamicengine/com.hisense.dynamicengine.RemoteHotkeyService"
if ($cur -and $cur -ne "null" -and $cur -notmatch [regex]::Escape($svc)) { $svc = "$($cur.Trim()):$svc" }
adb -s 192.168.7.227:5555 shell "settings put secure enabled_accessibility_services '$svc'; settings put secure accessibility_enabled 1"
```

*(Alternatively, you can sideload `HisenseDynamicEngine-v2.9.0.apk` from a USB drive and grant **Display over other apps** and **Accessibility → Hisense Dynamic Engine Hotkey** in Android Settings.)*

### Step 3: Launch Once
Open **Hisense Dynamic Engine** from your projector's Apps list once to start the foreground service. From then on it runs automatically in the background (including after reboots).

---

## Controls & How to Use Them

Press **`2× Mute`** (or **`Hold Menu`**) during playback to open the **Quick-Tune Overlay**, or open the full **Hisense Dynamic Engine** app.

### 1. FFTB Blackout *(Global — works in SDR, HDR10, and Dolby Vision)*
| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **FFTB Blackout** | `ON` / `OFF` | Master switch for complete `0`-nit laser blackout on full-black frames (e.g., fades to black between scenes). |
| **FFTB Sensitivity** | `Strict`, `Balanced`, `Video Black`, `Aggressive` | Controls how dark a frame must be before cutting the laser. **`Video Black`** is ideal for movies (handles slight video noise/letterbox gray without false triggers). |
| **FFTB Fade** | `Instant`, `Fast`, `Cinema`, `Slow` | Speed of laser fade-out/fade-in around black frames. **`Instant`** gives crispest cuts; **`Cinema`** gives a gentle ramp. |

### 2. SDR Controls
| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **SDR Laser Mode** | `Custom 0..10`, `Stock AI Dyn Black`, `Off (Keep TV)` | **`Custom 0..10`** runs our scene-adaptive laser engine across Hisense's 11 laser levels (active when Iris is `Open`; if a closed Iris stop is active, firmware locks manual `0..10` and **`Stock AI Dyn Black`** is recommended). |
| **SDR Strength** | `Subtle`, `Cinema`, `Deep` | *(Active in `Custom 0..10`)* Controls how aggressively the laser dims on dark scenes. Shows `(Iris locks 0..10)` when a closed motorized iris stop overrides `0..10`. |
| **SDR Dyn Gamma** | `ON` / `OFF` | Cut-gated 5-step hardware gamma ladder (`2.6 → 2.4 → 2.2 → 2.0 → 1.8`). Lifts gamma on dark scenes when the laser dims so shadow detail stays clear while black floor drops. |
| **SDR Contrast/AC** | `Off`, `-3` to `+3` | Coordinates RAM-only Contrast and Active Contrast (`0..3`). Negative values (`-1..-3`) deepen shadows and tighten contrast; positive values (`+1..+3`) lift darker scenes. |
| **SDR Brightness Trim** | `-10` to `+10` | Static near-black offset around your TV's baseline Brightness (press **OK** to reset to `0`). Only writes when you move the slider. |

### 3. HDR Controls *(HDR10 / HLG / Dolby Vision)*
| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **HDR Laser Mode** | `Custom 0..10`, `Stock AI Dyn Black`, `Off (Keep TV)` | **`Stock AI Dyn Black`** *(default)* engages Hisense's TI `DLPC8445` hardware dynamic black dimming, which works even with a closed iris stop (`f/2.5`, etc.) alongside FFTB and dynamic HDR curves. **`Custom 0..10`** uses our PQ/budget-floor engine when Iris is `Open`. |
| **HDR Strength** | `Subtle`, `Cinema`, `Deep`, `Bright Room` | Adjusts `Custom 0..10` dimming depth **and** Dynamic HDR Curve sensitivity (`(Curve sens)`). **`Deep`** (`14%` budget floor) gives the richest shadow adaptation; **`Cinema`** (`22%`) balances dark-scene depth and highlight punch; **`Subtle`** (`34%`) preserves brighter midtones; **`Bright Room`** (`72%`) boosts the laser and engages `Bright` EOTF for lights-on viewing. |
| **HDR EOTF Curve** | `Off`, `Standard`, `Bright`, `Dynamic Bright (3-Step)`, `Dynamic Full (6-Stage)` | **`Standard`** (`EOTF=0`) and **`Bright`** (`EOTF=1`) are static. **`Dynamic Bright (3-Step)`** stays on `EOTF=1` and steps through star-safe `ActiveContrast 0..2`. **`Dynamic Full (6-Stage)`** *(default)* spans `{E0, AC0..2} ↔ {E1, AC0..2}` with **`EOTF 0 ↔ 1` locked strictly to hard shot cuts** and automatic Starfield `AC=0` protection. |
| **HDR Brightness Trim** | `-10` to `+10` | Static near-black brightness trim around your HDR picture mode baseline (press **OK** to reset to `0`). |

### 4. Hybrid Iris Mode *(Independent)*
Controls the Hisense C5's real motorized optical iris (`Open f/1.8` to `f/6.0`). Completely separate from FFTB/SDR/HDR controls; turning it `Off` (or stopping the engine) restores your original iris stop.

| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **Iris Mode** | `Off`, `Auto SDR/HDR`, `Hybrid Dynamic` | **`Off`**: never moves the iris. **`Auto SDR/HDR`** *(default)*: automatically sets your chosen SDR and HDR iris stops. **`Hybrid Dynamic`**: adds shot-cut-masked dark-scene stop-down (only on confirmed dark cuts or `< 0.8%` APL deep fades, never mid-shot) with simultaneous laser counter-compensation so highlights stay steady while the black floor drops optically. |
| **SDR Iris Stop** | `Open (f/1.8)` .. `f/6.0` | Base optical aperture used in SDR (default **`f/2.5`**; press **OK** to reset). |
| **HDR Iris Stop** | `Open (f/1.8)` .. `f/6.0` | Base optical aperture used in HDR / Dolby Vision (default **`f/2.5`**; press **OK** to reset). |
| **Dark Scene Assist** | `Off`, `+1 Stop`, `+2 Stops` | *(Active in `Hybrid Dynamic`)* How many extra stops to close the iris on dark cuts / deep fades (capped at `f/6.0`). |

#### Reference: C5 Iris Stop Optical Brightness & Laser Ceiling
| Iris Stop | Max Laser Power | Lens Aperture | Combined Peak Light |
| :--- | :---: | :---: | :---: |
| `Open (f/1.8)` | 100% | 100% | **100%** *(brightest)* |
| `f/2.0` | 91% | 81% | **~74%** |
| `f/2.5` | 71% | 52% | **~37%** |
| `f/3.0` | 59% | 36% | **~21%** |
| `f/3.5` | 46% | 26% | **~12%** |
| `f/4.0` | 43% | 20% | **~9%** |
| `f/5.0` | 38% | 13% | **~5%** |
| `f/6.0` | 38% | 9% | **~3.4%** *(deepest blacks)* |

### 5. Control Menu & Web Remote
- **Presets:** Cycle saved picture presets directly from the TV app or Quick-Tune Overlay root menu, or manage/backup/restore them from the Web Remote.
- **Hotkey:** `2x Mute / Hold Menu` *(default)*, `1x Menu / Info`, `Hold Back (0.75s)`, or `Off`.
- **Top HUD Overlay:** `ON` / `OFF` — compact live telemetry bar at the top of the screen showing APL, laser level, active curve, and FFTB state.
- **31-Lvl Fine Laser:** `ON` / `OFF` *(default `ON`)* — smooth 31-level dimming on manual iris stops (`f/2.0`–`f/4.5`).
- **Web URL & PIN:** Displayed in the Quick-Tune Overlay under **Control Menu ▸** (`Web: <ip>:8787  PIN: <6-digit PIN>`) and on the main TV app screen.
- **Phone/Tablet Web UI:** `ON` / `OFF` *(default `ON`)* — hosts the PIN-locked Live Scope & Remote Web App at `http://<PROJECTOR_IP>:8787` (keeps listening cleanly even when Master Engine is paused).
- **Rotate Web PIN:** Action button — generates a fresh 6-digit `SecureRandom` PIN and immediately invalidates all active browser sessions.

---

## Locked-In `v2.9.0` Default Settings

| Section | Setting | Default Value |
| :--- | :--- | :--- |
| **Engine** | Master Engine / 31-Level Fine Laser | `ON` / `ON` |
| **FFTB** | Blackout / Sensitivity / Fade / Subtitle Mask | `ON` / `Video Black` / `Instant` / `14%` |
| **SDR** | Laser Mode / Strength / Pop | `Custom 0..10` / `Cinema` / `Medium (2)` |
| **SDR** | Dyn Gamma / Contrast-AC / Brightness Trim | `ON` / `-3 (Darkest)` / `-3` |
| **HDR** | Laser Mode / Strength / Pop | `Stock AI Dyn Black` / `Deep` / `Medium (2)` |
| **HDR** | EOTF Curve / Brightness Trim | `Dynamic Full (6-Stage)` / `0` |
| **Hybrid Iris** | Mode / SDR Stop / HDR Stop / Dark Assist | `Auto SDR/HDR` / `f/2.5` / `f/2.5` / `+2 Stops` |
| **Control** | Hotkey / Top HUD / Phone-Tablet Web UI | `2x Mute / Hold Menu` / `OFF` / `ON (port 8787)` |

---

## Uninstalling (100% Factory Restore)

```powershell
adb -s 192.168.7.227:5555 uninstall com.hisense.dynamicengine
```
Uninstalling stops the service cleanly and leaves no persistent flash/NVRAM overrides behind.
