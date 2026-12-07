# AGENTS.md — karoo-igpsport

Working notes for anyone (human or agent) touching this repo. Keep it current: when something here
is confirmed or disproven on hardware, update the table and the date.

## What this is

A Hammerhead Karoo (Karoo 3 first, Karoo 2 best effort) extension that drives iGPSPORT BLE bike
lights the way the Karoo drives native ANT+ lights, and then goes further: ride-state automation,
ambient light, battery/ETA-aware brightness, custom-mode editing, data fields and a Ki2-style overlay.

Owner: Joen (`tolgraven`). Owner preference: post a plan before big design decisions, then report
progress.

## Base: fork of tiagodias00/igpsport-karoo

Decided 2026-12-07 (Joen owns a **VS1200S**, the exact model upstream was built and tested on): this repo
merges the full history of https://github.com/tiagodias00/igpsport-karoo (MIT). Upstream is the `upstream`
remote; pull fixes with `git fetch upstream && git merge upstream/main`. Package is still
`com.tiagodias.igpsportkaroo` — rename only together with a deliberate applicationId change (it breaks
update-in-place on the Karoo).

Local toolchain on airie: `JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home`,
Android cmdline-tools via Homebrew cask (`sdkmanager` on PATH). `./gradlew :protocol:test` passes (79 tests).

## Stack

- Kotlin, single Android app module + a pure-JVM `protocol` module (unit-testable without Android).
- `io.hammerhead:karoo-ext` **1.1.10** (latest as of 2026-11-30). Docs:
  https://hammerheadnav.github.io/karoo-ext/ — source: https://github.com/hammerheadnav/karoo-ext
- Jetpack Compose for the app UI, DataStore + kotlinx.serialization for settings.
- Raw `android.bluetooth` GATT for the light link (proven by both existing Karoo iGPSPORT apps).
- Build locally on airie: JDK is present (`openjdk 27`; Gradle/AGP may need a 17/21 toolchain),
  `adb` at `/opt/homebrew/bin/adb`. **No Android SDK installed** (checked 2026-12-07); install
  cmdline-tools + a JDK 17/21 toolchain before the first build.

## iGPSPORT light protocol — what is known

Not ANT+. Every iGPSPORT VS/TL light speaks protobuf over a Nordic UART (NUS) BLE link. Sources
(all MIT): cparfait / LilianSOLER `Bike-Light-Control` (VS1800S, HCI-verified, French write-up in
`docs/protocole-vs1800s.md`), `tiagodias00/igpsport-karoo` (VS1200S, tested Kotlin protocol module),
`szaffarano/karoofirefly` (VS800 dialect, hardware-confirmed), `JaJaJim/LightONKaroo` (fork of the
above two, VS1800S tested).

### Transport

| Item | Value |
|---|---|
| Advertised marker (scan on this or name prefix `VS`/`TL`) | `a238c112-8136-52a9-364b-d61ac015024e` |
| NUS service | `6e400001-b5a3-f393-e0a9-e50e24dcca9e` (VS1800S does **not** advertise it; only visible after connect) |
| Write (central → light) | `6e400002-…9e`, write / write-no-response |
| Notify (light → central) | `6e400003-…9e`, enable CCCD `0x2902` = `01 00` |
| Standard battery | `0x180F` / `0x2A19`, read + notify (simplest battery path) |
| Device info | `0x180A`, `0x2A26` firmware revision |
| MTU | 247 negotiated, but write/notify in **20-byte chunks** |
| Pairing | none (no SMP bonding). One central at a time: the phone app must be disconnected. |

### Frame

20-byte header + protobuf payload:

```
0  type      01 data | 02 ack | 03 state (spontaneous, value lives in header)
1  service   106 (0x6A) light on VS1800S/VS1200S; 105 (0x69) on VS800; 107 aux battery on VS1200S
2  sub       sub-service
3  FF
4  op        1 write, 2 read/notify
5-6 FF FF
7  00        (mode value in type-03 frames)
8  payload length (0xFF in type-03 frames — do NOT treat as length)
9  CRC-8/MAXIM of payload
10 01
11-18 FF…   (type-03 sub 5: remaining minutes, LE, bytes 11..14; all FF = output off by auto-light)
19 CRC-8/MAXIM of bytes 0..18
```

CRC-8/MAXIM = Dallas/1-Wire: poly 0x31 reflected (0x8C), init 0, no final XOR.

### Two dialects (abstract behind one interface)

| | "106" dialect (VS1800S, VS1200S, probably VS500/TL) | "105" dialect (VS800) |
|---|---|---|
| Light service | 106 | 105 |
| Payload envelope | `1 service, 2 op, 3 sub`, then a typed field per sub (13 curMode, 15 batPct…) | `1 service, 2 op, 3 sub, 5 { … }` |
| Set mode | sub 2, field 13 `{1: mode}` | sub 7, field 5 `{2: mode}` |
| Supported modes | sub 1, field 6 repeated `{1 mode, 2 type, 3 enabled, 4 editable}` | sub 6, field 5 `{repeated 1}` |
| State frame | sub 2 → mode in byte 7; sub 5 → minutes | sub 7 → mode byte 7, minutes LE 11..13, battery byte 15 |
| Custom modes / smart config | sub 3 / sub 4 (well understood) | unknown |

Pick the dialect from the advertised name, then confirm by which service answers.

### "106" sub-services

0 light cfg · 1 modes supported · 2 current mode · 3 custom mode · 4 smart config · 5 remaining
time (min) · 6 battery % (`batPct` is field **13** inside its message) · 7 mode enable/disable ·
8 per-channel config · 9 ride config.

