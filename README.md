# Logic Encoder — Projects

I am a hobbyist coder and software architect, curious how things work under the surface. This page collects what I have built: applications, WordPress plugins and a theme, dashboards, tools, experiments and engineering notes. They are in very different stages. The public ones are listed at https://logicencoder.com/applications/; others are tools I use myself, test projects to learn a technology, prototypes or unfinished work. The order is rough: bigger, more complete projects first, smaller pieces and unfinished work at the end.

A lot of what I build exists because the tool I needed did not exist or did not fit the way I work, so I made it. I like to build something working from nothing, watch it handle real data and improve it from what I see. Much of it is data-intensive and real-time: ingesting live feeds, normalising, aggregating, caching and presenting them so that they are useful.

The technology listed with each project is not a limit; I use whatever a project requires. So far that has been Python (FastAPI, asyncio), Node.js (Fastify), JavaScript and TypeScript with React, Vite and Svelte, PHP and WordPress (plugins and a theme), and Rust, C# and C++ for native software. For data I have used SQLite, PostgreSQL, DuckDB and MySQL plus in-memory caches, WebSockets and Server-Sent Events for live updates, Three.js, Globe.gl and Chart.js for graphics, Docker and systemd for running things, Web3 tooling for blockchain, and Playwright, Whisper, PyTorch, FFmpeg and Remotion for testing and media. Most entries say why I built the project; what each one does in detail, the screenshots and the technology are in the linked overview. The code itself is private.

