# Compatibility report: F15 X5, NBTevo_Y24073J, arrows not shown (no Ethernet KOMBI, MOST guiding)

**Bridge:** BMW-iDrive6-CarPlay-HUD @ 97b9133 (`libnbt_carplay_hud_real.so`, SHA-256 `CD1043FC…A5A48E`), installed
with the bmw-carplay-hud wizard v0.9.2.
**Date of tests:** 2026-12-01 (RAM tests) and 2026-12-13 (read-only probes).

## Summary

On an F15 X5 with NBT EVO `NBTevo_Y24073J` the iPhone side of the bridge works completely: Identify is accepted,
0x5200 is acknowledged and route guidance arrives from Google Maps and Apple Maps. **Nothing reaches the cluster or HUD**,
because this car has no Ethernet KOMBI. `160.48.199.96` does not exist on vlan73, and BMW's own navigation on this
car does not use SOME/IP `RICServiceGuidance` (0xB006). It uses **MOST guiding** (`CKombiFBlock`, `HUDTerminal`)
instead, chosen from vehicle coding.

So this isn't a configuration problem. Supporting F-series cars would need a second output path in the bridge.

## Car

| Item | Value |
|---|---|
| Model | BMW X5 F15 |
| Head unit | NBT EVO (ID5/ID6 HMI, `HmiMain3D` from `/opt/hmi/ID5`) |
| Software | `NBTevo_Y24073J` (same as the working G01 X3 reference car) |
| Displays | Factory HUD + instrument cluster (both show BMW nav arrows normally) |
| Stock files | `mm-ipod`, `ipod-drvr-iap2.so` and `ipod-transport-bt.so` match the pinned SHA-256 values byte for byte |

## What works (hook log, active RAM test)

The test ran with the test link (`ln -sP`, `/dev/shmem/cphud.mode` = `active`), car parked. Log excerpt; it contains
app names only, no route data:

```
cp_hook: armed for CarPlay Wi-Fi instance
cp_hook: mode=ACTIVE (0x5200 send + ctx seam)
driver recv seam installed
driver iap2_ctrl_msg_table[0x52] registered (fixes recvlist pkt leak)
driver ctx seam installed
kombi: client created
transport write seam installed (base=…)
transport read seam installed
ident: rewritten 880 -> 976 bytes (route guidance declared)
*** identify ACCEPTED (0x1D02 at transport read) ***
auth succeeded (0xAA05): 0x5200 allowed
0x10DA seen: arming 0x5200 StartRouteGuidanceUpdates
link_send_message(0x5200) rc=0 ctx=…
nav source: app='Google Maps' sourceSupportsRG=YES (iAP2 0x5201 TLV 0x14)
guidance ON -> KOMBI: nav='Google Maps' supports=yes state=guiding
guidance cleared
nav source: app='Apple Maps' sourceSupportsRG=YES (iAP2 0x5201 TLV 0x14)
guidance ON -> KOMBI: nav='Apple Maps' supports=yes state=proceed-to-route
```

The test was repeated twice with the same result. No arrow, distance or street appeared on the HUD or the cluster.
No new watchdog reports, and CarPlay, audio and calls stayed normal. There are no `kombi:` error lines in the log, because
`cp_kombi_send` doesn't log failed connects or sends (see suggestion 1).

## Findings (read-only probes on hu-omap, 169.254.199.119)

### 1. No KOMBI on the Ethernet

`vlan73` is configured exactly as on a G-series car (`160.48.199.119/25`), but nothing answers at `.96`:

```
160.48.199.96      link#5    UHLc   0  2  -  vlan73        <- route entry from the bridge's attempts
? (160.48.199.96)(incomplete) on vlan73                      <- ARP never resolved
PING 160.48.199.96: 100% packet loss
```

Peers that do exist on vlan73: `.97` and `.99`.

- `.97` has the same MAC as `160.48.199.226`, which `/opt/conn/etc/hosts` names `tcb-ecm`. So `.97` is the
  **telematics unit (TCB)**, not a cluster. The head unit holds established TCP sessions to `.97:30501-30504`
  (SOME/IP services of the TCB/ATM), and `.97:30502` is one of them. `NBT_KOMBI_HOST=160.48.199.97` is therefore
  **not** a fix: it would send RIC calls to the wrong ECU.
- `.99` is `hu-intel`/the other head-unit board.

