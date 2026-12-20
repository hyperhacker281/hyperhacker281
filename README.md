<p align="center">
  <img src="assets/banner.svg" alt="Manan Shah — engineer, cross-platform products: browser interfaces, services, native clients, and the systems that run them" width="100%">
</p>

<p align="center">
  <a href="#live-demos">Live demos</a> &nbsp;·&nbsp;
  <a href="#how-they-are-built">How they are built</a> &nbsp;·&nbsp;
  <a href="#toolbox">Toolbox</a> &nbsp;·&nbsp;
  <a href="https://manan-shah.tech">manan-shah.tech</a>
</p>

---

## Live demos

Eight products I designed and built, running in your browser on synthetic data. **No sign-up, no API key, no private network.** Each one is the product's own interface talking to fixtures inside the page, so what you click is what the software does.

<a href="https://buds-relay.vercel.app"><img src="assets/buds-relay.svg" alt="Buds Relay: five devices connected through a coordinated multipoint handoff switchboard" width="100%"></a>

### Buds Relay — your earbuds, already on the next screen

A five-device switchboard for realme Buds Air 7. Start music, a video or a call and watch the coordinator disconnect the old device, confirm the slot is clear, then connect the new one. Noise control, six-band EQ and per-bud gestures synchronize across controllers. The demo slows the handoff down so you can follow every step.

`Bluetooth` · `Kotlin` · `Swift` · `C#` · `Python` · `SSE`