[Website](https://logicencoder.com) · [Applications on the site](https://logicencoder.com/applications/) · [About](https://logicencoder.com/about/) · [Contact](https://logicencoder.com/contact/)

## Applications

### Universal Service Manager

![Universal Service Manager services view in the data style with live CPU and memory per service](https://raw.githubusercontent.com/logicencoder/universal-service-manager-overview/0fe0a4e2890ad23f6cfc1e14ae1262db3df846b8/assets/universal-service-manager-services-data-style.png)

Running a growing set of applications meant a terminal for each of them, separate tools for logs, Docker and systemd, and an SSH session for every small change. I wanted to work efficiently with everything in one place and found nothing that fitted my requirements, so I built my own.

Python apps, Node.js tools, shell jobs, containers and native services appear together as one fleet, as cards or in a dense table, with their running state, resource use and controls. Beside them sit host resources, a view of every process (including ones outside the managed fleet) and logs that can be narrowed to warnings and errors, so I can tell whether one application is struggling or the whole machine is under pressure and act on it right there.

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

![Logic Encoder Crypto App Store catalogue, basket, payment and delivery](https://raw.githubusercontent.com/logicencoder/le-crypto-app-store-overview/a273c0866b31eca342d3e34f0c1d2db2358c27f8/assets/crypto-app-store-catalogue-basket-payment-delivery.png)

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

![Logic Encoder Work Brain 3D knowledge graph](https://raw.githubusercontent.com/logicencoder/second-brain-overview/ade90436790d039dca7ef10b3221989c35a76dea/assets/logic-encoder-work-brain-3d-knowledge-graph.png)

My work is spread over dozens of projects, notes and decisions. Based on Andrej Karpathy's idea of an LLM-maintained wiki and the 3D brain application from Nate Herk's AIS-OS, I built a personal knowledge system so that I can work more efficiently. It really does improve my work; I have checked that myself.

Notes become points of an explorable 3D graph, coloured by kind (work knowledge, projects, skills, source documents, drafts) with the links between them as lines. Source documents stay unchanged, and the assistant writes synthesis pages that cite them, record contradictions and keep a dated history. When I ask something, the workspace gathers the matching passages into a packet that I review before anything leaves my machine, so the AI answers from checked facts. Reusable working methods are kept as skills, and a control panel shows the health of the wiki and of the services behind it.

| Layer | Technologies |
|---|---|
| Knowledge store | Markdown wiki and immutable source files tracked in Git |
| Tooling | Python command-line tools for validation, search, ingestion and audits |
| 3D graph | Node.js server with a prebuilt WebGL renderer |
| Workspace | A Python web workspace for search, review and model questions |
| Model access | OpenRouter, OpenAI and Anthropic APIs with keys held only in the running session |

[Overview](https://github.com/logicencoder/second-brain-overview)

### MEXC Trading App

![MEXC Trading App dashboard with bot panel, chart, order book and trading panel](https://raw.githubusercontent.com/logicencoder/mexc_trading_app-overview/1df7043dbc8c22cc41f2b6a4b53b74faf1cc4900/assets/mexc-trading-app-trading-dashboard-order-book.png)

Building my own trading interface with bots, completely from the ground up, was a dream of mine for many years. I wanted full control over how I trade, with manual trading and automation in one workstation that I understand to the last detail.

It is a configurable trading desk: panels can be moved, resized and collapsed, and the layout saved and reset, around a chart, the order book with depth, a live trades tape, balances and a trading panel with size shortcuts. The bot panel offers five modes: Mode 1 Instant Execution trades against book levels inside a price range with immediate-or-cancel limit orders or briefly held limit orders (styles TAKE, PING, 50/50 or RANDOM); Mode 2 keeps one limit order in the range and places the next one after a fill, cancel or expiry; Mode 3 Step Re-entry Ladder places one order and moves the price by a percentage after each full fill until a stop rule or the budget is reached; Mode 4 Front of Book keeps one order at the best bid or ask and re-quotes one tick ahead when displaced; Mode 5 Scheduled Exact places one exact limit order at a set time. A multi-bot workspace, performance information, system statistics and debug logs help me follow and investigate what the bots do.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; MEXC; TradingView; WebSockets |

[Overview](https://github.com/logicencoder/mexc_trading_app-overview)

### Ethereum Gas Tracker

![Ethereum Gas Tracker live app with gas price history, network statistics, fee calculator and hourly heatmap](https://raw.githubusercontent.com/logicencoder/ethereum-gas-tracker-plugin-overview/4fa85be3ac4cf37ef47a3e7e4c0d2802ffeb71d4/assets/ethereum-gas-tracker-desktop.png)

Other gas trackers did not have everything I wanted, so I built my own. It runs publicly on my site and was also a test bed for server-side rendering and search-engine optimisation.

Every new block becomes three send tiers (economical, standard and faster inclusion) with fee estimates that follow the EIP-1559 base and priority fee, plus a congestion index and a spike score. History charts and a weekly heatmap show when fees are usually low or high. A fee calculator multiplies a gas limit, chosen from presets for common actions or typed by hand, by a live tier or a custom price and shows the cost in ether and dollars, and alerts warn when a chosen level is reached. Eleven dedicated pages explain the numbers.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, JavaScript; Chart.js and Tailwind CSS (both loaded from a public CDN); Ethereum |

[Overview](https://github.com/logicencoder/ethereum-gas-tracker-plugin-overview) · [Live](https://logicencoder.com/ethereum-gas-tracker/)

### MEXC Live Trading Stats

![MEXC Live Trading Stats live app with the markets table, prices, volume and buy share](https://raw.githubusercontent.com/logicencoder/mexc-live-stats-plugin-overview/127e2b9501d4a417aa99989de5dc4db756df285b/assets/mexc-live-stats-desktop.png)

A test of optimisation: processing a lot of real-time data, aggregating it and drawing it for many visitors at once without wasting resources. The same thing exists for the Gate exchange.

A visitor picks one of about 1,100 MEXC USDT spot pairs and sees its price, 24-hour statistics, buy and sell order flow, trade sizes, liquidity (spread and the cost of a $10K or $100K market buy), a bot-activity score that compares repeated sizes, timing and bursts with chance, the usual day by hour, how MEXC prices compare with Gate, and a live tape of trades with TXT, CSV and JSON export. Market-wide views list unusual volume against the last 7 days and the share of pairs that saw more buying than selling. Trades arrive over a WebSocket in MessagePack frames; each pair also has a server-rendered page with structured data, so search engines can read it without JavaScript.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin with a Python data service |
| Application | PHP, WordPress; Python, FastAPI, PostgreSQL |
| Supporting technologies | JavaScript with own SVG charts; MEXC public market streams; WebSockets, MessagePack |

[Overview](https://github.com/logicencoder/mexc-live-stats-plugin-overview) · [Live](https://logicencoder.com/mexc-app/) · [Same thing for the Gate exchange](https://logicencoder.com/gate-app/)

### LE Karaoke Studio

![LE Karaoke Studio work screen with transcription, editor and timeline](https://raw.githubusercontent.com/logicencoder/le-karaoke-studio-overview/2ed33c86e42aa9774c3cfee7a482f40597e4e0c6/assets/le-karaoke-studio-work-transcription-editor-timeline.png)

I was curious how the applications that add subtitles to a video are made, so I started to take the idea apart. That was reverse engineering, and step by step I kept adding more multimedia features. The audio-effects lab came from something I had wanted for years: building effects for music myself.

It is one web application with ten workspaces: Studio (transcribe, edit lines, style and render), an audio effects lab with 68 visualizers, a video effects lab with 87 overlays, context prompts, a video editor, a downloader, vocal and stem separation with 14 models, a hardware panel, an automation workflow that posts to X, Telegram and Rumble (by default only after approval), and settings. Clips can be processed one by one or in batches, from source file to finished video. It runs on my own computer; transcription uses the CPU or an optional GPU render node.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | React, TypeScript; faster-whisper, Parakeet, PyTorch; FFmpeg, Remotion, HyperFrames; yt-dlp |

[Overview](https://github.com/logicencoder/le-karaoke-studio-overview)

### Security Orchestrator

![Security Orchestrator vulnerabilities table with lab data: critical Apache path traversal findings and high nghttp2 and sudo findings on lab servers](https://raw.githubusercontent.com/logicencoder/security-orchestrator-overview/5a4205958a350d30efb71464c1d7b91183d74b93/assets/security-orchestrator-vulnerability-list.png)

A self-hosted, defensive vulnerability-management console for my own network and websites. It finds the devices on the networks it is allowed to scan, lists their services and installed packages, matches them against a local copy of public vulnerability databases (NVD, CISA KEV, EPSS, OSV, Exploit-DB, Ubuntu and Debian trackers), confirms findings with safe checks only (Metasploit runs just a module's `check`), and plans package upgrades that run only after two approvals, with a dry run and rollback. Websites get passive header and TLS checks, and active checks only with an authorisation. Every screenshot comes from a built-in test lab of deliberately vulnerable machines; the earlier Red-Team Lite project was merged into it.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI, SQLite |
| Supporting technologies | Nmap and other Kali tools in containers; Metasploit (check only); JavaScript single-page console with Server-Sent Events |

[Overview](https://github.com/logicencoder/security-orchestrator-overview)

### LE HSCR

![LE HSCR radio monitoring workspace](https://raw.githubusercontent.com/logicencoder/le-hscr-overview/ecc316a34b8ab323091a217fe2306862291ceba9/assets/le-hscr-radio-monitoring-workspace.png)

A single browser console for Bluetooth, Wi-Fi, satellite reception and USB, meant for authorised radio research on equipment and networks I own or may test.

It shows what the connected adapters and the tuner can see, keeps the history of what was seen and merges the logs of all radios into one stream. Bluetooth LE scans actively or passively and parses iBeacon and Eddystone advertisements; Wi-Fi scans in managed or monitor mode with a spectrum trace and waterfall; Wi-Fi capture saves handshakes as .pcap and hc22000 for my own networks; the satellite tuner scans transponders into a channel list, plays and records channels and analyses the transport stream; the USB view shows the device tree and can rescan or reset the host controllers when an adapter disappears. It runs in a Docker container with the adapters passed through, on my own network, without a login.

| Layer | Technologies |
|---|---|
| Backend | Python with FastAPI, WebSocket and REST |
| Interface | One HTML page with JavaScript, canvas charts and draggable panels |
| Data | DuckDB session store |
| Radios | Bluetooth LE adapter, Wi-Fi adapter in managed or monitor mode, DVB-S tuner or SAT>IP |
| Packaging | Docker image based on Kali Linux, or a direct install on Ubuntu |

[Overview](https://github.com/logicencoder/le-hscr-overview)

### WP Visitor Stats

![WP Visitor Stats dashboard with visits, content and audience panels](https://raw.githubusercontent.com/logicencoder/wp-visitor-stats-plugin-overview/1391951e659e16f26496fa557f8191555169d206/assets/wp-visitor-stats-dashboard-dark.png)

The existing website-analytics solutions did not suit me, so I built my own the way I want to look at my site. It has the reports I wanted and did not find in them.

Inside WordPress it shows how visitors reach the site and what they use: an overview of traffic, content reports, geographic and technology reports, campaigns, custom events, interaction heatmaps, live visitors, AI crawler and AI referral reports, a URL shortener, bot activity and ban management. Retention (180 days by default), excluded addresses and tracking options are configurable.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | JavaScript, HTML, CSS; MySQL |

[Overview](https://github.com/logicencoder/wp-visitor-stats-plugin-overview)

### Celestial Lab

![Celestial Lab space overview with the station model, world map, instruments and space data panels](https://raw.githubusercontent.com/logicencoder/celestial-lab-plugin-overview/8179b33efb1da0b1eb6e5a637dcaefa1ac2d8a85/assets/celestial-lab-desktop.png)

Mostly a fun project: I am an astronomy fan, and I wanted one place where I can look at space instead of many separate archives.

Nine live modules and a Space overview page share one workspace. Earth observation shows earthquakes, satellite fire detections, industrial fires, Arctic and Antarctic sea ice and a day-and-night globe. Satellites follows every tracked object from the CelesTrak catalogues on a live 3D globe, predicts visible passes for your location and watches orbital decay. People in space lists who is aboard the ISS and Tiangong with their ground track; the Moon module computes phases, eclipses and landing sites without any feed; Space weather and Sun show the Kp index, aurora forecast, 12 solar channels, active regions and flare probabilities; and there are views for launches, near-Earth asteroids, fireballs and exoplanets.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | WordPress, PHP, JavaScript, HTML, CSS |
| Interactive visualization | Three.js, satellite.js, WebGL |
| Data collection | Python |

[Overview](https://github.com/logicencoder/celestial-lab-plugin-overview) · [Live](https://logicencoder.com/celestial-lab/)

### System Monitor App

![System Monitor App terminal dashboard](https://raw.githubusercontent.com/logicencoder/system-monitor-app-overview/19e6596029c28a648752cbd065aaf5e58164cb9f/system-monitor-app-terminal-dashboard.png)

I did not want seven terminals open just to watch the hardware, so I put everything in one place and can keep working.

A single terminal program (Textual and psutil, also built as one Linux x86_64 executable) with panels for CPU with per-core load, memory and swap, network with ping latency, disk, NVIDIA GPU, temperature sensors and battery. Processes can be sorted by CPU or memory with one key, 17 important systemd services show their state, a firewall panel counts blocked connections (needs root), and an alerts panel shows the latest warnings from configurable thresholds.

| Layer | Technologies |
|---|---|
| Application | Python |
| Interface | Textual, Rich |
| System data | psutil |
| Configuration | YAML |
| Packaging | Nuitka one-file build for Linux x86_64 |

[Overview](https://github.com/logicencoder/system-monitor-app-overview)

### Rocinante

![Rocinante command deck with sensor grid, solar system navigation, contacts and system log](https://raw.githubusercontent.com/logicencoder/roci-command-center-overview/2336970636da5cad57e1ed0dab28866dae925da5/assets/rocinante-desktop.png)

A fictional ship command deck that I built to show a visual style I can deploy to other applications: dense, instrument-like panels, 3D scenes and live-moving data.

You can operate it: a command deck for a fictional light frigate with three sections (Nav & Tactical, Ship & Crew, Comms & Sensors) and four scenarios (Cruise, High-G Burn, Emergency, Comms Interference) that pull thrust, heat, power shares and signal quality toward new targets. Nav & Tactical has a 3D solar system with nine bodies, a sensor grid with 18 contacts in three threat levels and an encounter forecast with closest-approach warnings. Ship & Crew shows the 3D hull with a deck-plan cutaway, six shield sectors and a five-branch power network that always totals 100 %. Comms & Sensors has five radio channels, six antennas and an advanced sensor view with EM, thermal and gravity bands. Panels are resizable and remember their sizes. Every reading is simulated in the browser; nothing is real telemetry.

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, HTML and CSS with Tailwind utility classes |
| 3D and charts | Three.js for the solar system, hull and power scenes; canvas history plots; SVG antenna and signal field; Recharts for the sensor radar |
| Simulation | A local step simulation that eases velocity, fuel, drive temperature, shield strength, power shares and signal interference toward the scenario targets |
| Build | Vite, served as a WordPress page |

[Overview](https://github.com/logicencoder/roci-command-center-overview) · [Live](https://logicencoder.com/rocinante/)

### Le Sound Normalizer

![Le Sound Normalizer 5.9.50 main window in the dark theme with compressor knobs, speakers, spectrum, oscilloscope and 17-band equalizer](https://raw.githubusercontent.com/logicencoder/le-sound-normalizer-overview/d8b09fc79eae0b664954f0dd2ffd487b8fa6daa2/assets/le-sound-normalizer-main-window-dark.png)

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

### Ethereum Chain Swap Monitor

![Ethereum Chain Swap Monitor with live swap alerts and saved quote tables](https://raw.githubusercontent.com/logicencoder/eth-chain-swaps-monitor-overview/941ae80b9445acc6dd348f52bd28c6e7a15efa36/assets/ethereum-chain-swap-monitor-desktop.png)

Another data-heavy build: following swaps on Ethereum as they happen means processing a large amount of data reliably in real time.

A Python process reads new Ethereum blocks and logs from a node, recognises swaps in 1,475 known pools (Uniswap V2 and V3, SushiSwap, ShibaSwap, DODO) and values them in dollars. The public page shows a live feed of the latest 60 swaps with expandable detail, saved buy and sell quote tables per pool, volume, buy and sell, top tokens, the biggest swaps and the 20 most active addresses with address search. Panels fold away and can be dragged into a new order, and a 3D Flow view draws the busiest routes.

| Layer | Technologies |
|---|---|
| Scanner | Python, SQLite, FastAPI, push-only WebSocket |
| Page | WordPress plugin (PHP), JavaScript, Chart.js, three.js |

[Overview](https://github.com/logicencoder/eth-chain-swaps-monitor-overview) · [Live](https://logicencoder.com/ethereum-chain-swap-monitor/)

### CEX/DEX Arbitrage App

![CEX/DEX Arbitrage App with pool discovery, arbitrage scanner and trading rules](https://raw.githubusercontent.com/logicencoder/cex-dex-arb-overview/b04b60fa7d2b537ce72aa6dbab6cd8c2eea7921a/assets/cex-dex-arbitrage-app-pool-discovery-arb-scanner-trading-rules.png)

One of my first big applications, a monolith of roughly twenty thousand lines. I used it to test how such a project can be taken apart into microservices, how to display a lot of different real-time data at once and how to automate trades by market criteria.

Comparing an exchange price with a decentralised market is only the start of judging an opportunity, so screening, trade-size comparison and execution controls share one workspace. Arbitrage tables show buying on the exchange and selling on the DEX and the reverse for several trade sizes, a scanner discovers candidate pairs and tests their pools, and live order books for MEXC and Gate.io, own and all trades and a TradingView chart sit beside the comparison. A manual swap panel trades through an MEV-protected route, with a readout of whether swapping is currently allowed.

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Web3.py; MEXC, Gate, Uniswap; TradingView |

[Overview](https://github.com/logicencoder/cex-dex-arb-overview)

### LE Media Player

A test project: porting my browser-based audio-effects lab to Rust. I wanted to learn Rust, development, building and compiling, so I picked something I already understood.

A fast native Linux player for local audio and video and for URLs such as YouTube, with a Winamp-style playlist where files and whole folders can be dropped in. The effects rack has a 20-band equalizer with presets (Flat, Rock, Metal, Techno, Bass boost, Pop, Vocal, Classical), a pre-amp and loudness control, and the visualizers react to the live spectrum and a beat detector: bars, waveforms, particles, circular spectrum, a bass-driven orb, frequency rings and a cymatics plate.

| Layer | Technologies |
|---|---|
| Language | Rust (2021 edition) |
| Audio | cpal output, ffmpeg decoding, rustfft analyser, lock-free ring buffers |
| DSP | Custom 20-band biquad equalizer, loudness normalizer, soft limiter, WSOLA time stretch |
| UI | egui / eframe (OpenGL), Slint, GTK4 — three frontends on one engine library |
| Integration | MPRIS over D-Bus (zbus), X11 and Wayland, .desktop entry, portable bundle |
| Online sources | yt-dlp |

[Overview](https://github.com/logicencoder/le-media-player-overview)

### Dynex MEXC Balance Monitor

![Dynex MEXC Balance Monitor dashboard with balance, in and out charts and transaction feed](https://raw.githubusercontent.com/logicencoder/dynex-mexc-balance-monitor-plugin-overview/136f68ab744afa27c141f9b0d04c49a645427ab2/assets/dynex-mexc-balance-monitor-live-dashboard-in-out-charts.png)

The data about how much DNX the exchange wallet holds and moves was not published anywhere; only I had it. I wanted to make those flows visible to everyone, so I built this monitor and put it on my site.

A Python worker scans the chain and posts summaries to a WordPress plugin. The dashboard shows the DNX balance of the monitored wallet, total incoming and outgoing amounts and the progress of the scan, a live feed of deposits and withdrawals that can be filtered, searched and exported as CSV, and four charts (net flow, incoming against outgoing volume, transaction count and balance over time) with hourly, daily or weekly steps.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Plugin | PHP and WordPress with a shortcode, a REST API and an admin settings page |
| Data worker | A Python worker that scans every confirmed block and posts summaries to the plugin |
| Interface | JavaScript and CSS, Chart.js charts |
| Live updates | WebSocket push with an AJAX polling fallback |
| Storage | WordPress database tables trimmed by an hourly job |

[Overview](https://github.com/logicencoder/dynex-mexc-balance-monitor-plugin-overview) · [Live](https://logicencoder.com/dynex-mexc-balance-monitor/)

### TS Analyzer

![TS Analyzer inspecting an actual receiver transport stream](https://raw.githubusercontent.com/logicencoder/ts-analyzer-overview/c9b248b3e382655fd34e7b92128abf9f2534243e/assets/ts-analyzer-transport-analysis.png)

I am interested in satellite feeds and in analysing streams, not in watching television. I wanted an application for looking inside transport streams.

A stream can look unstable because of reception, tuning, transport errors or the content itself, so the browser workspace walks from choosing a satellite source (discovering a SAT>IP receiver or entering one) to inspecting the arriving stream. Findings on transponders, television and radio services are collected for later review; on an Enigma2 receiver the programme already being watched can be analysed without changing channel; signal strength, SNR and error readings appear when the receiver supplies them, and a constellation view accepts external I/Q samples from compatible equipment.

| Layer | Technologies |
|---|---|
| Core stack | Rust; Python; FastAPI; JavaScript; HTML; CSS |

[Overview](https://github.com/logicencoder/ts-analyzer-overview)

### LE Settings

![LE Settings administration console](https://raw.githubusercontent.com/logicencoder/le-settings-plugin-overview/e0d3f13f18488f4ef793333b15006f0e42bd6d7e/assets/le-settings-admin-console-overview.png)

A test bed for managing my own WordPress site from one console: protection and security features, and notifications to me when something happens.

The console has nine tabs. Status shows which protections and trackers are on; Telegram handles notifications with throttling and a test message; Protection covers brute-force lockouts that grow with repeated failures, IP whitelist and blacklist, security headers, maintenance mode and update control; SEO and Redirects manage descriptions, robots rules and path redirects (or 410 Gone); and the bot, visitor and security logs and a debug tab show what happened.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript; Telegram |

[Overview](https://github.com/logicencoder/le-settings-plugin-overview)

### Logic Encoder Enhanced Theme

![Logic Encoder Enhanced WordPress theme front page](https://raw.githubusercontent.com/logicencoder/logic-encoder-theme-overview/253d3f1badbd6d0e595330a10a0dd1c0014b26f0/logic-encoder-theme-wordpress-front-page.png)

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

### Russian DC Observatory

![Russian DC Observatory overview of blocked services inside Russia with provider and test data](https://raw.githubusercontent.com/logicencoder/russian-dc-observatory-monitor-overview/b13f510048e1418056114cde45a4c5ee8f0f23e5/assets/russian-dc-observatory-desktop.png)

A research workspace for comparing evidence about Russian Internet connectivity, where sources and uncertainty stay visible and a missing observation is never treated as proof of an outage.

The overview brings service observations, network incidents, traffic context and source freshness together; Services groups provider components, incident references and maintenance; Access shows website-access measurement samples and their coverage; facility and map views explore the infrastructure geographically; and watchlists with an in-app change feed follow the sites and components you care about.

| Layer | Technologies |
|---|---|
| Application | Python; SQLite |
| Dashboard | JavaScript; HTML; CSS; SVG |
| Administration | WordPress; PHP |

[Overview](https://github.com/logicencoder/russian-dc-observatory-monitor-overview) · [Live](https://logicencoder.com/russian-dc-observatory/)

### Awair Monitor Dashboard

![Awair environmental metrics and measurement history](https://raw.githubusercontent.com/logicencoder/le-awair-monitor-dashboard-overview/8fab091ceb0a4c334feb85773589cf1244b5f4d1/assets/awair-monitor-dashboard-air-quality-score-trend-history.png)

Nothing like this existed: the manufacturer only offers a complicated cloud route. I found that the device has a local API, so I built my own dashboard in the browser.

A score gauge and cards for temperature, humidity and the other air-quality values the device reports are read live, with trend charts and score history, daily, trends and correlations views and the device uptime. History lives in a local SQLite database and can be exported as CSV or JSON. There are two visual styles (Aurora and Nexus), English and Slovak interfaces and notifications through a webhook or ntfy.

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Interface | Svelte 5, SvelteKit, Chart.js |
| Data | SQLite history and daily statistics |
| Integrations | Awair Element local API, webhook, ntfy |

[Overview](https://github.com/logicencoder/le-awair-monitor-dashboard-overview)

### Air Quality Slovakia

![Air Quality Slovakia overview with the national median index, stations and regions](https://raw.githubusercontent.com/logicencoder/air-quality-slovakia-bridge-overview/78d5727d558e9018f49254b616ccc490a85f4819/assets/air-quality-slovakia-desktop.png)

Air quality in Slovakia from the national monitoring network, with the source and the age of each number visible.

One board and one map show where the air is clean, where it is not and how that changed over recent hours and days. The overview summarises the latest snapshot, the map colours every station by quality class, a searchable directory lists stations with observation times, pollutants (PM10, PM2.5, nitrogen dioxide, ozone, sulphur dioxide) are separated, and history charts and day comparisons look beyond the last reading. Data refreshes every hour.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Data collection | Python worker that polls the public API of the Slovak national monitoring network (SHMU) once an hour |
| History | SQLite with one reading per station and hour, source revisions merged into the existing record |
| Delivery | REST ingest with an API key into a WordPress plugin written in PHP |
| Interface | Server-rendered table with delegated JavaScript for sorting, filtering and paging; AJAX refresh |
| Map | Leaflet with station markers and fullscreen mode |
| Charts | Lightweight in-house chart script (distribution, history and comparison charts) |
| Quality bands | Official SHMU air-quality classes from very good to very poor |

[Overview](https://github.com/logicencoder/air-quality-slovakia-bridge-overview) · [Live](https://logicencoder.com/air-quality-slovakia/)

### Dynex Large Transactions

![Dynex Large Transactions live transaction feed](https://raw.githubusercontent.com/logicencoder/dynex-large-transactions-plugin-overview/8eba1676d3f097dc0a0af389a1ca014a116c2048/assets/dynex-large-transactions-live-transactions-expanded.png)

Large transfers disappear in a busy chain feed, so this view keeps them apart.

The feed lists large Dynex transfers with time, block, transaction hash, direction and amount; a statistics panel gives totals, the sent and received split, counts for today, 24 hours, 7 and 30 days, velocity and volume; and a search box returns the transactions of any wallet address. It is embedded with a shortcode whose settings control size, refresh interval and which panels appear.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript; Dynex |

[Overview](https://github.com/logicencoder/dynex-large-transactions-plugin-overview) · [Live](https://logicencoder.com/dynex-large-transactions-monitor/)

### React + Vite Architecture Guide

![React and Vite project architecture diagram](https://raw.githubusercontent.com/logicencoder/react-vite-architecture-for-dummies/4f156135dfad47f9517db68415e481718a8361b0/react-vite-architecture-diagram.png)

A plain-English guide to how a React and Vite project fits together. It is also a demonstration: I can produce this kind of architecture overview for any project, so that other people understand quickly what it consists of and how it works.

It walks through every file and folder, including what is safe to ignore, then follows how index.html, main.jsx and App.jsx lead to rendered components, and ends with a diagram of the whole structure and the five things worth remembering.

| Layer | Technologies |
|---|---|
| Subject | React, Vite, JavaScript, npm project structure |
| Format | Long-form Markdown guide with an architecture diagram |

[Overview](https://github.com/logicencoder/react-vite-architecture-for-dummies)

### SatPI — SAT>IP server for the Vu+ Duo 4K SE

I wanted the open-source SatPI SAT>IP server to work on my Vu+ Duo 4K SE, a receiver with dual FBC tuners where the upstream version delivered nothing on the second tuner bank. I fixed it and wrote down the investigation.

The fork fixes the NEXUS demultiplexer handling (source selection, mid-stream PID changes, the all-PIDs request), routes DiSEqC on the FBC child tuners in the correct tone, voltage, command and mini-burst order, stops the daemon crashing on closed connections or empty keepalives, and tolerates the case differences and stale values that clients such as DVBViewer send. It was verified on OpenPLi 9.2 with three orbital positions while the receiver software keeps running, and the measurements and packet captures are published on logicencoder.com.

| Layer | Technologies |
|---|---|
| Language | C++ (upstream SatPI codebase) |
| Protocols | SAT>IP over RTSP/HTTP — DVB-S/S2, DVB-T/T2, DVB-C |
| Target hardware | Vu+ Duo 4K SE — Broadcom bcm7335 / NEXUS, dual FBC DVB-S2 |
| Build | ARM cross-toolchain, statically linked (-static -static-libstdc++ -static-libgcc) |
| Verified on | OpenPLi 9.2, DVBViewer clients, Enigma2 running alongside |

[Overview](https://github.com/logicencoder/satpi)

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

## Prototypes, skeletons and unfinished work

These are skeletons, prototypes and work in progress. They are listed so it is clear what is unfinished; some of them run publicly, none is a finished product.

### XEX Spread Monitor

Price gaps between two exchanges for the same coin, with fees and liquidity taken into account.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Collection | Python worker fetching the all-pairs public tickers of MEXC and Gate every 30 seconds |
| Computation | Shared USDT pairs only, combined 24-hour volume floor, gap as MEXC last price over Gate last price, plausibility cut-off for broken or mismatched… |
| History | SQLite log of every snapshot (prices, bids and asks on both sides, gap, direction, both volumes) |

[Overview](https://github.com/logicencoder/xex-spread-bridge-overview) · [Live](https://logicencoder.com/mexc-gate-price-spreads/)

### Crypto Perp Board

Funding, open interest and volume of perpetual futures from several venues in one workspace.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Collection | Python worker polling the public APIs of Binance USD-M, Bybit linear, Hyperliquid, Aster and Lighter every two minutes, with no API keys |
| History | SQLite snapshots per venue, symbol and time |
| Delivery | Authenticated REST ingest into a WordPress plugin written in PHP, with page caching switched off for the live view |

[Overview](https://github.com/logicencoder/crypto-perp-board-bridge-overview) · [Live](https://logicencoder.com/crypto-perp-funding/)

### LE Auto Record

A plugin for an OpenPLi receiver that keeps programmes I watched long enough as normal recordings.

| Layer | Technologies |
|---|---|
| Receiver platform | Enigma2 on OpenPLi, with its configuration and on-screen list screens |
| Plugin | Python, using the receiver's timeshift buffer, EPG and timers |
| Recording and storage | MPEG transport stream files, local disk or CIFS network share |

[Overview](https://github.com/logicencoder/le-auto-record-overview)

### 0xDNX DHIP Richlist

Holder rankings, balances and transactions of wrapped Dynex with their chain context.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript; Dynex |

[Overview](https://github.com/logicencoder/dynex-0xdnx-dhip-richlist-plugin-overview) · [Live](https://logicencoder.com/0xdnx-dhip-v2-richlist/)

### Logic Encoder Login System

Registration, email verification, login, account recovery and access administration for the site.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript |

[Overview](https://github.com/logicencoder/logicencoder-login-system-plugin-overview) · [Live](https://logicencoder.com/login/)

### European Electricity Monitor

European electricity prices set against demand, generation and cross-border activity.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Core stack | Python; PHP; WordPress; JavaScript; SQLite |

[Overview](https://github.com/logicencoder/elec-prices-bridge-overview) · [Live](https://logicencoder.com/european-electricity-monitor/)

### CVE Exploit Tracker

Exploited vulnerabilities from public records in a searchable digest, being developed into a professional security search application.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Collection | Python worker that downloads the CISA KEV catalogue and recent NVD publications every six hours |
| Relevance filter | Keyword list for common server and developer stacks (operating systems, web servers, PHP and WordPress, Python, Node, Java, containers, databases,… |
| History and de-duplication | SQLite log of what was already published |

[Overview](https://github.com/logicencoder/cve-exploit-tracker-overview) · [Live](https://logicencoder.com/cve-exploit-tracker/)

### Military Flights Monitor

Public ADS-B observations of military aircraft on a live map, a searchable board and activity and intel views.

A Python worker keeps a 14-day sighting log and posts snapshots to a WordPress plugin. The page has a live map with trails and a density layer, a contact card with a 1 to 10 interest score and its reasons, a board that sorts, filters and exports to CSV, 48-hour activity charts and an intel view with aircraft on station, close pairs and new airframes. It is placed with one shortcode.

| Layer | Technologies |
|---|---|
| Type | WordPress plugin |
| Worker | Python, SQLite sighting log |
| Plugin | PHP and WordPress, REST ingest, shortcode |
| Interface | JavaScript, Leaflet, SVG charts |

[Overview](https://github.com/logicencoder/military-flights-monitor-bridge-overview) · [Live](https://logicencoder.com/military-flight-tracker/)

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
