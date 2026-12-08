# MiniRepeater — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **MiniRepeater**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works
only from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be careful and conservative, and say honestly what you did not verify.

**This app runs shell commands as root.** A wrong command can break the device it runs on. Section 4
is the condition for working on it.

## 1. The app

- **Name:** MiniRepeater · **version 1.2.5** (`versionCode 18`) · **License:** MIT (`LICENSE`)
- **applicationId:** `com.khereba1.minirepeater` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 28, targetSdk 34, compileSdk 35
- **Languages:** Arabic + English
- **Permissions:** INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, CHANGE_WIFI_STATE,
  ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, ACCESS_BACKGROUND_LOCATION, NEARBY_WIFI_DEVICES,
  FOREGROUND_SERVICE, FOREGROUND_SERVICE_CONNECTED_DEVICE, POST_NOTIFICATIONS, WAKE_LOCK,
  RECEIVE_BOOT_COMPLETED
- **allowBackup:** true

A root-powered Wi-Fi Direct repeater for Android. It creates a 2.4 GHz Wi-Fi Direct group on the
device, then wires the network up by hand with root shell commands: kernel NAT (iptables + `ip rule`)
and a DHCP server (dnsmasq) so a client joins with just a password, no proxy.

Built for rooted LineageOS 19.1 hardware (a Samsung Galaxy Tab A6 SM-T585 in the owner's case) — the
paths to `dnsmasq`, `iptables` and `ip` assume a Lineage-style system. It will not work on an
unrooted phone, and that is expected: the UI says so.

UI: one screen (Material 3, dark premium look, system/dark/light theme, system/Arabic/English
language) with Start/Stop, SSID and password, auto-start on boot, a "Patch PMF" action, a client count
and a live log.

## 2. Stack and versions

Kotlin + **Jetpack Compose Material 3**, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |
| core-ktx | 1.13.1 |
| activity-compose | 1.9.3 |
| lifecycle-runtime-ktx / viewmodel-compose | 2.8.7 |
| kotlinx-coroutines-android | 1.9.0 |
| zxing core | 3.5.3 |

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it — a
smaller or faster APK, a better library, a newer API level. The table above is a starting point, not
a requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

If you remove Compose, be aware that the whole UI is one Compose file, so that is a rewrite, not a
tweak — say so before doing it.

What "professional" means to this owner: a real designed interface, a small APK, fast start, Arabic
and English done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — Application, `AppLog` (file + crash logger), `LocaleHelper` (system/ar/en), `Prefs`.
- `RepeaterState.kt` — `ServiceStatus`, `UiState`, and the `RepeaterState` StateFlow the UI collects.
- `RootRouter.kt` — all the root work: `su -c` helpers, `ip addr`, `ip rule` (pref 90/100), iptables
  NAT/FORWARD rules, starting `/system/bin/dnsmasq` with a generated config, reading the client count
  from the ARP/lease table, and the `pmf=0` patcher for the Wi-Fi Direct config file.
- `RepeaterService.kt` — the persistent foreground service (`connectedDevice`):
  `WifiP2pManager.createGroup` at 2.4 GHz, WakeLock, WifiLock, and an 8-second watchdog that re-checks
  and restores the network if a step disappears.
- `BootReceiver.kt` — optional auto-start on `BOOT_COMPLETED`.
- `MainActivity.kt` — the Compose UI and all the interaction: Start/Stop, SSID/password fields,
  auto-start switch, Patch PMF, live log, language and theme.
- Resources: `values/strings.xml`, `values-ar/strings.xml`, `values/themes.xml`, `values/colors.xml`,
  `values-night/colors.xml`, `xml/locales_config.xml`, launcher drawables.

## 4. Invariants — do not break these

1. **Root commands are built from fixed strings.** Never interpolate the SSID or password into a shell
   command without quoting/validating it, and never pass user text to `sh -c` unquoted. The existing
   code writes the dnsmasq config as a file for this reason; keep it that way.
2. **Never run a destructive command.** No `iptables -F` on the whole table, no flushing chains the
   app did not create, no `ip rule` delete of rules it did not add, no touching `/system` beyond the
   documented `pmf=0` patch, no reboot, no `rm` outside the app's own files. Cleanup must remove only
   what the app added, by its own markers/prefs.
3. **The watchdog must stay idempotent.** It runs every 8 seconds; adding a rule twice or starting a
   second dnsmasq is a bug on a real device.
4. **Stop means stop.** Stop must tear down the group, the rules and dnsmasq, and release the
   WakeLock/WifiLock. A leaked lock drains the tablet's battery.
5. **Do not add permissions** the repeater does not need. Location permissions are there because
   Wi-Fi Direct requires them; `NEARBY_WIFI_DEVICES` is declared `neverForLocation` on purpose.
6. **Signing key only from GitHub Secrets.** Never the public AOSP test key, never a committed
   keystore, and never ask the owner for the keystore or its password.
7. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails the
   build.
8. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`; a missing
   translation fails the release build.
9. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.
10. The app must keep starting and showing a clear message when `su` is missing or denied, instead of
    crashing.

## 5. How it works (read before touching `RootRouter.kt` or the service)

- Start: request the runtime permissions → `createGroup` (2.4 GHz) → once the group exists, read the
  group's interface (`p2p-wlan0-x` or similar) → enable IP forwarding → add the NAT rule for the
  group's subnet → add the `ip rule` entries (pref 90/100) → start dnsmasq with the generated config
  → set the status to running and start the watchdog.
- The password and SSID are stored in `Prefs`; the dnsmasq config is generated from them on every
  start, never cached as a stale file.
- PMF patch: some Lineage builds negotiate management-frame protection, and clients then fail to
  join. The patch edits the Wi-Fi Direct config so `pmf=0`. It is a manual button because it writes
  outside the app's own storage; it must stay manual.
- Client count comes from the DHCP lease / neighbour table, not from a broadcast.
- The UI reads state from `RepeaterState`; the service is the only writer. Do not let the activity
  run root commands directly.

## 6. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- Steps: JDK 17, Android SDK 35 + build-tools 35.0.0, then Gradle 8.10.2 (installed by the workflow —
  there is **no** `gradlew` in this repo, do not add one).
- Signing: keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. When the secrets
  are missing the build falls back to the debug key so it never fails — do not remove that fallback.
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/MiniRepeater/releases/tag/latest` (file `MiniRepeater.apk`), replaced on every
  successful build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 7. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic mixed
   with English technical terms; reply the same way.
2. **One zip named `minirepeater-fix1.zip`, `minirepeater-fix2.zip`, …** (app name + `fix` + number,
   never a bare `fix1.zip`). It contains **only the changed and new files, complete** — never
   snippets, never diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/khereba1/app/RootRouter.kt`. If you cannot produce a zip, give each file in
   full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/minirepeater && unzip -o "$(ls -t ~/storage/downloads/minirepeater-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the rooted device.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines.

## 8. How to test it (the owner has no computer, only the rooted tablet)

After the push, wait for the Actions run, install `MiniRepeater.apk` from the `latest` release over the
old one, then: grant root when asked; press Start and confirm the log shows the group created, the
rules added and dnsmasq started; join the network from a second phone with the password and load a web
page; check the client count shows 1; press Stop and confirm the rules are gone (the log should show
the cleanup) and the tablet's battery is not draining. If the log shows a command failing, the exact
command and its output are in `filesDir/app.log` and on the live log panel — ask for those lines.

## 9. Current state

- Version 1.2.5 (`versionCode 18`) is the newest work: adds MIT `LICENSE` and integrates an upstream `wlan0` auto-reconnect watchdog inside `RepeaterService`'s 30s loop (triggers `WifiManager.startScan/reconnect` + `iw dev wlan0 scan trigger` on drop, escalates to `svc wifi disable/enable` after 90s to clear Android's SSID blocklist, and refreshes NAT routing on reconnect). The root command set is tuned to LineageOS 19.1 on the owner's
  tablet; on another device the interface name and the dnsmasq path may differ. Keep those two as
  named constants so they are easy to change, and log them on start.
- `com.google.zxing:core` is in the dependencies but the app has no QR feature today. If you add one
  (for example sharing the SSID/password as a QR code), use it; otherwise leave the dependency alone.
- Nothing in this app has been verified on a second device. Treat the owner's reports from the tablet
  as the only test evidence there is.
