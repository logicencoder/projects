# Logic Encoder — Projects

I am a hobbyist coder and software architect, curious how things work under the surface. This page collects what I have built: applications, WordPress plugins and a theme, dashboards, tools, experiments and engineering notes. They are in very different stages. The public ones are listed at https://logicencoder.com/applications/; others are tools I use myself, test projects to learn a technology, prototypes or unfinished work. They are ordered by importance, with links to the smaller ones at the end.

A lot of what I build exists because the tool I needed did not exist or did not fit the way I work, so I made it. I like to build something working from nothing, watch it handle real data and improve it from what I see. Much of it is data-intensive and real-time: ingesting live feeds, normalising, aggregating, caching and presenting them so that they are useful.

The technology listed with each project is not a limit; I use whatever a project requires. So far that has been Python (FastAPI, asyncio), Node.js (Fastify), JavaScript and TypeScript with React, Vite and Svelte, PHP and WordPress (plugins and a theme), and Rust, C# and C++ for native software. For data I have used SQLite, PostgreSQL, DuckDB and MySQL plus in-memory caches, WebSockets and Server-Sent Events for live updates, Three.js, Globe.gl and Chart.js for graphics, Docker and systemd for running things, Web3 tooling for blockchain, and Playwright, Whisper, PyTorch, FFmpeg and Remotion for testing and media. Most entries say why I built the project; what each one does in detail, the screenshots and the technology are in the linked overview. The code itself is private.

