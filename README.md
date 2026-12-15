# Hisense Dynamic Engine (`v2.1.1`) — Hisense C5 Projector

Real-time **Fade-to-Black (FFTB) laser blackout**, **SDR & HDR10 dynamic laser dimming**, **SDR 5-step hardware dynamic gamma**, **HDR10 EOTF curve control**, and an independent **Hybrid Motorized Iris** system for the **Hisense C5** (`MT5877` / VIDAA Android 14).

- **100% RAM-only real-time operation** — zero flash/SQLite wear during playback; stopping or uninstalling cleanly restores your factory settings.
- **No Shizuku or root required** — runs natively as a standard Android app and automatically restarts after projector reboots.
- **Zero-clutter UI** — every SDR and HDR control maps 1-to-1 to a verified, working hardware lever on the Hisense C5.

---

## Key Features

1. **Instant Fade-to-Black (FFTB) Laser Gate**
   - Hard-cuts the laser completely **OFF (`0` nits)** on true-black frames and wakes with **zero debounce** the millisecond content appears.
   - Runs independently of SDR/HDR dimming and includes a 1.5-second stale-frame failsafe so the laser can never stay stuck off.
2. **Pre-LUT Hardware Frame Analysis (`VSSCapture`)**
   - Evaluates **SDR** frames in **Gamma 2.2** and **HDR10** frames in true **SMPTE ST.2084 PQ nits**, with automatic letterbox and subtitle masking plus 2-frame shot-cut confirmation.
3. **Independent SDR & HDR10 Dynamic Engines**
   - **SDR:** Dynamic laser (`Custom 0..10` or `Stock AI Dyn Black`), 5-step cut-gated hardware Gamma (`2.6 / 2.4 / 2.2 / 2.0 / 1.8`), RAM Contrast + Active Contrast, and static Brightness Trim.
   - **HDR10:** Optical-budget-coupled dynamic laser (prevents mid-scene crushing while preserving deep near-black dimming), `Bright Room` lights-on preset, RAM-only HDR10 EOTF curve (`Standard` / `Bright`), and static Brightness Trim.
   - **Dolby Vision:** Automatically runs laser dimming + FFTB cleanly without fighting Dolby Vision's locked PQ pipeline.
4. **Independent Hybrid Motorized Iris Mode** *(OFF by default)*
   - Supports **Auto SDR/HDR** iris switching (open wider for HDR brightness, stop down for deep SDR blacks) and **Hybrid Dynamic** (shot-cut-masked stop-down on dark cuts / deep fades with optical-invariant laser counter-compensation so highlights stay steady while the black floor drops optically).
5. **On-Screen Quick-Tune Overlay**
   - Open and adjust any setting live over your movie with **`2× Mute`** or **`Hold Menu`** on the remote.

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

# 2. Install Hisense Dynamic Engine v2.1.1
adb -s 192.168.7.227:5555 install -r HisenseDynamicEngine-v2.1.1.apk

# 3. Grant Overlay permission (allows the quick-tune panel over HDMI/apps)
adb -s 192.168.7.227:5555 shell appops set com.hisense.dynamicengine SYSTEM_ALERT_WINDOW allow

