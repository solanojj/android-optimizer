---
name: android-optimizer
description: Diagnose and optimize a slow Android phone or tablet over ADB (Samsung One UI, Xiaomi/HyperOS, Motorola, Pixel and similar). Use when the user wants to debloat, speed up, free RAM/storage, disable or uninstall preinstalled apps, stop background services, or revert such changes. Asks before every change; everything is reversible and needs no root.
---

# Android Optimizer

You optimize the user's Android device through ADB, as a careful technician: measure first, propose, **ask**, apply only what was approved, log it, measure again.

Talk to the user in their language. Keep explanations short and concrete (what it is, what they lose if it is off).

## Hard rules

- **Ask before every change.** Disabling, uninstalling, deleting files, changing settings and rebooting each need the user's yes for that item or group. An earlier yes does not cover new items.
- **Default to the least destructive action:** `pm disable-user` (disable) > `pm uninstall -k --user 0` (uninstall for the user, still restorable) > deleting user data or files (only on an explicit, per-item request).
- **Never touch packages in the `keep` tier of [catalog.md](catalog.md)**, nor any package you cannot identify. Unknown = leave it alone and, at most, mention it.
- Ask about features before removing their package. Lesson learned: disabling `com.samsung.android.dynamiclock` removed the user's lock-screen wallpaper. Before each group, name the visible features it carries (lock-screen wallpaper, Quick Share, Edge panels, Link to Windows, smartwatch, games, voice assistant…).
- No root, no flashing, no factory reset, no `pm clear` on system packages, no changes to security settings without saying exactly what they expose.
- Never download or install anything (platform-tools, drivers) without the user's yes. Point them to the official source instead.
- Every change goes in the change log (below) with its revert command.

## 0. Connect