[Website](https://logicencoder.com) · [Applications on the site](https://logicencoder.com/applications/) · [About](https://logicencoder.com/about/) · [Contact](https://logicencoder.com/contact/)

## Applications

### Universal Service Manager

![Universal Service Manager services as cards with CPU and memory curves, ports, restarts and controls (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/universal-service-manager-overview/683f6d4f28fb68f41549c66f5abce2f4333fef60/assets/universal-service-manager-services.png)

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

[Overview](https://github.com/logicencoder/le-crypto-app-store-overview) · [Live](https://logicencoder.com/app/) · [In Telegram](https://t.me/v52cfgr5452dbot/cryptoshop)

### Military Flights Monitor

![Military Flights Monitor live map over Europe with military aircraft, flight paths and the contacts list](https://raw.githubusercontent.com/logicencoder/military-flights-monitor-bridge-overview/d63e8497cc6a2620b4f5c4cc59da952a2c658332/assets/military-flights-monitor-live-map-europe-dark.png)

Public ADS-B observations of military aircraft on a live map with four basemaps and replay, a searchable board, and views for activity, regions, missions, signal, intel and history.

The page has a live map with trails and a density layer, a contact card with a 1 to 10 interest score and its reasons, a board that sorts, filters and exports to CSV, 48-hour activity charts and an intel view with special missions, close pairs and new airframes. It is placed with one shortcode.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Worker | Python, SQLite, ClickHouse |
| Plugin | PHP and WordPress, shortcode |
| Interface | JavaScript, MapLibre GL JS, SVG charts |

[Overview](https://github.com/logicencoder/military-flights-monitor-bridge-overview) · [Live](https://logicencoder.com/military-flight-tracker/)

### Security Orchestrator

![Security Orchestrator overview with threat posture, open findings by severity, devices to look at first, event ticker and intel feeds (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/security-orchestrator-overview/5fa00a14a3b2a171d045c14f43a32755a8157b74/assets/security-orchestrator-overview.png)

A self-hosted, defensive vulnerability-management console for my own network and websites. It finds the devices on the networks it is allowed to scan, lists their services and installed packages, matches them against a local copy of public vulnerability databases (NVD, CISA KEV, EPSS, OSV, Exploit-DB, Ubuntu and Debian trackers), and helps to fix what it finds. It checks my websites too. It runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private; the earlier Red-Team Lite project was merged into it.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, SQLite |
| Supporting technologies | Nmap and other Kali tools; JavaScript single-page console with Server-Sent Events |

[Overview](https://github.com/logicencoder/security-orchestrator-overview)

### System Monitor App

![System Monitor App terminal dashboard with nine tabs, status line, CPU and RAM, processes, alerts, network, disks, services, GPU and temperatures](https://raw.githubusercontent.com/logicencoder/system-monitor-app-overview/9dee5528bd423e275a3178e9c86c7c19884e88d5/assets/system-monitor-app-desktop.png)

I did not want seven terminals open just to watch the hardware. I wanted to work more efficiently, so I put everything in one place.

A single terminal program (Textual and psutil) with a one-line status bar, nine tabs and panels for CPU with per-core load, memory and swap, processes, network rates and connections, every mounted disk with its I/O, systemd services, an NVIDIA GPU, temperature sensors and alerts from configurable thresholds. The screen never freezes, and a Settings window turns panels on or off and moves them between the two columns while the program runs.

| Layer | Technologies |
|---|---|
| Application | Python |
| Interface | Textual, Rich |
| System data | psutil |
| Configuration | YAML |
| Packaging | Nuitka one-file build for Linux x86_64 |

[Overview](https://github.com/logicencoder/system-monitor-app-overview)

### LE Pulse

![LE Pulse console, Overview screen: summary tiles above 52 monitors, next to open incidents, response times and recent alerts (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-pulse-overview/8c2e2fcbd42566762ceece2aac8940d5d9603b5a/assets/le-pulse-overview.png)

My own monitoring system: one tool that answers both "is it down" and "why" for my services and a handful of hosts. It runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private.

It checks websites, ports, DNS names, certificates, domains, mail servers, databases, cron jobs and pages in a headless browser, opens an incident when a check keeps failing, alerts me on Telegram, a webhook or e-mail and publishes a status page. A small agent adds host metrics, logs, containers and processes, and the same console shows traces, application errors, real-user page speed and dashboards with SQL panels.

| Layer | Technologies |
|---|---|
| Type | Server and host agent with a web console |
| Application | Rust, axum, tokio |
| Supporting technologies | SQLite, ClickHouse; HTML, CSS, JavaScript; eBPF, OpenTelemetry |

[Overview](https://github.com/logicencoder/le-pulse-overview)

### Ethereum Gas Tracker

![Ethereum Gas Tracker live app with gas price history, network statistics, fee calculator and hourly heatmap](https://raw.githubusercontent.com/logicencoder/ethereum-gas-tracker-plugin-overview/852903f17a10c1e80773640e231c168a286a6046/assets/ethereum-gas-tracker-desktop.png)

Other gas trackers did not have everything I wanted, so I built my own. It runs publicly on my site and was also a test bed for server-side rendering and search-engine optimisation.

Every new block becomes three send tiers (economical, standard and faster inclusion) with fee estimates that follow the EIP-1559 base and priority fee, plus a congestion index and a spike score. History charts and a weekly heatmap show when fees are usually low or high. A fee calculator multiplies a gas limit, chosen from presets for common actions or typed by hand, by a live tier or a custom price and shows the cost in ether and dollars, and alerts warn when a chosen level is reached. Eleven dedicated pages explain the numbers.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, JavaScript; Chart.js and Tailwind CSS (both loaded from a public CDN); Ethereum |

[Overview](https://github.com/logicencoder/ethereum-gas-tracker-plugin-overview) · [Live](https://logicencoder.com/ethereum-gas-tracker/)

### LE HSCR

![LE HSCR Bluetooth tab with 24 devices on the radar, heatmap, event log and device list (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-hscr-overview/a20f9a216917449aec809c462b4138ccc05134ae/assets/le-hscr-bluetooth-desktop.png)

This one started from curiosity: I wanted to know what is around me. It is a single browser console for Bluetooth, Wi-Fi, satellite reception and USB, meant for authorised radio research on equipment and networks I own or may test.

It shows what the connected adapters and the tuner can see, keeps the history of what was seen and merges the logs of all radios into one stream. Bluetooth LE scans actively or passively and parses iBeacon and Eddystone advertisements; Wi-Fi scans in managed or monitor mode with a spectrum trace and waterfall; Wi-Fi capture saves handshakes as .pcap and hc22000 for my own networks; the satellite tuner scans transponders into a channel list, plays and records channels and analyses the transport stream; the USB view shows the device tree and can rescan or reset the host controllers when an adapter disappears. The app is real and runs with real adapters; the screenshot comes from a lab run with invented devices, because what my radios really hear is private.

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, WebSocket |
| Interface | JavaScript, canvas charts |
| Data | DuckDB |
| Radios | Bluetooth LE adapter, Wi-Fi adapter in managed or monitor mode, DVB-S tuner or SAT>IP |
| Packaging | Docker, Kali Linux or Ubuntu |

[Overview](https://github.com/logicencoder/le-hscr-overview)

### Le Sound Normalizer

![Le Sound Normalizer in three looks side by side: cyan dark, green dark and cyan light, with meters, compressor, oscilloscope, spectrum and 17-band equalizer](https://raw.githubusercontent.com/logicencoder/le-sound-normalizer-overview/fa6a08fbc420db5ead4943959f7c97361260b9d1/assets/le-sound-normalizer-three-themes.png)

Watching films, the jump from quiet dialogue to a loud action scene meant reaching for the volume again and again, which is annoying. I built a normalizer for that. It was also my test of building, compiling and packaging an application for Windows, because most of what I write targets Linux.

You choose a loudness ceiling and how firmly loud material is pulled toward quiet material, with a full compressor (threshold, ratio, attack, release, output) or the quick Soft, Balanced and NMS buttons, and films, series and games stay at one comfortable level. A controller window sits beside a native audio component in the Windows shared-mode audio path, so it works with ordinary players (exclusive-mode and passthrough audio bypass it). It offers LED meters, per-speaker trims, a live spectrum and oscilloscope, either a simple bass, middle and treble control or a 17-band graphic equalizer, presets you save yourself, and green and cyan palettes in light or dark.

| Layer | Technologies |
|---|---|
| Controller | C#, Windows Forms, .NET Framework 4.8 |
| Audio component | C++, Windows audio processing object (APO) |
| Audio libraries | WASAPI, NAudio |
| Sound processing | Limiter, compressor, tone and graphic equalizer, 1 to 8 channels |
| Packaging | One setup program |

[Overview](https://github.com/logicencoder/le-sound-normalizer-overview)

### LE Failover Monitor

![LE Failover Monitor Stats: uptime strip of every worker, response times, machine load and the list of changes (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-failover-monitor-overview/076e473e864c4898681fa58765aea6aee5025142/assets/le-failover-monitor-stats.png)

I run the same applications on two machines, a main one and a backup, and this page tells me whether the backup would really take over. It runs around the clock on my own servers; the screenshots come from a lab copy with invented data, because the real data is private.

For every pair of workers it shows whether the backup runs, how old its data is and whether it is carrying the application right now. It lists every change and keeps uptime, takeovers and response times for the last 7 days.

| Layer | Technologies |
|---|---|
| Type | Monitoring server with a web page |
| Application | Python |
| Supporting technologies | SQLite; HTML, CSS, JavaScript, SVG |

[Overview](https://github.com/logicencoder/le-failover-monitor-overview)

### Le DVBS Viewer

![Le DVBS Viewer with a free station from Astra 28.2E: station list, live picture with the infobar, timeshift slider and signal bars](https://raw.githubusercontent.com/logicencoder/le-dvbs-viewer-overview/f8fbe48ffc65c8664509c1e5b82803fd09477208/assets/le-dvbs-viewer-live-station.png)

One of the projects I wanted to do for a long time. I found nothing like it for Linux, so I made it myself.

It is a desktop program for satellite TV and radio over DVB-S and DVB-S2, from a USB tuner or a SAT>IP server: live TV and radio, timeshift, recording, EPG, teletext, a transponder analyzer, signal analysis and setup of a dish with a motor in one window. It also has a web interface and its own Android app. It is fully working and in use on my own Linux receiver computer, where the screenshot comes from.

| Layer | Technologies |
|---|---|
| Application | Rust, GTK 4 |
| Phone app | Kotlin, Jetpack Compose |
| Playback | GStreamer, NVIDIA NVDEC |
| Tuner access | Linux DVB API, SAT>IP |
| Standards | MPEG-TS, DVB service information, teletext, DVB subtitles |
| Platform | Linux, Android |

[Overview](https://github.com/logicencoder/le-dvbs-viewer-overview)

### WP Visitor Stats

![WP Visitor Stats dashboard in the dark admin theme with visit KPIs, visitor trends, new vs returning, traffic sources, top pages and a heat map of hours (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/wp-visitor-stats-plugin-overview/0a6e8457c90697f4412023ee8490aa99802e64ea/assets/wp-visitor-stats-dashboard-desktop.png)

The existing website-analytics solutions did not suit me, so I built my own the way I want to look at my site. It has things that are usually paid features elsewhere, and some that I wanted on top of that. It runs in production on logicencoder.com; the screenshot comes from a lab copy with invented data, because the real statistics are private.

Inside WordPress it shows how visitors reach the site and what they use: an overview of traffic, content reports, geographic and technology reports, campaigns, custom events, interaction heatmaps, live visitors, AI crawler and AI referral reports, a URL shortener, bot activity and ban management. How long the data stay and what is counted is up to you.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | JavaScript, HTML, CSS; MySQL |

[Overview](https://github.com/logicencoder/wp-visitor-stats-plugin-overview)

### European Electricity Monitor

![European Electricity Monitor map: bidding zones of Europe coloured from cheap to expensive](https://raw.githubusercontent.com/logicencoder/elec-prices-bridge-overview/b675d9a7356eb1e5822c818ca9c801cc3bf00e4d/assets/european-electricity-monitor-map-desktop.png)

I was trying out how to build a wrapper around publicly available data, and this is one of the two I made: the electricity market of Europe, zone by zone. It has hourly day-ahead prices, demand, generation by fuel, cross-border flows, installed capacity and imbalance prices, from the ENTSO-E Transparency Platform. The map colours each zone from cheap to expensive, the heatmap finds the cheapest hours, and the statistics compare markets and months. Power system puts generation by fuel, consumption, export and price of one country together, and compares what each country runs on.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Core stack | Python; PHP; WordPress; JavaScript; SQLite |

[Overview](https://github.com/logicencoder/elec-prices-bridge-overview) · [Live](https://logicencoder.com/european-electricity-monitor/)

### Russian DC Observatory

![Russian DC Observatory overview of blocked services inside Russia with provider and test data](https://raw.githubusercontent.com/logicencoder/russian-dc-observatory-monitor-overview/7821fdea1437dcc09380d77ee91d818a03246afc/assets/russian-dc-observatory-desktop.png)

Is a service in Russia down, is it blocked, or is somebody only complaining? This is a research workspace for comparing what is known about it. The sources stay visible and a missing observation is never treated as proof of an outage.

You see which of 14 services are likely blocked inside Russia, what 13 providers say about their own incidents, a map of 61 data centre facilities, and how the Internet of the whole country is doing by access tests, traffic and routing.

| Layer | Technologies |
|---|---|
| Data collection | Python; SQLite |
| Public page | WordPress plugin in PHP; JavaScript; HTML; CSS; SVG |

[Overview](https://github.com/logicencoder/russian-dc-observatory-monitor-overview) · [Live](https://logicencoder.com/russian-dc-observatory/)

### CVE Exploit Tracker

![CVE Exploit Tracker overview: KEV catalogue counters, the vulnerabilities to patch first, overdue KEV deadlines and KEV additions per week](https://raw.githubusercontent.com/logicencoder/cve-exploit-tracker-overview/5a3589c34e50899bab6f79f405caeaaa055bb01b/assets/cve-exploit-tracker-desktop.png)

Exploited vulnerabilities from public records (the CISA KEV catalogue and recent NVD publications) in a searchable digest, with the vulnerabilities to patch first and overdue KEV deadlines.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Data | CISA KEV catalogue, NVD, FIRST EPSS |
| Worker | Python, SQLite |

[Overview](https://github.com/logicencoder/cve-exploit-tracker-overview) · [Live](https://logicencoder.com/cve-exploit-tracker/)

### Celestial Lab

![Celestial Lab space overview: the main number of every module, the world now and the closest events](https://raw.githubusercontent.com/logicencoder/celestial-lab-plugin-overview/dd37f146eca58a2c209ba5672118de67f21320d0/assets/celestial-lab-desktop.jpg)

Mostly a fun project: I am an astronomy fan, and I wanted one place where I can look at space instead of many separate archives.

Ten modules and a Space overview page share one workspace. Earth observation has earthquakes, fires seen from satellites, industrial fires, sea ice, clouds and a day-and-night globe. Satellites follows the CelesTrak catalogue on a live 3D globe, predicts the passes over your place and watches which orbits are falling. People in space says who is on the ISS and Tiangong and what the stations fly over now. Moon counts phases, eclipses and distances itself. Space weather and Sun cover the Kp index, the aurora, the solar wind, the active regions and the flares. Then there are launches with their pads and rockets, asteroids and fireballs, exoplanets on a map of the galaxy, and a 3D Gallery where rockets, ships and probes stand next to each other at one scale. Every map and globe can be turned and zoomed.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | WordPress, PHP, JavaScript, HTML, CSS |
| Interactive visualization | Three.js, satellite.js, WebGL |
| Data collection | Python |

[Overview](https://github.com/logicencoder/celestial-lab-plugin-overview) · [Live](https://logicencoder.com/celestial-lab/)

### LE Karaoke Studio

![LE Karaoke Studio, Audio Effects Lab playing a song from a playlist: the Circular mirror visualizer moves with the music above the waveform and the 20-band equalizer, beside the grid of effects and the settings of the chosen one](https://raw.githubusercontent.com/logicencoder/le-karaoke-studio-overview/fe839d6d6f6fe0f06aa94370bdb5bbabdf9e23ce/assets/le-karaoke-studio-audio-effects.png)

I was curious how the applications that add subtitles to a video are made, so I started to take the idea apart. That was reverse engineering, and step by step I kept adding more multimedia features. The audio-effects lab came from something I had wanted for years: building effects for music myself.

It is one web application with separate workspaces: Studio (transcribe, edit lines, style and render), an audio effects lab with 68 visualizers, a video effects lab with 87 overlays, context prompts, a video editor, a downloader, vocal and stem separation with 14 models, a hardware panel and settings. Clips can be processed one by one or in batches, from source file to finished video. It runs on my own computer; transcription uses the CPU or an optional GPU render node. It is fully working and deployed there; the screenshot shows it in real use.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | React, TypeScript; faster-whisper, Parakeet, PyTorch; FFmpeg, Remotion, HyperFrames; yt-dlp |

[Overview](https://github.com/logicencoder/le-karaoke-studio-overview)

### Logic Encoder Work Brain

![Logic Encoder Work Brain 3D knowledge graph with notes, sources and connections](https://raw.githubusercontent.com/logicencoder/second-brain-overview/7170531367ce793cfdf3414590497d7927f592e3/assets/work-brain-3d-desktop.png)

My work is spread over dozens of projects, notes and decisions. Based on Andrej Karpathy's idea of an LLM-maintained wiki and the 3D brain application from Nate Herk's AIS-OS, I built a personal knowledge system so that I can work more efficiently. It really does improve my work; I have checked that myself.

Notes become points of an explorable 3D graph, coloured by kind (work knowledge, projects, skills, source documents, drafts) with the links between them as lines. Source documents stay unchanged, and the assistant writes synthesis pages that cite them, record contradictions and keep a dated history. When I ask something, the AI answers from my own checked notes. Reusable working methods are kept as skills, and a control panel shows the health of the wiki and of the services behind it. It runs on my own server every day; the workspace screenshots in the overview come from a lab copy with invented data, because my notes are private.

| Layer | Technologies |
|---|---|
| Knowledge store | Markdown, Git |
| Tooling | Python |
| 3D graph | Node.js, WebGL |
| Workspace | Python, JavaScript |
| Model access | OpenRouter, OpenAI and Anthropic APIs |

[Overview](https://github.com/logicencoder/second-brain-overview)

### Rocinante

![Rocinante, Nav and Tactical: sensor grid with 18 contacts, encounter forecast, 3D solar system map, contact list, velocity, acceleration and drive histories, sensor array and system log](https://raw.githubusercontent.com/logicencoder/roci-command-center-overview/beb51a543d7961e32911de7eb11f001361b30d76/assets/rocinante-desktop.png)

A fictional ship command deck that I built to show a visual style I can deploy to other applications: dense, instrument-like panels, 3D scenes and live-moving data.

You can operate it: a command deck for a fictional light frigate with three sections (Nav & Tactical, Ship & Crew, Comms & Sensors) and four scenarios (Cruise, High-G Burn, Emergency, Comms Interference) that pull thrust, heat, power shares and signal quality toward new targets. Nav & Tactical has a 3D solar system with nine bodies, a sensor grid with 18 contacts in three threat levels and an encounter forecast with closest-approach warnings. Ship & Crew shows the 3D hull with a deck-plan cutaway, six shield sectors and a five-branch power network that always totals 100 %. Comms & Sensors has five radio channels, six antennas and an advanced sensor view with EM, thermal and gravity bands. Panels are resizable and remember their sizes. Every reading is simulated in the browser; nothing is real telemetry.

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, HTML and CSS with Tailwind utility classes |
| 3D and charts | Three.js, canvas, SVG, Recharts |
| Build | Vite, WordPress |

[Overview](https://github.com/logicencoder/roci-command-center-overview) · [Live](https://logicencoder.com/rocinante/)

### Air Quality Slovakia

![Air Quality Slovakia map with the terrain of Slovakia and the stations coloured by class](https://raw.githubusercontent.com/logicencoder/air-quality-slovakia-bridge-overview/e5783104fbbe30763cf355cb34b1222d94e167d9/assets/air-quality-slovakia-terrain-map-desktop.png)

The second of my two wrappers around publicly available data: the air in Slovakia from the national monitoring network, with the source and the age of each number visible.

In eight views you see where the air is clean, where it is not and how that changed. The overview compares the national median with the last 7 and 30 days, the map colours all 53 SHMU stations by class over plain Slovakia or its mountains, the station table filters by class and region, the pollutant view sets each station against the WHO guideline, a four-day CAMS model forecast covers every region, history looks back 30 days, and a health view turns the class into advice. Citizen sensors and the model are labelled and kept apart from the official data. Data refreshes every hour.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Data | SHMU public data, CAMS model forecast (Open-Meteo), Sensor.Community citizen sensors |
| Worker | Python, SQLite |
| Delivery | WordPress plugin in PHP |
| Interface | JavaScript, Slovak and English |
| Map | SVG, Natural Earth, AWS Terrain Tiles |
| Charts | JavaScript, SVG |

[Overview](https://github.com/logicencoder/air-quality-slovakia-bridge-overview) · [Live](https://logicencoder.com/air-quality-slovakia/)

### MEXC Live Trading Stats

![MEXC Live Trading Stats, Overview of BTC/USDT: last price, change, volume, trades, net flow and bot score, price range and volume split](https://raw.githubusercontent.com/logicencoder/mexc-live-stats-plugin-overview/67f5943f16e4c3c49ce63e790550c5dea0e20c51/assets/mexc-live-stats-pair-overview.png)

A test of optimisation: processing a lot of real-time data, aggregating it and drawing it for many visitors at once without wasting resources. There is also an app of the same kind for the Gate exchange: [Gate Live Stats](https://logicencoder.com/gate-app/).

A visitor picks one of about 1,100 MEXC USDT spot pairs and sees its price, 24-hour statistics, buy and sell order flow, trade sizes, liquidity (spread and the cost of a $10K or $100K market buy), a bot-activity score, the usual day by hour, how MEXC prices compare with Gate, and a live tape of trades with TXT, CSV and JSON export. Market-wide views list unusual volume against the last 7 days and the share of pairs that saw more buying than selling. Trades arrive live, and each pair has a page of its own that search engines can read too.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin with a Python data service |
| Application | PHP, WordPress; Python, FastAPI, PostgreSQL |
| Supporting technologies | JavaScript with own SVG charts; MEXC public market streams; WebSockets, MessagePack |

[Overview](https://github.com/logicencoder/mexc-live-stats-plugin-overview) · [Live](https://logicencoder.com/mexc-app/)

### MEXC Trading App

![MEXC Trading App trading desk: bot panel with five modes, BTCUSDT chart, order book, deposits, balances of nine assets and the live trade tape (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/mexc_trading_app-overview/e42023c3d34c6aff55853c414533e1ffdd446e83/assets/mexc-trading-app-desktop-demo.png)

Building my own trading interface with bots, completely from the ground up, was a dream of mine for many years. I wanted full control over how I trade, with manual trading and automation in one workstation that I understand to the last detail.

It is a configurable trading desk: panels can be moved, resized and collapsed, and the layout saved and reset, around a chart, the order book with depth, a live trades tape, balances and a trading panel with size shortcuts. The bot panel offers five modes: Instant Execution, Grid Limit Orders, Step Re-entry Ladder, Front of Book and Scheduled Exact. A multi-bot workspace, performance information, system statistics and debug logs help me follow and investigate what the bots do. It is fully working and deployed on my own server; the screenshots come from a lab copy with invented account data, because the real data is private.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; MEXC; TradingView; WebSockets |

[Overview](https://github.com/logicencoder/mexc_trading_app-overview)

### CEX/DEX Arbitrage App

![CEX/DEX Arbitrage App: load pools, live stats, pool info and active coins on top, automatic trading with wallet, MEXC and Gate balances and trading rules beside the arbitrage scanner, and the sell and buy tables for ten trade sizes (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/cex-dex-arb-overview/f8172d8a2c64e82ad420d7e29b5cd3c1718b7099/assets/cex-dex-arbitrage-app-pool-discovery-arb-scanner-trading-rules.png)

One of my first big applications, a monolith of roughly twenty thousand lines. I used it to test how such a project can be taken apart into microservices, how to display a lot of different real-time data at once and how to automate trades by market criteria.

It compares the price of a token on MEXC and Gate with its price in Uniswap pools. Arbitrage tables show buying on the exchange and selling on the DEX and the reverse for several trade sizes, a scanner discovers candidate pairs and tests their pools, and live order books for MEXC and Gate.io, own and all trades and a TradingView chart sit beside the comparison. A manual swap panel is there for trading by hand.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Web3.py; MEXC, Gate, Uniswap; TradingView |

[Overview](https://github.com/logicencoder/cex-dex-arb-overview)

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
| Sat>IP server | minisatip |
| Host | Ubuntu 24.04 LTS, kernel 6.8 (tested); Windows clients consume via Sat>IP |
| Clients | DVBViewer, TransEdit, VLC, ffprobe |

[Overview](https://github.com/logicencoder/technisat-skystar-usb-2-hd-ci-satip)

### LE SEO

![LE SEO console overview with counters, pages to look at first, findings by type and data freshness (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/le-seo-plugin-overview/cdfb433c036eb253c398fe980c72eb151575fd27/assets/le-seo-overview.png)

My SEO testing stuff, on my own site. It is a WordPress plugin written to replace Rank Math: titles and descriptions, robots and canonical tags, Open Graph and JSON-LD, redirects, a 404 monitor, XML sitemaps and `llms.txt`, with a console that shows what search engines and AI assistants actually see. It runs on logicencoder.com; the screenshots come from a lab copy with invented data, because the real data is private.

The console has thirteen views. Besides fixing titles, descriptions and redirects page by page, it shows Google Search Console and Bing numbers with pages and queries losing traffic, visits from AI assistants, content weak spots such as orphan pages and images without alt text, and a scheduled check of every page.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress; Python |
| Supporting technologies | JavaScript, CSS; Google Search Console and Bing Webmaster APIs; JSON-LD, IndexNow |

[Overview](https://github.com/logicencoder/le-seo-plugin-overview)

### CFMS

![CFMS Overview: tunnel status above the hostname table with live state, HTTP code, connections, requests and errors (lab copy, invented data)](https://raw.githubusercontent.com/logicencoder/cfms-overview/daee9da7ee8e6466664c4808eb61d289547af2fa/assets/cfms-desktop.png)

My connector to Cloudflare, so that I don't have to set things up by hand. For example, I do my tunnels through it automatically. It is one dashboard for the tunnel that publishes my services and for the zone around it, and it runs around the clock on my own server; the screenshots come from a lab copy with invented data, because the real data is private.

The Overview shows every hostname the tunnel serves with a live check, HTTP code and connections; new ones are added right there. The zone side covers DNS records, all rule types on one Rules & Firewall screen, security events, a live test and trace, cache purge, traffic analytics and SSL/TLS settings, and the tunnel service can be started, stopped and reloaded from the header.

| Layer | Technologies |
|---|---|
| Type | Web application |
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Cloudflare API; WebSockets |

[Overview](https://github.com/logicencoder/cfms-overview)

## Smaller projects

- [Awair Monitor Dashboard](https://github.com/logicencoder/le-awair-monitor-dashboard-overview)
- [Ethereum Chain Swap Monitor](https://github.com/logicencoder/eth-chain-swaps-monitor-overview)
- [LE Auto Record](https://github.com/logicencoder/le-auto-record-overview)
- [LE Media Player](https://github.com/logicencoder/le-media-player-overview)
- [LE Settings](https://github.com/logicencoder/le-settings-plugin-overview)
- [Logic Encoder Enhanced Theme](https://github.com/logicencoder/logic-encoder-theme-overview)
- [Logic Encoder Login System](https://github.com/logicencoder/logicencoder-login-system-plugin-overview)
- [TS Analyzer](https://github.com/logicencoder/ts-analyzer-overview)

## Looking back at all of it

It is quite a mix. Sometimes the tool I needed didn't exist, sometimes something annoyed me, and sometimes I was simply curious how a thing works inside. That was enough to start.

**What I have built so far**

- **Live data.** Trades on crypto exchanges, swaps on Ethereum, gas fees, aircraft, electricity prices, air quality. Collect a lot of it, add it up and draw it in real time, without needing a bigger server for it.
- **Tools for my own machines.** One place to run everything, watch the hardware, check the backups and look after Cloudflare, instead of seven open terminals.
- **Security.** A scanner that finds the weak spots and helps me patch them, a database of what is being exploited right now, and a shop where I tested protections around payments.
- **Trading.** My own desk with bots, and a comparison of exchanges with decentralised pools.
- **Sound and video.** A normalizer for Windows, a karaoke studio, and a media player in Rust.
- **Satellites, radio and hardware.** A viewer for Linux, a SAT>IP server that works on my receiver, and a tuner card I rescued by repairing its driver.
- **My website.** The theme, the statistics, the SEO and the plugins behind the apps are my own.
- **AI.** A second brain that remembers my projects and notes, and helps me work with them.

**What I can build**

A service that runs in the background, a live dashboard, a WordPress plugin, a shop inside Telegram, a desktop program for Linux or Windows, or a fix for a driver nobody looks after any more. I have done each of these at least once, and they are all on this page. I decide the architecture, direct AI coding agents, then check and run what comes out. When a project needs a language or a technology I don't know yet, I learn it. The media player, for example, is how I learned Rust.

**What I enjoy about it**

Starting from nothing and having something that works. Watching it handle real data, and improving it by what I see. Taking things apart to find out how they behave, and saving hardware I didn't want to throw away. And finally making the things I had wanted for years: the satellite viewer, my own trading desk, my own audio effects. I am also an astronomy fan, so there is a piece of space here too.

I do this as a hobby, and I keep learning with every one of them.

---

Retired components, deployment backups, shared libraries, supporting services and utilities are kept in their own repositories and are not listed here.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