`/opt/conn/etc/hosts` has no cluster entry.

### 2. 0xB006 is a cluster-provided service that nobody offers here

`/etc/someip/services.conf`:

```
local:BMW.INFOTAINMENT.REMOTEINSTRUMENTCLUSTER.RICServiceList:BMW.Kombi       = 45070:1
local:BMW.INFOTAINMENT.REMOTEINSTRUMENTCLUSTER.RICServiceGuidance:BMW.Kombi   = 45062:1
local:BMW.INFOTAINMENT.REMOTEINSTRUMENTCLUSTER.DisplaySink:BMW.Kombi          = 45065:1
local:BMW.INFOTAINMENT.KombiInterface:BMW.Kombi                               = 45061:1
```

`/etc/someip/someip.conf` has only a loopback entry for 45062/45070 instance 42 (`127.0.0.1:12345`, marked
`TEMPORARY … BMWNBT-1888 … BMW.HMI.Roadbook`). There is no network endpoint, so on this car nothing on the network
offers `RICServiceGuidance`.

### 3. BMW navigation chooses the cluster path from coding: MOST on this car

`NavNBTEvoController` (`/opt/nav/eceusa/bin`, 16,825,568 bytes) contains both paths:

- SOME/IP (G-series): `CSomeIPClient_SomeIPRIC_IKE3D_RICServiceGuidance::…` (`Ric_setManeuverData`,
  `Ric_setGuidingData`, `Ric_setLaneGuidingData`, …)
- MOST (F-series): `CKombiFBlock`, `CKombiFBlock00/01`, `CKombiFBlockSelector`, `mIcHudComm4Kombi`,
  `mIcHudComm4HUD`, `initIcHUDcommunicator_HUDonly`, and
  `handling HUDTerminal.ImageAddBitmapCall - automatic segmentation handling, %d bytes, FT=%d, offsetX,Y=%d,%d w,h=%d,%d`

The switch between them:

```
(onStatus MapCtrlCodingAvailable) ethernet IC coded, do not start MOST guiding
```

So on a car **not** coded for an Ethernet IC, navigation runs MOST guiding. The arrow seems to be sent as a **bitmap**
to a `HUDTerminal` function block, with separate communicators for the KOMBI and the HUD.

Related processes on hu-omap: `/opt/sys/bin/most` (`--devmode=client --serverRoleName=MOSTSubSystemServer`),
`/bin/io-ipc` (`/dev/ipc/ipc25…28`, V850 link), `/opt/car/bin/NBTCarHU`. `NBTCarHU` only uses the
`KombiInterface FBlock` for time and date (`CMOSTTimeProvider`). It doesn't carry guidance.

## Conclusion

The bridge's input side is car-independent and works on F-series NBT EVO. Its output side (`cp_kombi`, SOME/IP 0xB006
to `160.48.199.96:30502`) can only work on cars coded for an Ethernet instrument cluster (G-series). F-series cars
with NBT EVO (F15 here, probably F1x/F2x/F3x/F4x in general) need a MOST guidance output.

## Suggestions

1. **Log connect/send failures in `cp_kombi`.** Something like `kombi: connect 160.48.199.96:30502 failed (errno)`,
   rate-limited. Users would then see "no cluster" instead of a silent `guidance ON -> KOMBI`.
2. **Detect the car type at start-up.** For example: check for an SD offer of 0xB006, or an ARP/connect probe to the
   KOMBI. Without one, log `no Ethernet IC (F-series / MOST guiding car): guidance output disabled` and stay passive.
3. **Possible F-series output path (for discussion):** send guidance through the head unit's MOST subsystem,
   the same way `NavNBTEvoController` does (KOMBI FBlock and `HUDTerminal` FBlock, the latter taking a rendered arrow
   bitmap). This needs the FBlock/function IDs and the DSI interface of the `most` process. I can run more read-only
   probes or captures on this car if that helps.
4. Planned on the wizard side (not done yet): an early warning or stop in its preflight for cars where `160.48.199.96` doesn't
   resolve, and list the F15 as "phone side works, cluster path unsupported".

## Not included

No VIN, head-unit serial, MAC addresses (except the relation `.97` = `tcb-ecm`, stated without the MAC), Wi-Fi details
or route/street data. I have the full probe outputs and the copied binaries (`NavNBTEvoController`, `most`, `NBTCarHU`)
locally and can share specific excerpts on request.
