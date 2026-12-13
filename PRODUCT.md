# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

The design surfaces are mainly web pages served by the PC: the phone app and HAL's pages (checked at 390x844), and HAL's TV screen (1920x1080). Two non-web surfaces are also in scope: the Android TV launcher in `tv-launcher/` (a native Android/Gradle project), and the desktop command centers (`nzb_command_center.py`, `system_command_center.py`, Windows tkinter/CustomTkinter apps).

## Users

- **The person running it at home (primary).** They run a Windows media PC and want to manage the household's downloads, media, PC and network from the couch: find something, put it on the TV, check the drives, restart a service, by tap or by voice (Siri: "Hey Siri, ask HAL, …").
- **Others in that home.** They use the phone app and the TV, not the PC. Don't assume they know about Usenet, SABnzbd or Kodi.
- **People who set it up in their own homes.** The project is public on GitHub, meant for others to install on their own Windows PC with their own services. Setup, first run and settings must work for someone who didn't build it.

## Product Purpose

NZB-CC (the HAL 9000 Media Command Center) brings a home's downloads, media library, PC and network together on three screens: HAL 9000 on the phone, the TV, and the desktop command centers on the PC. HAL watches over the PC, network, Pi-hole, Uptime Kuma and the UPS, and sums up the house's state in a sentence. Success means you hardly ever need to get up and use the PC: searching, streaming or downloading, playing on the TV, and keeping the system healthy all happen from the phone, the TV remote or your voice.

## Positioning

- One persona, HAL 9000, watches over and speaks for the whole home setup, across phone, TV and voice, instead of a dashboard for each service.
- Movies stream straight from Usenet (through AltMount) to Kodi on the TV, with no download and no disk space used. Downloading a copy to keep stays one tap away.
- It replaces the TV's own home screen with an ad-free launcher of its own, installed and kept up to date from the PC over the network.
- Nothing goes through a cloud service of its own: the phone talks to the PC over home Wi-Fi, or Tailscale when away, behind an access code.

## Operating Context

- Runs on one Windows PC at home as a Python standard-library server: the hub on port 8765, HAL on 8766. The only extra package is `psutil`. No web framework, no build step; pages are HTML/CSS/JS kept as Python strings.
- Connected services: SABnzbd, Usenet indexers, AltMount, Kodi, Jellyfin/Plex, Pi-hole, Uptime Kuma, a UPS, a Raspberry Pi, NordVPN, Tailscale, and Siri Shortcuts.
- The reference TV is a Sony BRAVIA on Android TV, controlled from the PC over ADB.
- Used from the couch: the phone in hand, the TV across the room, the remote (D-pad, OK, hold OK), and voice. You can come back to a screen at any time, so live status matters more than long sessions.

## Capabilities and Constraints

- Phone: search indexers, **+ Add** (download) or **▶ Stream** (play from Usenet), Play on TV, a remote, volume and power, alerts, saved searches, the Watch tab (Streamed lately), Settings › Connections (shared with the desktop apps), and Update everything.
- TV: the launcher's home screen (top line with time, weather, dollar-to-peso rate and VPN lock; Kodi's recently watched shelf; "Ready to watch" cards; the dock; HAL's eye and status line), plus HAL's own screen with live boxes and five pages of details.
- Where a movie comes from is always shown: a blue **USENET** label for streams, a grey **ON YOUR PC** label for local files. HAL says it too.
- A release that can't be streamed says why, and offers the next release or a normal download.
- Pages are single strings inside Python files. A stray quote breaks the whole page, so page JS gets checked with `node --check` after edits.
- Files use LF line endings. Screenshots for docs use demo data only (`--demo`). Never test on ports 8765/8766: the owner's live server runs there.

## Brand Commitments

- **HAL 9000 is binding.** The name, his red eye, and his calm voice addressing the user as "Dave" ("Good evening, Dave. Everything's running smoothly.") are the product's identity. Future design work keeps them.
- HAL appears on every screen (phone, TV home screen, his TV screen) and speaks status in plain sentences ("All systems functioning normally", "Drive Z: is 92% full · 9 days left at this rate").
- The product name is NZB-CC, short for NZB Command Center; "HAL 9000 Media Command Center" is the repository's name.
- The TV launcher is built on the open-source CleanYourTV launcher (MIT); keep its licence and credit.

## Evidence on Hand

- `docs/GUIDE.md` (the full guide) and `README.md`.
- Screenshots and animations from demo data: `docs/img/hero/`, `docs/img/phone/`, `docs/img/tv/`, `docs/img/desktop/`, and `docs/img/data-flow.png`.
- Demo mode for real-looking screens without real services: `python hal_server.py --demo --host 127.0.0.1 --port 9766`.
- No testimonials, user numbers or press. Don't invent any.

## Product Principles

1. **From the couch.** Every common job should be doable from the phone, the remote or by voice, without getting up and using the PC.
2. **HAL speaks plainly.** Status comes as one calm sentence first, then details on request.
3. **Always say where things come from and why they failed.** Usenet or your PC, stream or download; when something can't work, say why and offer the next step.
4. **Private by default.** Everything stays between the phone, the TV and the PC at home, behind an access code.
5. **Works in someone else's home.** Setup and settings must make sense to a person who didn't build it.
