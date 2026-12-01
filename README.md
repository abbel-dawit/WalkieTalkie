# WalkieTalkie — cross-device P2P group voice

**Push. Talk. Connect.** A near dependency-free, browser-to-browser walkie-talkie by **Abbel Dawit**. No accounts, no servers holding your audio, no message history. The app is one file, `index.html`, plus its home screen icons and `manifest.webmanifest`.

Connect with a **Room ID + password**: the host creates a channel, shares the two short codes, and guests type them in to join — now from **any device on any network**, not just the same browser.

## What's inside

- **Animated splash screen** with a Start button.
- **Mandatory Terms & Privacy gate** — users must check the box and accept before entering.
- **Nickname picker** — set your display name before entering a channel; others see it live.
- **Create / Join tabs** — one screen, two clear paths.
- **Room ID + password credentials** — creating a channel generates a 9-digit Room ID (shown as `XXX-XXX-XXX`) and a 6-character password. Guests join by typing both.
- **Cross-device group channels** — up to 4 people total in a single channel, across different phones, laptops, and networks.
- **True full mesh** — everyone connects directly to everyone else, so all participants hear whoever is talking (not just the host).
- **Live connecting indicator** — a spinner with status updates (reaching the relay, checking the password, establishing audio) shows until the call connects, with a Cancel button if you want to back out.
- **Persistent shareable creds in the talk view** — while in a channel, the Room ID and password stay visible at the top of the talk screen with a **Copy & share** button, so you can invite more people without leaving the call.
- **End-to-end encrypted signalling** — the connection handshake is encrypted with a key derived from the room password, so the relay never sees usable data.
- **Live member panel** — connected peers shown as colored avatars with their nicknames; the speaking member pulses green.
- **Top nav bar** — logo left, hamburger right. Opens a drawer with: About, Terms & Conditions, Privacy Policy, and Support / Donate.
- **Donations page** with Cash App, PayPal, and crypto wallet buttons.
- **Cartoon sound effects** — toon pops on clicks, walkie-talkie chirps on PTT, join jingles, and a disconnect tone.
- **Centered talk UI** that stays centered on any device.

## 📱 Add to Home Screen

The app installs as a full-screen home screen app named **WalkieTalkie** on iOS and Android.

- `manifest.webmanifest`: app name, standalone display, and icons (Android/Chrome).
- `apple-touch-icon.png` (180×180): iOS home screen icon.
- `icon-192.png`, `icon-512.png`: standard icons; `icon-maskable-512.png`: Android adaptive icon.
- `favicon.ico` + inline SVG: browser tab icon.

Icons are full-bleed squares, so each OS applies its own rounded corners. Keep these files next to `index.html` when you deploy. If you already added the old version to your home screen, remove it and add it again to pick up the new icon and name.

## ⚙️ Edit these before launch

Open `index.html` and find the **config block** near the top of the `<script>`:

```js
var OWNER = "Abbel Dawit";
var CONTACT_EMAIL = "[your-contact-email@example.com]";
var GOVERNING_LAW = "[your country / state]";
var DONATIONS = {
  cashapp: "https://cash.app/$YourCashtag",
  paypal:  "https://paypal.me/YourName",
  crypto: [
    { name: "Bitcoin (BTC)",  addr: "your-btc-address-here" },
    { name: "Ethereum (ETH)", addr: "your-eth-address-here" },
    { name: "Solana (SOL)",   addr: "your-sol-address-here" }
  ]
};

// Public broker that relays the (encrypted) connection handshake.
// Swap for your own if you prefer — see "Signalling broker" below.
var SIGNAL_BROKER = "wss://broker.emqx.io:8084/mqtt";
```

Replace the placeholders with your real Cash App tag, PayPal link, wallet addresses, contact email, and governing jurisdiction. Add or remove crypto rows as needed.

## ⚖️ Legal note

The Terms & Conditions and Privacy Policy included are a **general template, not legal advice.** Have a qualified attorney review them before publishing.

## How connecting works

### Hosting a channel
1. Set your **nickname** in the lobby.
2. Make sure the **Create** tab is selected and tap **Create Channel**.
3. Allow microphone access. The app generates a **Room ID** (9 digits) and a **password** (6 characters) and drops you into the talk view.
4. The Room ID and password stay pinned to the top of the talk screen. Tap **Copy & share** and send both to your friends however you like (SMS, messaging app, email).
5. As each person joins, their avatar appears live in the member panel and the status updates (e.g. `1 of 3 connected`).
6. The credentials stay visible the whole time, so you can keep inviting people until all 3 guest slots are filled.

