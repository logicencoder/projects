# Logic Encoder — Projects

I am a hobbyist coder and software architect, curious how things work under the surface. This page collects what I have built: applications, WordPress plugins and a theme, dashboards, tools, experiments and engineering notes. They are in very different stages. The public ones are listed at https://logicencoder.com/applications/; others are tools I use myself, test projects to learn a technology, prototypes or unfinished work. The order is rough: the bigger and more interesting projects first, smaller pieces and unfinished work at the end.

A lot of what I build exists because the tool I needed did not exist or did not fit the way I work, so I made it. I like to build something working from nothing, watch it handle real data and improve it from what I see. Much of it is data-intensive and real-time: ingesting live feeds, normalising, aggregating, caching and presenting them so that they are useful.

The technology listed with each project is not a limit; I use whatever a project requires. So far that has been Python (FastAPI, asyncio), Node.js (Fastify), JavaScript and TypeScript with React, Vite and Svelte, PHP and WordPress (plugins and a theme), and Rust, C# and C++ for native software. For data I have used SQLite, PostgreSQL, DuckDB and MySQL plus in-memory caches, WebSockets and Server-Sent Events for live updates, Three.js, Globe.gl and Chart.js for graphics, Docker and systemd for running things, Web3 tooling for blockchain, and Playwright, Whisper, PyTorch, FFmpeg and Remotion for testing and media. Most entries say why I built the project; what each one does in detail, the screenshots and the technology are in the linked overview. The code itself is private.

