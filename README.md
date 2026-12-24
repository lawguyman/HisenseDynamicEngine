# Hisense Dynamic Engine 2.10.0-apl14 (test version)

Deepens dark scenes, at or below an average picture level (APL) you choose. Brighter scenes keep
the TV's own picture. Based on 2.9.0, which stays unchanged in the `HisenseDynamicEngine` folder.

## The setting

| | Range | Default |
| :--- | :--- | :--- |
| HDR: dims at or below | 1% to 5% APL | 3% |
| SDR: dims at or below | 3% to 10% APL | 7% |

Change them in the TV app or in the Web Remote (**Dark scene enhancements** card).

## Latest improvements

- **`E1 → E0` post-EOTF APL de-compensation:** Because `MON_OUT` captures after HDR EOTF (`E1` lifted mean luma `~1.9×` on paused dark HDR10 scenes), `VssLumaCapture` maps `E1` codes back to `E0` space when computing `linearAplPct` so **Stars / Dim** looks stay rock-solid without feedback oscillation.
- **Safe one-shot `FineLaser` auto-unstick:** If cool (`< 47°C`), on manual iris & manual backlight, and stuck on an unknown reading strictly below `CLO[0]` for 4 polls, runs a single RAM-only `LaserSetTakePictureMode(0→1→0)` node refresh so `FineLaser` recovers automatically (at most once per iris stop; never when hot or in a non-zero mode).
- **Smoother cinema transitions & flash-free HDR10 commit order:** C1 smoothstep S-curve at both APL boundaries, gentler in-shot ramps (`~8.8 s` full dim / `~3.4 s` brighten; `0.73 s` dark→bright cuts), 3-frame median APL filter, `350 ms` direction-reversal hold against flicker/firelight breathing, and ordered commits (leaving `E1 → E0` drops the curve before raising laser; entering `E1` dims laser before raising the curve).
- **Web Remote APL limit buttons:** `1%–5%` HDR and `3%–10%` SDR buttons right below the HDR/SDR switches.

## Switching it on and off

The on-screen overlay and the web app have one switch for HDR and one for SDR. Off gives back the TV's own picture
and full laser power for that signal type. The web app also shows a live histogram, waveform and laser timeline,
which keep running when both switches are off.
Both also have the fade to black (FFTB) controls: on/off, sensitivity, fade time and subtitle mask. The subtitle mask
also sets how much of the bottom of the picture the light measurement ignores.
The overlay also shows the web address and PIN. The limits and all other settings are in the TV app.

APL here is average light, not signal level: 100% is a full white screen in SDR and 1000 nits in HDR, so 2% HDR is
a 20-nit average. Black bars and the subtitle area are left out.

## What happens

Above the limit the laser is at 100% and every picture setting is the TV's own. Below it, the app picks one look
per shot from the share of near-black pixels (code 8 or lower in HDR, 16 in SDR) and whether there are highlights:

| Look | Scene | HDR | SDR |
| :--- | :--- | :--- | :--- |
| Stars | About 93% or more near black, with bright points spread over the screen | 38% laser, Bright HDR curve, Active Contrast High | 45% laser |
| Dim | About 93% or more near black, no stars or large bright area | 46% laser, Bright HDR curve, Active Contrast High | 47% laser, gamma one step brighter |
| Foggy | 45% to 80% near black, with highlights | 60% laser | 85% laser, gamma one step darker |
| None | Any other dark scene | 60% laser | 60% laser |

- These are the lowest laser levels, reached at a fifth of the limit. Between there and the limit the laser rises
  gradually to 100%.
- A black frame turns the laser off (FFTB Blackout on).
- Looks start at a cut, at the end of a dissolve, a quarter of a second to a second after black, or at start-up. They end at the next shot,
  or within about half a second if the shot gets much brighter. Small glints do not end the Dim look.
- A look dropped in the middle of a shot, for example because player controls appeared, is chosen again after
  1.5 seconds of steady picture, at most three times per shot.
- The HDR Stars and Dim looks were chosen by eye at f/2.0. The others are starting points.
- Pop, the older automatic HDR curves, brightness trim and scene-based iris moves are switched off. Their saved 2.9.0 values are kept.
- Gamma, HDR curve and Active Contrast changes are temporary previews; the saved TV settings are not changed.
- While laser dimming is on, the TV's backlight mode has to be manual, so the TV's own AI Dynamic Black does not run.
- At f/3.5 and smaller the hardware cannot dim as far as 60%, or not at all.
- With the iris open, dimming uses the TV's 11 brightness steps, so it is coarser.
- `Iris: Auto SDR/HDR` moves the iris when the signal type changes. Each iris move writes to the TV's flash storage.

## Installing and going back

Same app id, signature and version code as 2.9.0, so either version installs over the other and settings are kept:

```
adb -s <projector-ip>:5555 install -r HisenseDynamicEngine-v2.10.0-apl14.apk
```

Restart the projector afterwards to clear any temporary picture change left by the previous version.

Status: `adb shell dumpsys activity service com.hisense.dynamicengine/.DynamicEngineService` (see the `aplDimmer` line).

Build: `build_apk.ps1` writes the APK into this folder.