**[Try the animated handoff →](https://buds-relay.vercel.app)**

<a href="https://dente-battery-widget.vercel.app"><img src="assets/dente.svg" alt="Dente: an 80 percent charging limit with Top Up, Sailing and heat protection controls" width="100%"></a>

### Dente — precision charging, local by design

An Apple Silicon MacBook charging controller that puts a daily limit beside one-time Top Up, Sailing, heat protection and adapter discharge. Battery data and charging decisions stay on the Mac through a bundled local `batt` engine. The demo turns those behaviors into an animated battery instrument you can operate yourself.

`SwiftUI` · `IOKit / SMC` · `LaunchDaemon` · `local batt`

**[Try the battery instrument →](https://dente-battery-widget.vercel.app)**

<a href="https://carerelay.manan-shah.tech/"><img src="assets/care-relay.svg" alt="CareRelay: a patient request advancing through consent, clinic, lab and insurer checkpoints" width="100%"></a>

### CareRelay — a consent-aware care network

One patient question crosses eleven organisations: a patient hub, care registry, hospital, clinic, diagnostics lab, three pharmacies, blood centre, donor circle and insurer. The relay shows exactly which agent speaks to which, what they exchange, and where the patient says yes. Under the demo, each organisation keeps its own data, keys and message contract.

`Node 22` · `PostgreSQL` · `ES256 / JWKS` · `vanilla JS` · `Docker`

**[Open the demo →](https://carerelay.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/care-relay) &nbsp;·&nbsp; demo account `CR-1003` / `demo-rossi`

<a href="https://clipvault.manan-shah.tech/"><img src="assets/clipvault.svg" alt="ClipVault: one meeting update arriving on laptop, iPad, phone and desktop in sequence" width="100%"></a>

### ClipVault — your clipboard, on your own devices

Private clipboard history and a client-encrypted vault across phone, tablet, laptop and desktop. The demo runs the real WebCrypto vault in your browser: the password never leaves the page, and the server only ever holds ciphertext.

`Node 24` · `SQLite` · `WebCrypto` · `SSE` · `Kotlin` · `Swift` · `C#`

**[Open the demo →](https://clipvault.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/clipvault)

<a href="https://devcon.manan-shah.tech/"><img src="assets/devcon.svg" alt="DevCon: a pointer opening Files on a mirrored phone before a document downloads" width="100%"></a>

### DevCon — one interface for your own devices

Control an Android phone, a Windows laptop and an iPad from one place: discover, pair, then open files, photos, messages and a live screen — with capability-scoped sessions and a second confirmation for sensitive actions. The demo mirrors a synthetic phone in the page.

`Kotlin` · `C#` · `Swift` · `mTLS` · `pairing`

**[Open the demo →](https://devcon.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/devcon) &nbsp;·&nbsp; demo password `demo123`

<a href="https://jarvis.manan-shah.tech/"><img src="assets/jarvis.svg" alt="Jarvis: a voice command becoming a structured server health answer" width="100%"></a>

### Jarvis — a voice interface for the systems you already run

Speech and typed commands become answers, service checks, timers and media controls. Offline speech components and optional model routing keep the assistant, its memory and its integrations on hardware you control. The demo is a deterministic reactor with example commands, including generating a résumé for a job.

`Python` · `FastAPI` · `Kotlin` · `C#` · `speech`

**[Open the demo →](https://jarvis.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/jarvis)

<a href="https://encore.manan-shah.tech/"><img src="assets/encore.svg" alt="Encore: a self-hosted music library with AI-assisted discovery and a weekly mix" width="100%"></a>

### Encore — your music, with a fresh way to discover it

A self-hosted music library and player built around the files you already own. Navidrome and a FastAPI player serve the collection, while AI-assisted discovery helps shape a weekly mix. The offline demo walks through library playback and discovery without asking for a server, account or music credential.

`Navidrome` · `FastAPI` · `Oracle ADB` · `music discovery`

**[Explore Encore →](https://encore.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/encore)

<a href="https://strazce.manan-shah.tech/"><img src="assets/mayorshield.png" alt="Strážce starosty: the review queue of an invented town, a threat flagged with its sentence highlighted, and Approve, Dismiss and Category controls" width="100%"></a>

### Strážce starosty — a mayor's monitoring and decision workspace

What people say about a small town, what needs a human decision, and what the town's own documents say. Every flagged post shows the sentence that triggered it and waits for a person to confirm, dismiss or escalate. It also runs the Act 106 mailbox, proof files for the police and a knowledge base of town documents. The town, its people and its paperwork are invented.

`FastAPI` · `SQLite` · `vanilla JS` · `human-in-the-loop`

**[Open the demo →](https://strazce.manan-shah.tech/)** &nbsp;·&nbsp; [Source](https://github.com/hyperhacker281/mayorshield)

### Demo credentials

| Demo | How to get in |
| --- | --- |
| CareRelay | Patient hub: `CR-1003` / `demo-rossi` (a second account is `CR-1001` / `demo-morgan`) |
| ClipVault | Opens on the interactive tour; the vault takes a passphrase you choose |
| DevCon | Phone and laptop unlock with `demo123` |
| Jarvis | Click the reactor or pick an example command |
| Strážce starosty | Credentials are pre-filled — press **Enter the demo** |
| Encore | Open the library and explore playback or weekly discovery |
| Buds Relay | Choose **Watch automatic handoff**, or press **Play here** on any device |
| Dente | Move the charge-limit slider, then try Top Up, Sailing or heat simulation |

---

## How they are built

- **The demo is the product's front end.** Each repository ships the real HTML, CSS and JavaScript, plus an in-page layer that answers API calls from sample data. No backend, scraper, mailbox or private network is reachable from the published page — the test suites assert that nothing leaves the browser.
- **The preview animations explain real product behavior.** Their self-contained SVG source is public in [Product Animations](https://github.com/hyperhacker281/product-animations), with reduced-motion fallbacks and no external requests.
- **Trust boundaries are explicit.** Consent tokens per organisation, encrypted vaults where the server cannot read the plaintext, capability-scoped device sessions, and a human verdict before anything leaves a review queue.
- **Native where the browser stops.** Kotlin on Android, Swift on iOS and iPadOS, C# on Windows, sharing one protocol and one product idea with the web client.
- **Evidence over adjectives.** Every repository documents what it does, how to run it, what the tests cover, and — in its own words — what it does not do.

---

## Toolbox

| | |
| --- | --- |
| **Languages** | JavaScript / TypeScript, Python, Kotlin, Swift, C# |
| **Services & data** | Node, FastAPI, PostgreSQL, SQLite, SSE, Docker |
| **Clients** | Browser, Android, iOS / iPadOS, Windows |
| **Security & interfaces** | WebCrypto, ES256 / JWKS, mTLS, pairing protocols, OAuth-style consent flows |
| **Delivery** | Vercel, Linux, self-hosted deployment, end-to-end tests in CI |

---

<p align="center">
  <sub>Every demo is synthetic end to end: invented people, posts, documents and devices. The customer-facing systems behind these prototypes are private, and none of them is reachable from this page.</sub>
</p>

<p align="center">
  <a href="https://manan-shah.tech">manan-shah.tech</a> &nbsp;·&nbsp;
  <a href="https://github.com/hyperhacker281?tab=repositories">All repositories</a>
</p>