# 4. Enable the remote hotkey Accessibility Service
adb -s 192.168.7.227:5555 shell settings put secure enabled_accessibility_services com.hisense.dynamicengine/com.hisense.dynamicengine.RemoteHotkeyService
adb -s 192.168.7.227:5555 shell settings put secure accessibility_enabled 1
```

*(Alternatively, you can sideload `HisenseDynamicEngine-v2.1.1.apk` from a USB drive and grant **Display over other apps** and **Accessibility → Hisense Dynamic Engine Hotkey** in Android Settings.)*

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
| **SDR Laser Mode** | `Custom 0..10`, `Stock AI Dyn Black`, `Off (Keep TV)` | **`Custom 0..10`** runs our scene-adaptive laser engine across Hisense's 11 laser levels. **`Stock AI Dyn Black`** uses Hisense's built-in dynamic black while keeping our FFTB & gamma controls. |
| **SDR Strength** | `Subtle`, `Cinema`, `Deep` | *(Active in `Custom 0..10`)* Controls how aggressively the laser dims on dark scenes. **`Cinema`** balances punch and black depth; **`Deep`** prioritizes deepest shadows. |
| **SDR Dyn Gamma** | `ON` / `OFF` | Cut-gated 5-step hardware gamma ladder (`2.6 → 2.4 → 2.2 → 2.0 → 1.8`). Lifts gamma on dark scenes when the laser dims so shadow detail stays clear while black floor drops. |
| **SDR Contrast/AC** | `Off`, `-3` to `+3` | Coordinates RAM-only Contrast and Active Contrast (`0..3`). Negative values (`-1..-3`) deepen shadows and tighten contrast; positive values (`+1..+3`) lift darker scenes. |
| **SDR Brightness Trim** | `-10` to `+10` | Static near-black offset around your TV's baseline Brightness (press **OK** to reset to `0`). Only writes when you move the slider. |

### 3. HDR Controls *(HDR10 / HLG / Dolby Vision)*
| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **HDR Laser Mode** | `Custom 0..10`, `Stock AI Dyn Black`, `Off (Keep TV)` | Chooses custom scene-adaptive HDR laser dimming (using true ST.2084 PQ analysis + optical-budget floor), Hisense's Stock AI Dynamic Black, or Off. |
| **HDR Strength** | `Subtle`, `Cinema`, `Deep`, `Bright Room` | *(Active in `Custom 0..10`)* **`Subtle`** preserves maximum highlight punch (`44%` active floor); **`Cinema`** (`32%`) and **`Deep`** (`24%`) dim darker scenes deeper; **`Bright Room`** keeps the laser high (`72–100%`) and automatically engages `Bright` EOTF for lights-on viewing. |
| **HDR EOTF Curve** | `Off`, `Standard`, `Bright` | Drives C5's RAM-only HDR10 EOTF preview (`0 = Standard`, `1 = Bright`). Use **`Bright`** for extra HDR punch on larger screens or darker masters without raising the laser floor. *(Automatically shows `Bright (Bright Room)` when Bright Room is active.)* |
| **HDR Brightness Trim** | `-10` to `+10` | Static near-black brightness trim around your HDR picture mode baseline (press **OK** to reset to `0`). |

### 4. Hybrid Iris Mode *(Independent — OFF by default)*
Controls the Hisense C5's real motorized optical iris (`Open f/1.8` to `f/6.0`). Completely separate from FFTB/SDR/HDR controls; turning it `Off` restores your original iris stop.

| Control | Options | What It Does & When to Use It |
| :--- | :--- | :--- |
| **Iris Mode** | `Off`, `Auto SDR/HDR`, `Hybrid Dynamic` | **`Off`**: never moves the iris. **`Auto SDR/HDR`**: automatically switches between your SDR and HDR iris stops. **`Hybrid Dynamic`**: adds shot-cut-masked dark-scene stop-down (only on confirmed dark cuts or `< 0.8%` APL deep fades, never mid-shot) with simultaneous laser counter-compensation so highlights stay steady while the black floor drops optically. |
| **SDR Iris Stop** | `Open (f/1.8)` .. `f/6.0` | Base optical aperture used in SDR (stopping down to `f/3.5–f/4.0` dramatically deepens SDR black floor). |
| **HDR Iris Stop** | `Open (f/1.8)` .. `f/6.0` | Base optical aperture used in HDR / Dolby Vision (opening to `Open`–`f/3.0` maximizes HDR peak nits). |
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

### 5. Control Menu
- **Hotkey:** `2x Mute / Hold Menu` *(default)*, `1x Menu / Info`, `Hold Back (0.75s)`, or `Off`.
- **Top HUD Overlay:** `ON` / `OFF` — compact live telemetry bar at the top of the screen showing APL, laser level, active curve, and FFTB state.

---

## Locked-In `v2.1.1` Default Settings

| Section | Setting | Default Value |
| :--- | :--- | :--- |
| **FFTB** | Blackout / Sensitivity / Fade | `ON` / `Video Black` / `Instant` |
| **SDR** | Laser Mode / Strength | `Custom 0..10` / `Cinema` |
| **SDR** | Dyn Gamma / Contrast-AC / Brightness Trim | `ON` / `-3 (Darkest)` / `-3` |
| **HDR** | Laser Mode / Strength | `Custom 0..10` / `Subtle` |
| **HDR** | EOTF Curve / Brightness Trim | `Bright` / `-5` |
| **Hybrid Iris** | Mode / SDR Stop / HDR Stop / Dark Assist | `Off` / `f/4.0` / `f/3.0` / `+2 Stops` |
| **Control** | Hotkey / Top HUD | `2x Mute / Hold Menu` / `OFF` |

---

## Uninstalling (100% Factory Restore)

```powershell
adb -s 192.168.7.227:5555 uninstall com.hisense.dynamicengine
```
Uninstalling stops the service cleanly and leaves no persistent flash/NVRAM overrides behind.