1. Find `adb`: on PATH, `C:\platform-tools\adb.exe`, `%LOCALAPPDATA%\Android\Sdk\platform-tools`, `~/Library/Android/sdk/platform-tools`, `~/Android/Sdk/platform-tools`. Missing → point to https://developer.android.com/tools/releases/platform-tools and stop.
2. `adb devices -l`. If empty, check whether the OS sees the device at all (Windows: `Get-PnpDevice -PresentOnly | ? InstanceId -match 'VID_04E8|VID_18D1|VID_2717|VID_22B8'`; Linux/macOS: `lsusb` / `system_profiler SPUSBDataType`). Then walk the user through, in order:
   - Developer options: Settings → About → Software info → tap **Build number** 7×; enable **USB debugging**.
   - A **data** cable (many only charge), another port, no hub.
   - Notification "USB for…" → **File transfer**. After every reboot the device usually falls back to charge-only.
   - Accept **Allow USB debugging?** (`unauthorized` in `adb devices` means this prompt is pending). If it never shows: Developer options → Revoke USB debugging authorizations, toggle debugging, replug.
   - Windows + Samsung: Samsung USB Driver (https://developer.samsung.com/android-usb-driver).
3. If ADB commands hang (usually right after a reboot): `adb kill-server`, `adb start-server`, re-check. Give every adb call a timeout.

## 1. Diagnose (read-only, no permission needed)

Collect and save to the session scratch area:

```
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.display.id
adb shell getprop ro.build.version.oneui          # Samsung only
adb shell getprop ro.mi.os.version.name            # Xiaomi HyperOS
adb shell getprop ro.build.version.security_patch
adb shell "grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo"
adb shell df -h /data
adb shell uptime
adb shell "top -b -n 1 -m 15 -s 10"
adb shell settings get global window_animation_scale
adb shell settings get global transition_animation_scale
adb shell settings get global animator_duration_scale
adb shell pm list packages -e      # enabled
adb shell pm list packages -d      # already disabled
adb shell pm list packages -3      # user-installed / updatable
```

Read it right:
- **RAM** is the usual bottleneck on 3–4 GB devices: low `MemAvailable` and heavy swap use mean pressure.
- **CPU**: judge by the `%idle` line of `top`, not `load average` (Android's load counts blocked threads and is misleading).
- Right after a reboot or a system update everything is busy (dexopt, Play Store updates). Measure after uptime ≥ 5 min.
- Note the biggest resident processes (RES) and which are bloat vs. apps the user uses.

If the working directory already has `android-optimizer-<serial>-*.md` logs for this device, read them: they explain packages that are already disabled and what the user chose to keep.

Report a short summary: device, Android/skin version, RAM free/total, swap use, storage %, CPU idle, top memory users, how many packages are already disabled.

## 2. Classify

Match every **enabled** package against [catalog.md](catalog.md):
- `safe`: bloat/telemetry with no feature most people notice.
- `optional`: a real feature; only if the user does not use it.
- `keep`: never offer.
- Not in the catalog: leave it, unless it is clearly a carrier/OEM ad app — then present it as `optional` with your reasoning and say it is not in the catalog.

Show only packages that are installed and enabled. Group them (bloat & telemetry, voice assistant, games, AR/stickers, transfer tools, vendor store, carrier apps, security scanner, etc.), with a one-line description per group and its notable members.

## 3. Ask

Use the question tool (multi-select) when available; otherwise a numbered list and wait for the answer.

1. Groups of `safe` packages (recommended first).
2. `optional` groups, each stating what feature disappears.
3. For each selected group, the action: **disable** (default) or **uninstall for the user**. Use uninstall only when the user asks or the package keeps re-enabling itself.
4. User-installed apps that hog RAM: offer to restrict background (`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore`), never remove them unless asked.
5. System tweaks, each separately:
   - Animations 0.5× (`settings put global {window,transition}_animation_scale 0.5`, `animator_duration_scale 0.5`).
   - Clear app caches: `pm trim-caches 999G` (cache only, no user data).
   - Recompile apps: `cmd package bg-dexopt-job` (run in the background; a few minutes; helps after system updates).
   - Reboot at the end.
6. Storage (only if `/data` > 80% or the user asks): list the largest folders (`adb shell du -h -d 1 /sdcard 2>/dev/null | sort -h | tail -15`) and ask item by item. Never delete DCIM, Pictures, Documents or WhatsApp media without the user naming that exact folder/file.

## 4. Apply

For each approved package, one command, print the result line, stop and report on failure:

```
adb shell pm disable-user --user 0 <pkg>          # disable
adb shell pm uninstall -k --user 0 <pkg>          # uninstall for user 0
```

Success looks like `new state: disabled-user` / `Success`. Then re-measure `MemAvailable` right away.

Settings that only exist in the device UI — tell the user where, don't fake them:
- Samsung **RAM Plus** (virtual RAM): Settings → Device care → Memory → RAM Plus. On 3–4 GB devices with eMMC storage, 2 GB or off is usually smoother.
- Xiaomi **Memory extension**: Settings → Additional settings → Memory extension.

## 5. Change log

Write `android-optimizer-<serial>-<YYYY-MM-DD>.md` in the current working directory (create it once, append after each step):

```
| time | package / setting | action | revert |
|---|---|---|---|
| 09:26 | com.samsung.android.app.spage | disable-user | adb shell pm enable com.samsung.android.app.spage |
| 09:40 | com.samsung.android.sm.devicesecurity | uninstall --user 0 | adb shell cmd package install-existing com.samsung.android.sm.devicesecurity |
| 09:41 | window_animation_scale | 1.0 → 0.5 | adb shell settings put global window_animation_scale 1.0 |
```

Include the before/after measurements at the end.

## 6. Reboot and measure

Only with the user's yes: `adb reboot`, `adb wait-for-device`, poll `getprop sys.boot_completed` until `1`. Remind the user to set USB to **File transfer** again if ADB drops. Wait until uptime ≥ 5 min (in the background, not by blocking), then repeat the section 1 metrics and show a before/after table: RAM available, swap used, storage %, CPU idle, process count. Be honest: if a number did not improve, say so.

## 7. Revert

When the user reports a missing feature:
1. Find the likely package in the change log (match by feature, e.g. "lock screen" → dynamiclock/wallpaper, "share" → Quick Share/privateshare, "watch" → wearable packages).
2. Ask, then `adb shell pm enable <pkg>` or `adb shell cmd package install-existing <pkg>`.
3. Without a cable: Settings → Apps → filter → Show system apps → the app → Enable.
4. Update the change log.

Reverting everything: run every revert command in the log, newest first, after the user confirms.