[Website](https://logicencoder.com) · [Applications on the site](https://logicencoder.com/applications/) · [About](https://logicencoder.com/about/) · [Contact](https://logicencoder.com/contact/)

## Applications

### Universal Service Manager

![Universal Service Manager services as cards with CPU and memory curves, ports, restarts and controls (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/universal-service-manager-overview/6dadb35d2d4e34f8dc2cd65ec5a9386d0849a8a3/assets/universal-service-manager-services.png)

Running a growing set of applications meant a terminal for each of them, separate tools for logs, Docker and systemd, and an SSH session for every small change. I wanted to work efficiently with everything in one place and found nothing that fitted my requirements, so I built my own. It saves the time I used to lose switching between tools, and it is the control point for most of what I run.

Python apps, Node.js tools, shell jobs, containers and native services appear together as one fleet, as cards or in a dense table, with their running state, resource use and controls. Beside them sit host resources, a view of every process (including ones outside the managed fleet) and logs that can be narrowed to warnings and errors, so I can tell whether one application is struggling or the whole machine is under pressure and act on it right there. It runs around the clock on several of my own Linux machines; the screenshots come from a lab copy with invented data, because the real data is private.

| Layer | Technologies |
|---|---|
| Application | Python |
| Dashboard | HTML, CSS, JavaScript |
| Configuration | YAML |
| Monitoring | psutil, Server-Sent Events |
| Integrations | Docker, Docker Compose, systemd, SSH, UFW |
| Platform | Linux |

[Overview](https://github.com/logicencoder/universal-service-manager-overview)

### Logic Encoder Crypto App Store

![Logic Encoder Crypto App Store catalogue, basket, payment and delivery](assets/crypto-app-store-catalogue-basket-payment-delivery.png)

I did not set out to sell things; I wanted to try what it takes to sell digital products at all. Accepting crypto payments means solving a lot of different problems, from the security around payments to reliable delivery, and it was demanding and instructive. I could not find anything like it, so I designed the whole architecture myself. It was also a test bed for security: I used it to try protections and to see how well a payment and delivery flow holds up against abuse.

Everything happens inside Telegram: the buyer browses applications with images, prices and versions, gets a payment screen with an order reference, the exact amount, the address and the remaining time, and after verified payment the files arrive directly in the chat. A browser storefront offers the same catalogue. The live store runs on the Ethereum Sepolia test network. Behind it an operator workspace follows every order live, with filters for waiting, confirming, completed and problem orders, and a warehouse where products, prices, versions and deliverable files are maintained.

| Layer | Technologies |
|---|---|
| Application | JavaScript, Node.js, Fastify |
| Interfaces | HTML, CSS, JavaScript |
| Data | DuckDB |
| Telegram | Telegram Mini Apps, Telegraf |
| Payments | Ethereum, USDC, ETH, ethers |
| Live updates | WebSockets |
| Catalogue integration | WordPress |

[Overview](https://github.com/logicencoder/le-crypto-app-store-overview)

### Logic Encoder Work Brain

![Logic Encoder Work Brain 3D knowledge graph with notes, sources and connections](https://raw.githubusercontent.com/logicencoder/second-brain-overview/329878a53be7ced2551c7fd7cace4bcf4d47f2bc/assets/work-brain-3d-desktop.png)

My work is spread over dozens of projects, notes and decisions. Based on Andrej Karpathy's idea of an LLM-maintained wiki and the 3D brain application from Nate Herk's AIS-OS, I built a personal knowledge system so that I can work more efficiently. It really does improve my work; I have checked that myself.

Notes become points of an explorable 3D graph, coloured by kind (work knowledge, projects, skills, source documents, drafts) with the links between them as lines. Source documents stay unchanged, and the assistant writes synthesis pages that cite them, record contradictions and keep a dated history. When I ask something, the workspace gathers the matching passages into a packet that I review before anything leaves my machine, so the AI answers from checked facts. Reusable working methods are kept as skills, and a control panel shows the health of the wiki and of the services behind it. It runs on my own server every day; the workspace screenshots in the overview come from a lab copy with invented data, because my notes are private.

| Layer | Technologies |
|---|---|
| Knowledge store | Markdown wiki and immutable source files tracked in Git |
| Tooling | Python command-line tools for validation, search, ingestion and audits |
| 3D graph | Node.js server with a prebuilt WebGL renderer |
| Workspace | A Python web workspace for search, review and model questions |
| Model access | OpenRouter, OpenAI and Anthropic APIs with keys held only in the running session |

[Overview](https://github.com/logicencoder/second-brain-overview)

### Le DVBS Viewer

![Le DVBS Viewer playing a TV channel: channel list of 59 stations with satellite and frequency, live picture, infobar with now and next programme, transponder, signal bars and stream badges, timeshift slider and info bar (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-dvbs-viewer-overview/7cd54327fa61c86efae4938167143d94aa47accf/assets/le-dvbs-viewer-player.png)

One of the projects I wanted to do for a long time. I found nothing like it for Linux, so I made it myself.

It is a desktop program for satellite TV and radio over DVB-S and DVB-S2, from a USB tuner or a SAT>IP server: live TV and radio, timeshift, recording, EPG, teletext, a transponder analyzer, signal analysis and a web interface in one window. The screenshot comes from a lab copy with invented stations; the program itself is fully working and in use on my own Linux receiver computer.

| Layer | Technologies |
|---|---|
| Application | Rust, GTK 4 |
| Playback | GStreamer, NVIDIA hardware decoding with a processor fallback |
| Tuner access | Linux DVB API v5, SAT>IP client over RTSP |
| Stream parsing | Own MPEG-TS, PSI/SI, teletext and DVB subtitle decoders |
| Platform | Linux |

[Overview](https://github.com/logicencoder/le-dvbs-viewer-overview)

### Military Flights Monitor

![Military Flights Monitor live map over Europe with military aircraft, flight paths and the contacts list](https://raw.githubusercontent.com/logicencoder/military-flights-monitor-bridge-overview/377160d617b261e9b756c2dde0432dd39e072e66/assets/military-flights-monitor-live-map-europe-dark.png)

Public ADS-B observations of military aircraft on a live map with four basemaps and replay, a searchable board, and views for activity, regions, missions, signal, intel and history.

A Python worker keeps a 14-day sighting log and sends snapshots to a live service and a WordPress plugin. The page has a live map with trails and a density layer, a contact card with a 1 to 10 interest score and its reasons, a board that sorts, filters and exports to CSV, 48-hour activity charts and an intel view with special missions, close pairs and new airframes. It is placed with one shortcode.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Worker | Python, SQLite sighting log, ClickHouse archive |
| Plugin | PHP and WordPress, REST ingest, shortcode |
| Interface | JavaScript, MapLibre GL JS, SVG charts |

[Overview](https://github.com/logicencoder/military-flights-monitor-bridge-overview) · [Live](https://logicencoder.com/military-flight-tracker/)

### Celestial Lab

![Celestial Lab space overview with the station model, world map, instruments and space data panels](https://raw.githubusercontent.com/logicencoder/celestial-lab-plugin-overview/9b69d0c96346643194ef089e6e0190c4219b3a0f/assets/celestial-lab-desktop.jpg)

Mostly a fun project: I am an astronomy fan, and I wanted one place where I can look at space instead of many separate archives.

Nine live modules and a Space overview page share one workspace. Earth observation shows earthquakes, satellite fire detections, industrial fires, Arctic and Antarctic sea ice and a day-and-night globe. Satellites follows every tracked object from the CelesTrak catalogues on a live 3D globe, predicts visible passes for your location and watches orbital decay. People in space lists who is aboard the ISS and Tiangong with their ground track; the Moon module computes phases, eclipses and landing sites without any feed; Space weather and Sun show the Kp index, aurora forecast, 12 solar channels, active regions and flare probabilities; and there are views for launches, near-Earth asteroids, fireballs and exoplanets.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | WordPress, PHP, JavaScript, HTML, CSS |
| Interactive visualization | Three.js, satellite.js, WebGL |
| Data collection | Python |

[Overview](https://github.com/logicencoder/celestial-lab-plugin-overview) · [Live](https://logicencoder.com/celestial-lab/)

### MEXC Trading App

![MEXC Trading App trading desk: bot panel with five modes, BTCUSDT chart, order book, deposits, balances of nine assets and the live trade tape (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/mexc_trading_app-overview/8cfcf3795ddfb723442d5e177d35c4fb6d1d0345/assets/mexc-trading-app-desktop-demo.png)

Building my own trading interface with bots, completely from the ground up, was a dream of mine for many years. I wanted full control over how I trade, with manual trading and automation in one workstation that I understand to the last detail.

It is a configurable trading desk: panels can be moved, resized and collapsed, and the layout saved and reset, around a chart, the order book with depth, a live trades tape, balances and a trading panel with size shortcuts. The bot panel offers five modes: Mode 1 Instant Execution trades against book levels inside a price range with immediate-or-cancel limit orders or briefly held limit orders (styles TAKE, PING, 50/50 or RANDOM); Mode 2 keeps one limit order in the range and places the next one after a fill, cancel or expiry; Mode 3 Step Re-entry Ladder places one order and moves the price by a percentage after each full fill until a stop rule or the budget is reached; Mode 4 Front of Book keeps one order at the best bid or ask and re-quotes one tick ahead when displaced; Mode 5 Scheduled Exact places one exact limit order at a set time. A multi-bot workspace, performance information, system statistics and debug logs help me follow and investigate what the bots do. It is fully working and deployed on my own server; the screenshots come from a lab copy with invented account data, because the real data is private.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; MEXC; TradingView; WebSockets |

[Overview](https://github.com/logicencoder/mexc_trading_app-overview)

### MEXC Live Trading Stats

![MEXC Live Trading Stats live app with the markets table, prices, volume and buy share](https://raw.githubusercontent.com/logicencoder/mexc-live-stats-plugin-overview/f9ea9ea1f2b1161b9da21a9919bf8360551c4b96/assets/mexc-live-stats-desktop.png)

A test of optimisation: processing a lot of real-time data, aggregating it and drawing it for many visitors at once without wasting resources. There is also an app of the same kind for the Gate exchange: [Gate Live Stats](https://logicencoder.com/gate-app/).

A visitor picks one of about 1,100 MEXC USDT spot pairs and sees its price, 24-hour statistics, buy and sell order flow, trade sizes, liquidity (spread and the cost of a $10K or $100K market buy), a bot-activity score that compares repeated sizes, timing and bursts with chance, the usual day by hour, how MEXC prices compare with Gate, and a live tape of trades with TXT, CSV and JSON export. Market-wide views list unusual volume against the last 7 days and the share of pairs that saw more buying than selling. Trades arrive over a WebSocket in MessagePack frames; each pair also has a server-rendered page with structured data, so search engines can read it without JavaScript.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin with a Python data service |
| Application | PHP, WordPress; Python, FastAPI, PostgreSQL |
| Supporting technologies | JavaScript with own SVG charts; MEXC public market streams; WebSockets, MessagePack |

[Overview](https://github.com/logicencoder/mexc-live-stats-plugin-overview) · [Live](https://logicencoder.com/mexc-app/)

### CVE Exploit Tracker

![CVE Exploit Tracker overview: KEV catalogue counters, the vulnerabilities to patch first, overdue KEV deadlines and KEV additions per week](https://raw.githubusercontent.com/logicencoder/cve-exploit-tracker-overview/8eddf56f90c1c5ac3692e07239579e08da3a3ec8/assets/cve-exploit-tracker-desktop.png)

Exploited vulnerabilities from public records (the CISA KEV catalogue and recent NVD publications) in a searchable digest, with the vulnerabilities to patch first and overdue KEV deadlines.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Collection | Python worker that downloads the CISA KEV catalogue and recent NVD publications every six hours |
| Relevance filter | Keyword list for common server and developer stacks (operating systems, web servers, PHP and WordPress, Python, Node, Java, containers, databases,… |
| History and de-duplication | SQLite log of what was already published |

[Overview](https://github.com/logicencoder/cve-exploit-tracker-overview) · [Live](https://logicencoder.com/cve-exploit-tracker/)

### Security Orchestrator

![Security Orchestrator overview with threat posture, open findings by severity, devices to look at first, event ticker and intel feeds (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/security-orchestrator-overview/ea5afc31abea34a46a4e3b66cf29ee89c34fda72/assets/security-orchestrator-overview.png)

A self-hosted, defensive vulnerability-management console for my own network and websites. It finds the devices on the networks it is allowed to scan, lists their services and installed packages, matches them against a local copy of public vulnerability databases (NVD, CISA KEV, EPSS, OSV, Exploit-DB, Ubuntu and Debian trackers), confirms findings with safe checks only (Metasploit runs just a module's `check`), and plans package upgrades that run only after two approvals, with a dry run and rollback. Websites get passive header and TLS checks, and active checks only with an authorisation. It runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private; the earlier Red-Team Lite project was merged into it.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, SQLite |
| Supporting technologies | Nmap and other Kali tools in containers; Metasploit (check only); JavaScript single-page console with Server-Sent Events |

[Overview](https://github.com/logicencoder/security-orchestrator-overview)

### LE Karaoke Studio

![LE Karaoke Studio, Audio Effects Lab playing a song from a playlist: the Circular mirror visualizer moves with the music above the waveform and the 20-band equalizer, beside the grid of effects and the settings of the chosen one](https://raw.githubusercontent.com/logicencoder/le-karaoke-studio-overview/f7d7e28d54d3b99515f690ce703c5784e7a9bc55/assets/le-karaoke-studio-audio-effects.png)

I was curious how the applications that add subtitles to a video are made, so I started to take the idea apart. That was reverse engineering, and step by step I kept adding more multimedia features. The audio-effects lab came from something I had wanted for years: building effects for music myself.

It is one web application with separate workspaces: Studio (transcribe, edit lines, style and render), an audio effects lab with 68 visualizers, a video effects lab with 87 overlays, context prompts, a video editor, a downloader, vocal and stem separation with 14 models, a hardware panel and settings. Clips can be processed one by one or in batches, from source file to finished video. It runs on my own computer; transcription uses the CPU or an optional GPU render node. It is fully working and deployed there; the screenshot shows it in real use.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | React, TypeScript; faster-whisper, Parakeet, PyTorch; FFmpeg, Remotion, HyperFrames; yt-dlp |

[Overview](https://github.com/logicencoder/le-karaoke-studio-overview)

### Le Sound Normalizer

![Le Sound Normalizer in three looks side by side: cyan dark, green dark and cyan light, with meters, compressor, oscilloscope, spectrum and 17-band equalizer](https://raw.githubusercontent.com/logicencoder/le-sound-normalizer-overview/e98b1085c7b79b886c5d3a5b737919b50368fe00/assets/le-sound-normalizer-three-themes.png)

Watching films, the jump from quiet dialogue to a loud action scene meant reaching for the volume again and again, which is annoying. I built a normalizer for that. It was also my test of building, compiling and packaging an application for Windows, because most of what I write targets Linux.

You choose a loudness ceiling and how firmly loud material is pulled toward quiet material, with a full compressor (threshold, ratio, attack, release, output) or the quick Soft, Balanced and NMS buttons, and films, series and games stay at one comfortable level. A controller window sits beside a native audio component in the Windows shared-mode audio path, so it works with ordinary players (exclusive-mode and passthrough audio bypass it). It offers LED meters, per-speaker trims, a live spectrum and oscilloscope, either a simple bass, middle and treble control or a 17-band graphic equalizer, presets you save yourself, and green and cyan palettes in light or dark.

| Layer | Technologies |
|---|---|
| Controller | C#, Windows Forms, .NET Framework 4.8, x64 |
| Audio component | C++ Windows audio processing object (APO) loaded by the Windows shared-mode audio engine |
| Compatibility engine | WASAPI capture and playback with NAudio (MIT licence) and an existing VB-CABLE installation |
| DSP | 32-bit floating-point processing for 1 to 8 channels, sample-peak limiter, compression, tone and graphic equalizer |
| Controller to component link | Shared settings block with revision and sequence ownership, bounded telemetry ring |
| Packaging | Single setup executable with controller, audio component and runtime files |
| Verification | Native processing scenario suite, controller and UI checks, installer checks |

[Overview](https://github.com/logicencoder/le-sound-normalizer-overview)

### SatPI — SAT>IP server for the Vu+ Duo 4K SE

![The original SatPI against the Logic Encoder fork on the same receiver: no packets on the second tuner bank before, lock and DiSEqC on three satellite positions after](assets/satpi-fork-comparison.png)

I wanted the open-source SatPI SAT>IP server to work on my Vu+ Duo 4K SE, a receiver with dual FBC tuners where the upstream version delivered nothing on the second tuner bank. I fixed it and wrote down the investigation.

The fork fixes the NEXUS demultiplexer handling (source selection, mid-stream PID changes, the all-PIDs request), routes DiSEqC on the FBC child tuners in the correct tone, voltage, command and mini-burst order, stops the daemon crashing on closed connections or empty keepalives, and tolerates the case differences and stale values that clients such as DVBViewer send. It was verified on OpenPLi 9.2 with three orbital positions while the receiver software keeps running, and the measurements and packet captures are published on logicencoder.com.

| Layer | Technologies |
|---|---|
| Language | C++ (upstream SatPI codebase) |
| Protocols | SAT>IP over RTSP/HTTP — DVB-S/S2, DVB-T/T2, DVB-C |
| Target hardware | Vu+ Duo 4K SE — Broadcom bcm7335 / NEXUS, dual FBC DVB-S2 |
| Build | ARM cross-toolchain, statically linked (-static -static-libstdc++ -static-libgcc) |
| Verified on | OpenPLi 9.2, DVBViewer clients, Enigma2 running alongside |

[Overview](https://github.com/logicencoder/satpi) · [Article](https://logicencoder.com/satpi-vu-plus-duo-4k-se-fbc-diseqc-dvbviewer/)

### TechniSat SkyStar USB 2 HD CI — Linux driver and SAT>IP

The Windows drivers for this card stopped at Windows 7, there were none for Windows 11, and plugging it into USB 3 crashed the machine with a blue screen. I did not want to throw the hardware away, so I tried to make it usable another way. Then I found that the Linux drivers were wrong too and never locked DVB-S2, so I fixed that as well, and the card is rescued and back in use.

The repository ships one out-of-tree kernel module, the stb0899 driver patched for DVB-S2 lock, signal scale and SNR calibration, together with a minisatip SAT>IP server for free-to-air channels. Calibrated signal and SNR appear in DVBViewer, TransEdit and the minisatip web page, complete transponder scans work, DiSEqC ports switch, and it is tested on Ubuntu 24.04.

| Layer | Technologies |
|---|---|
| Driver | Out-of-tree stb0899.ko kernel module — DVB-S2 lock, signal scale, SNR calibration patches |
| Sat>IP server | minisatip — RTSP port 8554, web UI 8080 |
| Host | Ubuntu 24.04 LTS, kernel 6.8 (tested); Windows clients consume via Sat>IP |
| Clients | DVBViewer, TransEdit, VLC, ffprobe |

[Overview](https://github.com/logicencoder/technisat-skystar-usb-2-hd-ci-satip)

### LE Pulse

![LE Pulse console, Overview screen: summary tiles above 52 monitors, next to open incidents, response times and recent alerts (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-pulse-overview/469be948fac7d55c177072a39bd7e8a21bf2f56b/assets/le-pulse-overview.png)

My own monitoring system: one tool that answers both "is it down" and "why" for my services and a handful of hosts. It runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private.

It checks websites, ports, DNS names, certificates, domains, mail servers, databases, cron jobs and pages in a headless browser, opens an incident when a check keeps failing, alerts me on Telegram, a webhook or e-mail and publishes a status page. A small agent adds host metrics, logs, containers and processes, and the same console shows traces, application errors, real-user page speed and dashboards with SQL panels.

| Layer | Technologies |
|---|---|
| Type | Server and host agent with a web console |
| Application | Rust, axum, tokio |
| Supporting technologies | SQLite, ClickHouse; HTML, CSS, JavaScript; eBPF, OpenTelemetry |

[Overview](https://github.com/logicencoder/le-pulse-overview)

### LE Failover Monitor

![LE Failover Monitor: seven channels between the main and the backup machine, what each pair of workers does together, traffic, repairs and processor load (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-failover-monitor-overview/7f48c47c4ad1aa25de5c1b429854386c5dc9c82f/assets/le-failover-monitor-machines.png)

I run the same applications on two machines, a main one and a backup, and this page tells me whether the backup would really take over. It runs around the clock on my own servers; the screenshots come from a lab copy with invented data, because the real data is private.

For every pair of workers it shows whether the backup runs, whether it works all the time or only waits, how old its data is and whether it is carrying the application right now. It draws the channels between the machines with their traffic and round trip, lists every repair, copy and link cut, and keeps uptime, takeovers and response times for the last 7 days. The page is read-only: nothing on either machine can be started or stopped from it.

| Layer | Technologies |
|---|---|
| Type | Monitoring server with a web page |
| Application | Python, standard library only |
| Supporting technologies | SQLite; HTML, CSS, JavaScript, SVG; systemd, SSH tunnels, WebSockets |

[Overview](https://github.com/logicencoder/le-failover-monitor-overview)

### TS Analyzer

![TS Analyzer transponder scanner with scan progress and locked transponders with their channels (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/ts-analyzer-overview/66c412eea41f1bca99b63afecf7afc8b6212dd4c/assets/ts-analyzer-scanner-desktop.png)

I am interested in satellite feeds and in analysing streams, not in watching television. I wanted an application for looking inside transport streams.

A stream can look unstable because of reception, tuning, transport errors or the content itself, so the browser workspace walks from choosing a satellite source (discovering a SAT>IP receiver or entering one) to inspecting the arriving stream. Findings on transponders, television and radio services are collected for later review; on an Enigma2 receiver the programme already being watched can be analysed without changing channel; signal strength, SNR and error readings appear when the receiver supplies them, and a constellation view accepts external I/Q samples from compatible equipment. The screenshot comes from a lab copy with invented data; the app itself runs on my own server with a real receiver.

| Layer | Technologies |
|---|---|
| Core stack | Rust; Python; FastAPI; JavaScript; HTML; CSS |

[Overview](https://github.com/logicencoder/ts-analyzer-overview)

### Rocinante

![Rocinante, Nav and Tactical: sensor grid with 18 contacts, encounter forecast, 3D solar system map, contact list, velocity, acceleration and drive histories, sensor array and system log](https://raw.githubusercontent.com/logicencoder/roci-command-center-overview/c5c999f9fdf6920867856149a98f61f7e2d01d55/assets/rocinante-desktop.png)

A fictional ship command deck that I built to show a visual style I can deploy to other applications: dense, instrument-like panels, 3D scenes and live-moving data.

You can operate it: a command deck for a fictional light frigate with three sections (Nav & Tactical, Ship & Crew, Comms & Sensors) and four scenarios (Cruise, High-G Burn, Emergency, Comms Interference) that pull thrust, heat, power shares and signal quality toward new targets. Nav & Tactical has a 3D solar system with nine bodies, a sensor grid with 18 contacts in three threat levels and an encounter forecast with closest-approach warnings. Ship & Crew shows the 3D hull with a deck-plan cutaway, six shield sectors and a five-branch power network that always totals 100 %. Comms & Sensors has five radio channels, six antennas and an advanced sensor view with EM, thermal and gravity bands. Panels are resizable and remember their sizes. Every reading is simulated in the browser; nothing is real telemetry.

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, HTML and CSS with Tailwind utility classes |
| 3D and charts | Three.js for the solar system, hull and power scenes; canvas history plots; SVG antenna and signal field; Recharts for the sensor radar |
| Simulation | A local step simulation that eases velocity, fuel, drive temperature, shield strength, power shares and signal interference toward the scenario targets |
| Build | Vite, served as a WordPress page |

[Overview](https://github.com/logicencoder/roci-command-center-overview) · [Live](https://logicencoder.com/rocinante/)

### Ethereum Gas Tracker

![Ethereum Gas Tracker live app with gas price history, network statistics, fee calculator and hourly heatmap](https://raw.githubusercontent.com/logicencoder/ethereum-gas-tracker-plugin-overview/88be7491f61e871819923c501517219f48b1b0a4/assets/ethereum-gas-tracker-desktop.png)

Other gas trackers did not have everything I wanted, so I built my own. It runs publicly on my site and was also a test bed for server-side rendering and search-engine optimisation.

Every new block becomes three send tiers (economical, standard and faster inclusion) with fee estimates that follow the EIP-1559 base and priority fee, plus a congestion index and a spike score. History charts and a weekly heatmap show when fees are usually low or high. A fee calculator multiplies a gas limit, chosen from presets for common actions or typed by hand, by a live tier or a custom price and shows the cost in ether and dollars, and alerts warn when a chosen level is reached. Eleven dedicated pages explain the numbers.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, JavaScript; Chart.js and Tailwind CSS (both loaded from a public CDN); Ethereum |

[Overview](https://github.com/logicencoder/ethereum-gas-tracker-plugin-overview) · [Live](https://logicencoder.com/ethereum-gas-tracker/)

### European Electricity Monitor

![European Electricity Monitor overview: European day-ahead mean price, hourly price across Europe, cheapest and most expensive market and markets ranked by daily average](https://raw.githubusercontent.com/logicencoder/elec-prices-bridge-overview/a83bcf39673270932e0ba0b16dcaa28918597c40/assets/european-electricity-monitor-desktop.png)

A public web page with the electricity market of Europe zone by zone: hourly day-ahead prices, demand, generation by fuel, cross-border flows, installed capacity and imbalance prices, from the ENTSO-E Transparency Platform. Heatmaps show the cheapest hours of a day and up to 60 days of history.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Core stack | Python; PHP; WordPress; JavaScript; SQLite |

[Overview](https://github.com/logicencoder/elec-prices-bridge-overview) · [Live](https://logicencoder.com/european-electricity-monitor/)

### LE HSCR

![LE HSCR Bluetooth tab with 24 devices on the radar, heatmap, event log and device list (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-hscr-overview/074b0e57b09bb34b7d55ca02a8e81716bdc6b667/assets/le-hscr-bluetooth-desktop.png)

A single browser console for Bluetooth, Wi-Fi, satellite reception and USB, meant for authorised radio research on equipment and networks I own or may test.

It shows what the connected adapters and the tuner can see, keeps the history of what was seen and merges the logs of all radios into one stream. Bluetooth LE scans actively or passively and parses iBeacon and Eddystone advertisements; Wi-Fi scans in managed or monitor mode with a spectrum trace and waterfall; Wi-Fi capture saves handshakes as .pcap and hc22000 for my own networks; the satellite tuner scans transponders into a channel list, plays and records channels and analyses the transport stream; the USB view shows the device tree and can rescan or reset the host controllers when an adapter disappears. It runs in a Docker container with the adapters passed through, on my own network, without a login. The app is fully working and in use; the screenshot comes from a lab run with invented devices, because what my radios really hear is private.

| Layer | Technologies |
|---|---|
| Backend | Python with FastAPI, WebSocket and REST |
| Interface | One HTML page with JavaScript, canvas charts and draggable panels |
| Data | DuckDB session store |
| Radios | Bluetooth LE adapter, Wi-Fi adapter in managed or monitor mode, DVB-S tuner or SAT>IP |
| Packaging | Docker image based on Kali Linux, or a direct install on Ubuntu |

[Overview](https://github.com/logicencoder/le-hscr-overview)

### LE Media Player

![LE Media Player playing a synthetic demo track: Event horizon visualizer, waveform, transport, 20-band equalizer, playlist, visualizer gallery and the tuning panel](https://raw.githubusercontent.com/logicencoder/le-media-player-overview/5be2a204a92187109fcdec7aba1365635b15aad7/assets/le-media-player-desktop.png)

A test project: porting my browser-based audio-effects lab to Rust. I wanted to learn Rust, development, building and compiling, so I picked something I already understood.

A fast native Linux player for local audio and video and for URLs such as YouTube, with a Winamp-style playlist where files and whole folders can be dropped in. The effects rack has a 20-band equalizer with presets (Flat, Rock, Metal, Techno, Bass boost, Pop, Vocal, Classical), a pre-amp and loudness control, and the visualizers react to the live spectrum and a beat detector: bars, waveforms, particles, circular spectrum, a bass-driven orb, frequency rings and a cymatics plate. The screenshot shows a generated demo track; the player itself is fully working and installed on my own Linux desktop.

| Layer | Technologies |
|---|---|
| Language | Rust (2021 edition) |
| Audio | cpal output, ffmpeg decoding, rustfft analyser, lock-free ring buffers |
| DSP | Custom 20-band biquad equalizer, loudness normalizer, soft limiter, WSOLA time stretch |
| UI | egui / eframe (OpenGL), Slint, GTK4 — three frontends on one engine library |
| Integration | MPRIS over D-Bus (zbus), X11 and Wayland, .desktop entry, portable bundle |
| Online sources | yt-dlp |

[Overview](https://github.com/logicencoder/le-media-player-overview)

### WP Visitor Stats

![WP Visitor Stats dashboard in the dark admin theme with visit KPIs, visitor trends, new vs returning, traffic sources, top pages and a heat map of hours (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/wp-visitor-stats-plugin-overview/ea76a25370ac805110774f8bd830bef2f3e025b9/assets/wp-visitor-stats-dashboard-desktop.png)

The existing website-analytics solutions did not suit me, so I built my own the way I want to look at my site. It has things that are usually paid features elsewhere, and some that I wanted on top of that. It runs in production on logicencoder.com; the screenshot comes from a lab copy with invented data, because the real statistics are private.

Inside WordPress it shows how visitors reach the site and what they use: an overview of traffic, content reports, geographic and technology reports, campaigns, custom events, interaction heatmaps, live visitors, AI crawler and AI referral reports, a URL shortener, bot activity and ban management. Retention (180 days by default), excluded addresses and tracking options are configurable.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | JavaScript, HTML, CSS; MySQL |

[Overview](https://github.com/logicencoder/wp-visitor-stats-plugin-overview)

### CEX/DEX Arbitrage App

![CEX/DEX Arbitrage App: load pools, live stats, pool info and active coins on top, automatic trading with wallet, MEXC and Gate balances and trading rules beside the arbitrage scanner, and the sell and buy tables for ten trade sizes (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/cex-dex-arb-overview/2173abaa9a840da5ef55867cfba352064da510b0/assets/cex-dex-arbitrage-app-pool-discovery-arb-scanner-trading-rules.png)

One of my first big applications, a monolith of roughly twenty thousand lines. I used it to test how such a project can be taken apart into microservices, how to display a lot of different real-time data at once and how to automate trades by market criteria.

It compares the price of a token on MEXC and Gate with its price in Uniswap pools. Arbitrage tables show buying on the exchange and selling on the DEX and the reverse for several trade sizes, a scanner discovers candidate pairs and tests their pools, and live order books for MEXC and Gate.io, own and all trades and a TradingView chart sit beside the comparison. A manual swap panel trades through an MEV-protected route, with a readout of whether swapping is currently allowed.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Web3.py; MEXC, Gate, Uniswap; TradingView |

[Overview](https://github.com/logicencoder/cex-dex-arb-overview)

### Ethereum Chain Swap Monitor

![Ethereum Chain Swap Monitor with live swap alerts and saved quote tables](https://raw.githubusercontent.com/logicencoder/eth-chain-swaps-monitor-overview/d80cd5e26372a72edaf3ba752eb59a71bd98446e/assets/ethereum-chain-swap-monitor-desktop.png)

Another data-heavy build: following swaps on Ethereum as they happen means processing a large amount of data reliably in real time.

A Python process reads new Ethereum blocks and logs from a node, recognises swaps in 1,475 known pools (Uniswap V2 and V3, SushiSwap, ShibaSwap, DODO) and values them in dollars. The public page shows a live feed of the latest 60 swaps with expandable detail, saved buy and sell quote tables per pool, volume, buy and sell, top tokens, the biggest swaps and the 20 most active addresses with address search. Panels fold away and can be dragged into a new order, and a 3D Flow view draws the busiest routes.

| Layer | Technologies |
|---|---|
| Scanner | Python, SQLite, FastAPI, push-only WebSocket |
| Page | WordPress plugin (PHP), JavaScript, Chart.js, three.js |

[Overview](https://github.com/logicencoder/eth-chain-swaps-monitor-overview) · [Live](https://logicencoder.com/ethereum-chain-swap-monitor/)

### System Monitor App

![System Monitor App terminal dashboard with nine tabs, status line, CPU and RAM, processes, alerts, network, disks, services, GPU and temperatures](https://raw.githubusercontent.com/logicencoder/system-monitor-app-overview/26739aca6145e5ef378deeb5171140ce32c834fd/assets/system-monitor-app-desktop.png)

I did not want seven terminals open just to watch the hardware. I wanted to work more efficiently, so I put everything in one place.

A single terminal program (Textual and psutil) with a one-line status bar, nine tabs and panels for CPU with per-core load, memory and swap, processes, network rates and connections, every mounted disk with its I/O, systemd services, an NVIDIA GPU, temperature sensors and alerts from configurable thresholds. Slow sources are read in a background thread, so the screen never freezes, and a Settings window turns panels on or off and moves them between the two columns while the program runs.

| Layer | Technologies |
|---|---|
| Application | Python |
| Interface | Textual, Rich |
| System data | psutil |
| Configuration | YAML |
| Packaging | Nuitka one-file build for Linux x86_64 |

[Overview](https://github.com/logicencoder/system-monitor-app-overview)

### CFMS

![CFMS Overview: tunnel status above the hostname table with live state, HTTP code, connections, requests and errors (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/cfms-overview/06377d86f7b16d0644e64edc033cf00827dc86a4/assets/cfms-desktop.png)

My Cloudflare console: one dashboard for the tunnel that publishes my services and for the zone around it, so an access problem is checked and fixed in one place. It runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private.

The Overview shows every hostname the tunnel serves with a live check, HTTP code and connections; endpoints are added through a YAML preview and every config write is backed up first. The zone side covers DNS records, all rule types on one Rules & Firewall screen, security events, a live test and trace, cache purge, traffic analytics and SSL/TLS settings, and the tunnel service can be started, stopped and reloaded from the header.

| Layer | Technologies |
|---|---|
| Type | Web application |
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Cloudflare API; WebSockets |

[Overview](https://github.com/logicencoder/cfms-overview)

### Russian DC Observatory

![Russian DC Observatory overview of blocked services inside Russia with provider and test data](https://raw.githubusercontent.com/logicencoder/russian-dc-observatory-monitor-overview/0fea6100755defa17788bfe7446e08f3a5106630/assets/russian-dc-observatory-desktop.png)

A research workspace for comparing evidence about Russian Internet connectivity, where sources and uncertainty stay visible and a missing observation is never treated as proof of an outage.

The overview brings service observations, network incidents, traffic context and source freshness together; Services groups provider components, incident references and maintenance; Access shows website-access measurement samples and their coverage; facility and map views explore the infrastructure geographically; and watchlists with an in-app change feed follow the sites and components you care about.

| Layer | Technologies |
|---|---|
| Application | Python; SQLite |
| Dashboard | JavaScript; HTML; CSS; SVG |
| Administration | WordPress; PHP |

[Overview](https://github.com/logicencoder/russian-dc-observatory-monitor-overview) · [Live](https://logicencoder.com/russian-dc-observatory/)

### Air Quality Slovakia

![Air Quality Slovakia overview with the national median index, stations and regions](https://raw.githubusercontent.com/logicencoder/air-quality-slovakia-bridge-overview/2321efcbef0bcf2e2b15cfc1fa066f8a3bd2d2d9/assets/air-quality-slovakia-desktop.png)

Air quality in Slovakia from the national monitoring network, with the source and the age of each number visible.

Eight views show where the air is clean, where it is not and how that changed. The overview compares the national median with the last 7 and 30 days, the map colours all 52 SHMU stations by class on the outline of Slovakia, the station table filters by class and region, the pollutant view sets each station against the WHO guideline, a four-day CAMS model forecast covers every region, history looks back 30 days, and a health view turns the class into advice. Citizen sensors and the model are labelled and kept apart from the official data. Data refreshes every hour.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Data collection | Python worker that polls the public SHMU data once an hour, plus the CAMS model forecast (Open-Meteo) and Sensor.Community citizen sensors |
| History | SQLite with one reading per station and hour, source revisions merged into the existing record |
| Delivery | REST ingest with an API key into a WordPress plugin written in PHP |
| Interface | JavaScript single-page board with eight views, Slovak and English |
| Map | SVG outline of Slovakia with region borders (Natural Earth) and an optional terrain layer |
| Charts | Lightweight in-house chart script |

[Overview](https://github.com/logicencoder/air-quality-slovakia-bridge-overview) · [Live](https://logicencoder.com/air-quality-slovakia/)

### Awair Monitor Dashboard

![Awair Monitor Dashboard with the air score, main metrics and 24-hour trend](https://raw.githubusercontent.com/logicencoder/le-awair-monitor-dashboard-overview/d5a614de123c245761f89db6dbcd25a4feb4d33e/assets/awair-monitor-dashboard-desktop.png)

Nothing like this existed: the manufacturer only offers a complicated cloud route. I found that the device has a local API, so I built my own dashboard in the browser.

A score gauge and cards for temperature, humidity and the other air-quality values the device reports are read live, with trend charts and score history, daily, trends and correlations views and the device uptime. History lives in a local SQLite database and can be exported as CSV or JSON. There are two visual styles (Aurora and Nexus), English and Slovak interfaces and notifications through a webhook or ntfy.

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Interface | Svelte 5, SvelteKit, Chart.js |
| Data | SQLite history and daily statistics |
| Integrations | Awair Element local API, webhook, ntfy |

[Overview](https://github.com/logicencoder/le-awair-monitor-dashboard-overview)

### LE SEO

![LE SEO console overview with counters, pages to look at first, findings by type and data freshness (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-seo-plugin-overview/9c28a750ce131ea0ccb38180c980d204eeae6084/assets/le-seo-overview.png)

The SEO plugin of my own site, written to replace Rank Math: titles and descriptions, robots and canonical tags, Open Graph and JSON-LD, redirects, a 404 monitor, XML sitemaps and `llms.txt`, with a console that shows what search engines and AI assistants actually see. It runs on logicencoder.com; the screenshots come from a lab copy with invented data, because the real data is private.

The console has thirteen views. Besides fixing titles, descriptions and redirects page by page, it shows Google Search Console and Bing numbers with pages and queries losing traffic, visits from AI assistants, content weak spots such as orphan pages and images without alt text, and a scheduled check of every page; Python workers collect the outside data and push it to the plugin.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin with Python workers |
| Application | PHP, WordPress; Python |
| Supporting technologies | JavaScript, CSS; Google Search Console and Bing Webmaster APIs; JSON-LD, IndexNow |

[Overview](https://github.com/logicencoder/le-seo-plugin-overview)

### LE Settings

![LE Settings status tab with site feature and Telegram alert toggles and site information (local test site)](https://raw.githubusercontent.com/logicencoder/le-settings-plugin-overview/2cd0a4cd2bb88d25f76a9198d7f85e90a81fe379/assets/le-settings-status-desktop.png)

A test bed for managing my own WordPress site from one console: protection and security features, and notifications to me when something happens.

The console has eight tabs. Status shows every feature and alert as an ON or OFF switch; Telegram picks which security, content and system events reach me, and Telegram Log shows every delivery with local DB-IP geolocation; Protection covers brute-force lockouts that grow with repeated failures, IP whitelist and blacklist, a honeypot field, security headers, sessions, maintenance mode and update control; SEO & Bots and Redirects manage the homepage description, crawler allow rules in robots.txt and path redirects (or 410 Gone); the Security Log and a Debug tab show what happened.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript; Telegram Bot API; DB-IP Lite |

[Overview](https://github.com/logicencoder/le-settings-plugin-overview)

### Logic Encoder Enhanced Theme

![Logic Encoder Enhanced Theme on the live home page in the dark scheme](https://raw.githubusercontent.com/logicencoder/logic-encoder-theme-overview/c5462f7ba73b40ce3c39319f07035c884daa83c3/assets/logic-encoder-theme-home-desktop.png)

The WordPress theme behind logicencoder.com.

A dark technical design with a homepage built from sections whose text, colours and fonts can all be changed in the WordPress Customizer instead of in template files: hero, approach, capabilities, applications, blog teaser, stack, about and call to action. An App Manager page maintains the application catalogue in place, templates cover sign-in, password reset, email verification and account pages, and shortcodes show content only to logged-in users, a role or a membership level.

| Layer | Technologies |
|---|---|
| Type | WordPress theme |
| Theme | PHP and WordPress template hierarchy with Customizer API settings |
| Front end | HTML, CSS and JavaScript, with effects that can be switched off |
| Administration | A custom application manager and custom list screens for pages and posts |
| Verification | Playwright end-to-end tests |

[Overview](https://github.com/logicencoder/logic-encoder-theme-overview) · [Live](https://logicencoder.com/)

## Prototypes, skeletons and unfinished work

These are skeletons, prototypes and work in progress. They are listed so it is clear what is unfinished; some of them run publicly, none is a finished product.

### LE Auto Record

![LE Auto Record setup screen on an OpenPLi receiver (lab render from the plugin's skin and defaults)](https://raw.githubusercontent.com/logicencoder/le-auto-record-overview/f74bb78c8523af7c2bb943d33f590fb44695ddc6/assets/le-auto-record-setup.png)

A plugin for satellite and cable receivers running OpenPLi (Enigma2): every programme watched for at least 10 minutes is saved as a normal recording in the movie folder, one file per programme, without setting a timer. The screenshot is a lab render; the plugin itself is fully working and was tested on a real VU+ Duo4K SE.

| Layer | Technologies |
|---|---|
| Receiver platform | Enigma2 on OpenPLi, with its configuration and on-screen list screens |
| Plugin | Python, using the receiver's timeshift buffer, EPG and timers |
| Recording and storage | MPEG transport stream files, local disk or CIFS network share |

[Overview](https://github.com/logicencoder/le-auto-record-overview)

### Logic Encoder Login System

![Logic Encoder Login System sign-in page with Sign in and Create account tabs next to the site's brand panel](https://raw.githubusercontent.com/logicencoder/logicencoder-login-system-plugin-overview/2ce17cad179e5d9900195839eb92b4d6570ba630/assets/logicencoder-login-system-desktop.png)

The plugin behind the member accounts of logicencoder.com: its own pages for sign-in, registration, email verification and password reset, limits on login attempts, articles and downloads for members only, and a member list, email templates and an email log for the administrator.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript |

[Overview](https://github.com/logicencoder/logicencoder-login-system-plugin-overview) · [Live](https://logicencoder.com/login/)

### Application boilerplates

Starting skeletons I reuse for new projects: chain monitors, FastAPI real-time services, operator web apps, product pairs, Telegram mini apps, terminal dashboards, service-manager services and WordPress plugins.

| Layer | Technologies |
|---|---|
| Languages | Python, JavaScript, PHP |
| Patterns | Chain monitors, FastAPI real-time services, operator web apps, product pairs, Telegram mini apps, terminal dashboards, service-manager services, WordPress plugins |

## In short

In short: real-time data and exchange tooling, blockchain monitoring, media processing, native desktop software, WordPress plugins and web applications, hardware and driver work, and the tools that keep it all running. Each project is a place where I learned how something works.

---

Retired components, deployment backups, shared libraries, supporting services and utilities are kept in their own repositories and are not listed here.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
