# Mirsad (مرصاد) — 4G/5G router manager

**iOS + Windows · Arabic-first · in public beta on TestFlight**

[**Try the iOS beta on TestFlight →**](https://testflight.apple.com/join/UycfKD1j)

Mirsad reads a home 4G/5G router (Huawei, FiberHome) over the local network. It turns raw signal numbers into clear answers: how good the connection is right now, which band to lock, and whether a game server will lag. Everything stays on the device. Nothing is sent to a server.

## Features
- **Live signal:** RSRP, RSRQ, SINR, cell and 5G NSA carrier aggregation, scored out of 100.
- **Band lab:** tests band combinations (B1, B3, B28…) and measures latency and throughput for each one. It keeps a new setup only if it is clearly better, and rolls back on its own if the connection drops.
- **Best router spot:** you move the router around the room while Mirsad tracks the score over two minutes.
- **Games tab:** measures every cloud region for EA FC and Mobile Legends, runs a 20-second "ready to play" check, and has a live lag detector that tells you whether the problem is Wi-Fi, the router or the internet.
- **Network tab:** device priority, DMZ, VPN (L2TP/PPTP) and NAT controls for FiberHome routers.

## Engineering
- Native **SwiftUI** iPhone app and a **Windows** desktop app with the same features and design.
- Talks to each router's own web API over the local network; I mapped those APIs myself.
- Every safe-compare step saves a snapshot first and restores it automatically on failure.
- **GitHub Actions** builds, tests and ships every iOS build to TestFlight (18 builds so far).

## Screenshots
| iPhone | Windows — home | Windows — games |
|---|---|---|
| <img src="screenshots/iphone-home.png" width="230"> | <img src="screenshots/windows-home.jpg" width="230"> | <img src="screenshots/windows-games.jpg" width="230"> |

The source code is private. This repo is the public showcase.

Built by Khaled ([@Op_ksa88](https://x.com/Op_ksa88)) — see my [profile](https://github.com/ispada88-op).