### Joining a channel
1. Open the app on your own device, set your **nickname**, and tap the **Join** tab.
2. Type the **Room ID** and **password** your host shared.
3. Tap **Join Channel** → agree to Terms & Privacy → allow mic access.
4. The app verifies the room and password, then connects you to everyone already inside.

### Half-duplex (walkie-talkie style)
Hold the big button (or **Spacebar**) to talk. Release to stop. Everyone hears one person at a time — just like a real walkie-talkie.

## 🔊 Sound effects

All sounds are synthesized live with the Web Audio API — zero audio files needed.

| Action | Sound |
|--------|-------|
| Button / UI click | Bouncy cartoon pop |
| Copy creds | Quick double-blip |
| Someone joins | Short ascending ding |
| Connected / success | Cheerful 3-note ding |
| PTT press | Rising walkie-talkie chirp |
| PTT release | Falling walkie-talkie chirp |
| Disconnect | Sad descending tones |

## Run it locally

The microphone and Web Crypto require `https` or `localhost`:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
# open two or more tabs — or two devices — to test
```

## Deploy free on GitHub Pages

```bash
git init && git add . && git commit -m "WalkieTalkie"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then go to **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

Your app will be live at `https://<you>.github.io/<repo>/` — served over HTTPS automatically, so the mic, crypto, and cross-device connections all work with no extra setup.

## Architecture

Audio runs on the browser's built-in `RTCPeerConnection`, peer-to-peer, with no media server.

### True full mesh
Every participant opens one `RTCPeerConnection` to every other participant (up to 3 each, 4 people total). Because each person has a direct link to everyone else, all members hear whoever is talking — not only the host. Connections are negotiated with the WebRTC **perfect-negotiation** pattern, so simultaneous offers ("glare") resolve cleanly; the peer with the higher session id is the deterministic initiator.

### Cross-device signalling
The one thing two strangers' browsers can't do alone is find each other to exchange the initial SDP/ICE handshake. WalkieTalkie relays *only that handshake* through a shared **MQTT-over-WebSocket** broker, then steps out of the way — all audio flows directly between peers. This is what makes it work across different devices and networks (the previous build signalled through `localStorage`, which is per-device and could only connect tabs of the same browser).

To connect fast, a joining guest announces itself the moment it reaches the relay; existing members reply with an offer immediately, so the handshake and the room/password check happen in parallel rather than waiting on a polling tick. Microphone capture also enables echo cancellation and noise suppression.

The browser MQTT client is loaded from a CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/mqtt@5.10.1/dist/mqtt.min.js"></script>
```

Topics are namespaced per room:

| Topic | Purpose |
|-------|---------|
| `wt/{roomId}` | addressed handshake messages: `hello`, `desc` (offer/answer), `ice`, `full`, `bye` |
| `wt/{roomId}/beacon` | periodic presence beacons — room-exists check, password check, and roster discovery |

### Password security
The password is **never transmitted**. Instead, both sides derive an AES-GCM key from it via PBKDF2 (120k iterations, salted with the Room ID), and **every** signalling payload — beacons included — is encrypted with that key. Consequences:

- The broker, and anyone snooping the room topic, sees only ciphertext. SDP (and the IP candidates it contains) stays private.
- A guest with the wrong password can't decrypt anyone's beacon, so the room simply appears "not found" — wrong-password and no-such-room are indistinguishable to outsiders.
- Nobody without the password can join or impersonate a member, because their messages can't be decrypted by legitimate peers.

### Signalling broker
The default `SIGNAL_BROKER` is the free public EMQX test broker. Public brokers are convenient and require no signup, but they're shared and best-effort. For production you should point `SIGNAL_BROKER` at your own broker. Drop-in alternatives:

- `wss://broker.hivemq.com:8884/mqtt`
- `wss://test.mosquitto.org:8081/mqtt`
- Your own (e.g. self-hosted Mosquitto or EMQX with a WebSocket listener)

Because payloads are end-to-end encrypted, the broker is untrusted by design — it only needs to relay opaque blobs.

### NAT traversal
STUN (`stun:stun.l.google.com`) helps most peers discover their public addresses. Devices behind strict or symmetric NATs may still fail to connect directly and would need a **TURN relay** — the one remaining piece that requires running a server. To add one, extend the `ICE` config:

```js
var ICE = { iceServers: [
  { urls: "stun:stun.l.google.com:19302" },
  { urls: "turn:your.turn.server:3478", username: "user", credential: "pass" }
]};
```

### Privacy & teardown
No audio or messages are ever stored. Nicknames and session state live only in memory. Hanging up or closing the tab publishes a `bye`, closes every peer connection, and disconnects from the broker — leaving nothing behind.
