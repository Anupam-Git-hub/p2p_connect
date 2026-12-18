# P2P Room
Using different AI models Like Claude, GPT-6, Gemini, and primarily Gemini 4 Hydrogen(At AI studio). I have created this.
A single-file, browser-based peer-to-peer (P2P) web app for video/voice calls, chat, file sharing, live location maps, and Tic-Tac-Toe — **no accounts, no installs, and no message database**.

> **Live demo:** `https://anupam-git-hub.github.io/p2p_connect/`  
> *(Use HTTPS for camera, microphone, live location, and encrypted connection modes.)*

---

## Features

- **Video & voice calls:** Adaptive participant grid, spotlight pinning, screen sharing, mute/camera-off status sync, and selectable quality/bitrate (**Auto**, **240p** · 250 kbps, **480p** · 500 kbps, **720p** · 1.2 Mbps).
- **Chat & file sharing:** Shared room and private 1-to-1 messages, voice notes with preview, and direct file transfers up to **16 MB**.
- **Consent-first live map:** Optional live GPS sharing with adjustable update intervals (10s to 10 min) and multiple map layers (Satellite, Hybrid, Street, OpenStreetMap, Topo).
- **Built-in game:** Tic-Tac-Toe (Classic & Infinity) — play with a peer (with live spectating), against a bot, or locally.
- **Single-file app:** Everything is bundled into one self-contained `index.html` file with light and dark mode.

---

## Connection Methods (Ranked)

Signaling only introduces the devices before the direct P2P link starts. Pick one on the sign-in screen:

| Rank | Method | Privacy / Setup | Notes & Limits |
| :--- | :--- | :--- | :--- |
| **#1 · Best** | **AI-assisted Anupam's Cloudflare WebSocket Server** | Encrypted WebSocket signaling (HTTPS) | Room name, display name, and passphrase stay encrypted. Free tier: **100k req/day**, **13k GB-s/day** (resets `00:00 UTC`), max **16 peers/room**. |
| **#2 · High privacy** | **Manual Copy-Paste / QR** | No server (HTTP & HTTPS) | Pair each peer via link, code, or QR. Works on the same Wi-Fi (even offline once loaded) or over any chat app. No daily limit. |
| **#3 · Good** | **Public Brokers (Encrypted)** | Shared MQTT · encrypted (HTTPS) | Uses free public brokers (EMQX, HiveMQ, Mosquitto) as a backup. Subject to public fair-use and occasional drops. |
| **#4 · Least preferred** | **Default Public Brokers** | Open MQTT · unencrypted | Legacy mode for older copies of the file. Room names and display names are visible — avoid for private rooms or live location. |

---

## How It Works & Privacy

- **Direct P2P:** Once two devices are linked, messages, files, voice notes, calls, and live GPS coordinates travel directly between browsers over WebRTC. Nothing is stored on a server.
- **STUN only (no TURN server):** Signaling and STUN **only help two devices find each other** across networks (on the same Wi-Fi, even STUN isn't needed). Your data does not pass through STUN.
- **Passphrases:** Optional room passphrases stay in your browser and the `#` fragment of invite links — they are never sent to servers, and the `#` fragment is cleared from the address bar after joining.
- **Map tiles:** While your GPS coordinates travel P2P, your browser loads the blank background map images from the map provider when you open the map tab.

---

## Known Limitations

- **No TURN relay:** Because connections rely on STUN only, pairing may fail on strict college/office firewalls, symmetric NAT (some mobile carriers or routers), or public Wi-Fi with device/AP isolation.
- **HTTPS required:** Camera, microphone, geolocation, and encrypted signaling modes require **HTTPS** (such as GitHub Pages) or `localhost`.
- **Browser support:** Works best in modern Chromium, Firefox, and Safari browsers.

---

## Hosting Your Own Copy

1. Upload `index.html` directly to a GitHub repository *(avoid copying and pasting the raw minified text)*.
2. Enable **GitHub Pages** in your repository **Settings → Pages**.
3. Open the published HTTPS link, enter a display name, pick a connection method, and join or share a room.