Ops in payload: 1 GET, 2 NTC (notify), 3 ENABLE/apply, 4 DISABLE. (Header op byte uses 1 write / 2
read — the two numbering schemes differ; follow `tiagodias00` `IgpsProtocol.kt`, which is verified.)

### Modes (`BLE_LIGHT_MODE`)

0 OFF · 1/2/3 high/mid/low steady · 4/5 flash high/low · 6 gradient/pulse · 7/8/9 high-beam
H/M/L · 10/11/12 low-beam H/M/L · 16 super-high/boost · 17 SOS · 64–75 custom 1–12 (lights
expose 3). The light reports which it supports and which are enabled; flash and custom modes ship
**disabled** and must be enabled (sub 7) before they can be selected.

### Custom modes (sub 3)

Per slot: subtype STEADY 0 / FLASH 1 / BREATH 2; per-LED-channel brightness (`lightNum` 0 high
beam, 1 low beam, 2 main) 0–100 %; flash cycle 1–4 s; on-ratio 10–50 %. Stored on the light, shows
up in the phone app. The light validates nothing; clamp to the app's ranges.

### Smart config (sub 4) — the phone app's "smart functions"

Status 0 off / 1 on / 2 follow (light defers to a connected bike computer).
3 AUTO_LIGHT (ambient, may switch beam off in sunlight) · 4 AUTO_SLEEP (after N s still) ·
5 SYNC_OFF (off with bike computer) · 9 LUMEN_VARY (speed-based brightness) · 11 HL_BEAM ·
13 AUTO_LOW (dim when stationary, has `timeOut`) · 15 AUTO_LOWBAT · 16 INTELL_SAVING ·
1 RIDE_SYNC · 8 AUTO_START · 2 BRAKE_LIGHT (tail) · 7 RADAR · 21 RADAR_WARN.
SYNC_OFF and LUMEN_VARY only do something with iGPSPORT's own head units (an older
`PeripheralLight` / `PLS_*` protocol, "FOLLOW" config). Emulating that head-unit side is an open
research item.

### Behaviour gotchas (hardware-observed)

- **OFF from BLE = beam off, radio on.** The light stays connectable; only its button truly powers
  it down. Standby drain is tiny (<1 % / 2 h, per igpsport-karoo).
- The light reports its **remembered** mode even when off by button (no on/off flag). Track what
  we commanded instead of trusting the report.
- While connected, AUTO_SLEEP can make it look dead; pause AUTO_SLEEP while the Karoo holds it off
  and restore it after (igpsport-karoo's `SleepPause`).
- Built-in low-battery protection dims the light under 20 %. Remaining-time readings jump when
  that kicks in.
- Remaining time per mode (VS1800S, fw 1.08): LB low 295 min, HB low 140, HB mid 110, HB high 80.

## Karoo side — what the SDK gives us (karoo-ext 1.1.10)

- `KarooExtension` service + `extension_info.xml`: data types, bonus actions, **scan/connect
  devices** (lets the light appear in Karoo Sensors → Add sensor → Extensions, like Ki2).
- `RideState`: `Idle`, `Recording`, `Paused(auto: Boolean)` — distinguishes auto-pause.
- Data streams: `SPEED`, `TIME_TO_DESTINATION`, `TIME_OF_ARRIVAL`, `DISTANCE_TO_DESTINATION`,
  `TIME_TO_SUNSET`/`SUNRISE`/`CIVIL_DUSK`/`DAWN`, `RADAR`, `ELAPSED_TIME`.
- Effects: `InRideAlert`, `SystemNotification`, `PlayBeepPattern`, `PerformHardwareAction`.
- `BonusAction`: map to Karoo hardware buttons / AXS / Ki2 Di2 buttons.
- Graphical data fields via Glance `RemoteViews` (`DataTypeImpl.startView`).
- **No light API.** Native light auto-control goes through an undocumented internal
  `SensorService` AIDL (ANT+ only) that breaks with firmware updates (karoofirefly/LightONKaroo
  fight this). We do NOT rely on it; our own engine replaces it.
- **Ambient light:** not in karoo-ext. Karoo 3 exposes Android `Sensor.TYPE_LIGHT` (lux) via
  `SensorManager` — used by karoofirefly. Smooth (≈10 s window) + hysteresis.
- **Overlay:** Ki2 uses `SYSTEM_ALERT_WINDOW` + a foreground service to draw over the ride screen.
  Same approach for the battery bar.

## Prior art and how we relate to it

| Project | What it does | Use to us |
|---|---|---|
| tiagodias00/igpsport-karoo | VS1200S-only Karoo ext; field, custom-mode editor, smart toggles, ride start/end | Best protocol module; port with attribution |
| szaffarano/karoofirefly | ANT+ + Magicshine + VS800; day/night zones, lux | VS800 dialect, lux handling |
| JaJaJim/LightONKaroo | Fork; radar threat flash, G-brake | Feature ideas |
| cparfait/Bike-Light-Control | Garmin CIQ, VS1800S | Protocol docs, HCI captures |
| valterc/ki2 | Di2 for Karoo | UX inspiration: device list → detail, sections, overlay, alerts |

All MIT. When porting code keep the copyright line in a `NOTICE`/file header.

## Open questions (resolve on hardware)

1. Which light(s) Joen owns (model + firmware) → which dialect to verify first.
2. Does the FOLLOW smart-config state + head-unit protocol give native speed brightness?
3. Can the Karoo 3 lux sensor be read while the ride app is foreground (sampling rate, values
   under the screen backlight)?
4. Remaining-time model per mode on the target light (needed for the ETA mode).
