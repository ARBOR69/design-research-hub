# Deep Research: Dynamic Island — The Complete Global Survey

**Compiled:** December 2026 · **Scope:** history, all OS implementations worldwide, GitHub ecosystem, UI libraries, social-media trends, adoption data, critiques, rumors, future trajectories, and innovative ideas.

---

## Executive Summary

The "Dynamic Island" is now the most imitated UI element of the decade. What Apple shipped in September 2022 as a clever workaround for the iPhone 14 Pro's pill-shaped camera cutout has become a **cross-platform interaction paradigm**: a shape-shifting, always-glanceable surface anchored to a hardware cutout (or to the top of the screen when no cutout exists) that surfaces live, ongoing information without interrupting the current task.

Key findings:

1. **The idea predates Apple.** Lineage runs through Nokia LED indicators (2000s), Android's status bar, LG V10 "Second Screen" (2015), Motorola Moto Display / Nokia Glance (ambient), Honor's "Smart Capsule" on the V20 (Dec 2018), and Apple's own internal prototypes (a side "second notch" popover, a permanently-elongated pill). Apple's contribution was **refinement + platform + motion design**, not raw invention — a point Honor's CEO publicly contested in 2023.
2. **Every major OS now has an island.** iOS (native), Android via 10+ OEM skins (Samsung Now Bar/"Moment Effects", OnePlus Live Alerts, Xiaomi Dynamic Capsule/Hyper Island, OPPO Smart Capsule/Aqua Dynamics, Realme Mini Capsule, vivo Smart Notch, Huawei Live Window, Meizu Flyme live notifications, Nothing Dynamic Spot + Glyph), plus Google's platform-level **Android 16 Live Updates** API.
3. **It escaped the phone.** Native Dynamic Island shipped on MacBook Pro (Oct 2026); Live Activities reach Apple Watch Smart Stack, CarPlay, StandBy, iPad, and macOS menu bar (macOS 27.3). Windows, Linux (KDE/GNOME), and the web each have vibrant open-source island scenes.
4. **The AI era redefined it.** With iOS 27 / WWDC 2026, Siri AI literally *lives inside* the Dynamic Island — the island became the system's AI agent surface. A parallel "agent approval" island movement (Claude Code/Codex approvals in the MacBook notch) exploded in 2025–26.
5. **The hardware cutout is dying; the software layer isn't.** iPhone 18 Pro (Sept 2026) shrank the island ~35% by moving Face ID's IR camera under the display, enabling **3 simultaneous Live Activities**. Roadmaps point to a fully invisible-sensor iPhone by ~2027–28 (20th anniversary) — but analysts broadly agree the *island as interaction model* will persist as a pure-software overlay.

---

## Part 1 — Deep History: Everything That Led to the Dynamic Island

### 1.1 Pre-touchscreen era: status as ambient signal

| Era | Predecessor | What it did |
|---|---|---|
| 1996–2000s | Nokia Communicator, Ericsson R380, Symbian | Status bars, calendar/event indicators on clamshells and PDAs |
| 2000s | Nokia LED notification light (green/amber) | Pure ambient glanceable signal — "something happened" without waking the phone |
| 2000s | BlackBerry LED (red blinking) | Iconic always-on status beacon; same DNA: peripheral awareness |
| 2005–2010 | Windows Mobile, Palm OS, UIQ | Stylus status bars; context menus at screen top |
| 2008–2012 | HTC TouchFLO 3D → HTC Sense | Sliding bottom bar, weather/clock flip widgets — early "live surface" thinking; multitasking with music (2008) predating iPhone |
| 2010–2018 | Samsung TouchWiz, LG Optimus UI, MIUI | Notification shade as pull-down "island"; quick-toggles grids |

### 1.2 The ambient/glance era (direct ancestors)

- **Motorola Moto Display / Active Display (2013–2016):** pulse notifications onto a sleeping AMOLED — glance without waking. The philosophical ancestor: *information should come to you, minimally*.
- **Nokia Glance Screen (Lumia):** always-on clock + notification icons on low-power AMOLED.
- **Samsung Always-On Display (2015+)** and **Google Ambient Display:** mainstreamed glanceable lock-screen info.
- **LG V10 "Second Screen" (Oct 2015) / V20 (2016):** a dedicated always-on LCD strip *above the main screen, beside the front cameras* — showing time, notifications (marquee-scrolled), shortcuts, camera viewfinder icons. Reviews at the time already called it "a Touch Bar for your phone." This is arguably the closest hardware ancestor: **a purpose-built secondary surface near the camera cutout that never blocks main content.** LG killed it in the V30 (2017).
- **Samsung Continuum (2010)** — a physical "ticker display" below the screen for notifications; even earlier.
- **YotaPhone (2013)** — e-ink rear screen for always-on info.
- **Samsung Galaxy S6 Edge (2015)** — edge-panel notifications gliding along the curved side.
- **Windows Phone Live Tiles (2010)** — the big conceptual precedent for *living, updating surfaces* instead of static icons; Microsoft's design language explicitly inspired "islands of live information."

### 1.3 The notch/punch-hole lineage (the hardware problem)

- **2014:** Sharp Aquos Crystal — forefather of bezel-less design; camera moved to chin.
- **Aug 2017:** Essential Phone PH-1 and Sharp Aquos S2 — first modern notches (U-shaped camera cutout). Android's notification bar naturally flowed around it; Essential even gave notification icons a "lampshade" treatment in the cutout zone — an embryonic "draw around the hole" behavior.
- **Nov 2017:** iPhone X — wide notch housing the full TrueDepth array (camera, dot projector, flood illuminator, IR camera, proximity sensor). Samsung mocked it in ads, then copied it.
- **2018:** Dual-notches (Sharp Aquos R2), deep notches (Pixel 3 XL), wide Android notches (Mi 8, OnePlus 6, Pocophone F1).
- **Dec 2018:** Samsung Galaxy A8s & Honor View 20 (V20) — first hole-punch cameras. **Honor V20 shipped "Smart Capsule": a pill-shaped animation wrapping the cutout showing call duration and selfie posture hints.** In 2023 Honor CEO Zhao Ming publicly accused Apple of copying it — a contested but well-documented priority claim.
- **2019–2021:** Teardrop notches, pop-up cameras (OnePlus 7 Pro), rotating/shark-fin cameras (Oppo), under-display cameras (ZTE Axon 20 5G, 2020; Samsung Z Fold 3, 2021), dual punch-holes (Galaxy S10+, OnePlus Nord).
- **2018:** Android 9 **DisplayCutout API** — apps could query cutout shape/position (`layoutInDisplayCutoutMode`), laying the platform groundwork for drawing *around* holes.

### 1.4 Apple's internal exploration (patents & prototypes)

- **2010 patent:** Apple filed "a hole in the display, with a camera inside the hole" — the hardware concept predating the brand by 12 years.
- Before shipping, Apple explored:
  - A **popover "second notch"** on the right edge (time, signal, Wi-Fi, brightness, volume, battery) that vanished when unused.
  - An **all-black status bar** hiding the notch entirely (battery savings on OLED).
  - A **permanently elongated pill** across the top — rejected as too intrusive; dynamic scaling chosen instead.
  - Volume sliders and a full row of system shortcuts inside the island; a never-used ongoing-call layout.
- **2022 (June):** WWDC announces Live Activities; **Sept 7, 2022** — "Dynamic Island" unveiled at the iPhone 14 Pro event; leaks had called it "the pill" or the "exclamation point" (two cutouts).
- Apple created **new sub-pixel anti-aliasing** specifically so island edges render up to 3× sharper than any other iOS animation (per Nilay Patel/The Verge) — deliberate craft to make software feel like hardware.
- **Origin story (Alan Dye & Craig Federighi interviews, Oct 2022):** Dye says the idea began with shrinking the sensor area — "what could we do with the surplus space?" The status bar was "prime real estate." The unlock moment was playing with **scale**, not just east-west extension. Federighi traced the motion vocabulary back to iPhone X fluid-interaction work: "very physical, very direct."

### 1.5 Why it worked where others didn't

1. **OLED true black** merged hardware holes with rendered pixels invisibly (LCD clones always look grey).
2. **A platform API (ActivityKit / Live Activities)** gave third parties a reason to feed it — not just a visual trick.
3. **Motion design with spring physics** made it feel alive ("a spark of joy").
4. **Apple's vertical integration** — one hardware shape, one OS, one animation system.
5. It turned an **apology (the notch) into a feature** — the single best strategic UI move of the 2020s.

---

## Part 2 — All Dynamic-Island-Type Features by OS (Worldwide, 2026)

### 2.1 Apple (native)

| Surface | Status (Dec 2026) |
|---|---|
| **iPhone** | iPhone 14 Pro onward; all iPhone 15/16/17/18 + iPhone Air + iPhone Duo. Budget models (16e, 17e) keep the notch. |
| **iPhone 18 Pro / Pro Max** | Smaller pill (~35% narrower per leaks: 20.76mm → 13.49mm on-screen), Face ID IR camera moved **under the display** (top-left), **3 simultaneous Live Activities** (was 2). |
| **iPhone Duo (foldable)** | Outer corner camera always visible; inner under-display camera activates as an island that sits atop a vertical side column when Live Activities run. |
| **Mac** | First native island: **MacBook Pro 14"/16" PROLED XDR** (announced Oct 28, 2026, ships Nov 6) — replaces the notch; home for **Spotlight + Live Activities + Siri AI**; tap to answer calls, control music, accept AirDrop. **macOS 27.3** brings Live Activities as menu-bar ovals to all other Apple silicon Macs (Dec 2026). |
| **Apple Watch** | Live Activities auto-appear at top of **Smart Stack** (watchOS 11+); compact leading/trailing views re-composited automatically; custom layouts via `.supplementalActivityFamilies`. |
| **CarPlay** | Compact presentation combined into a single Dashboard layout; interactive elements disabled while driving. |
| **iPad / StandBy / visionOS** | Live Activities on Lock Screen/StandBy; visionOS gets a **3D spatial Siri** visualization instead of a 2D island (eye-tracked invocation). |
| **iOS 27 Siri AI** | Siri **lives in the island**: pill animation on wake; swipe-down from island → "Search or Ask"; answer expands as a Liquid Glass card; full conversation opens below. |

**System rules (ActivityKit):** max 5 concurrent activities per app; single activity ≤ 8 hours (raised from 8h in iOS 18 per some sources — Apple docs historically cited 8h); remains on Lock Screen up to 4h after ending; background color **black only**; no ads/promotions allowed (Apple HIG explicitly forbids it); tap = open app, long-press = expand, swipe = dismiss/switch; ~30+ system information types supported.

### 2.2 Android — OEM implementations

| OEM / Skin | Feature name | Notes |
|---|---|---|
| **Google Pixel / AOSP** | **Live Updates** (Android 16) + status-bar **chip** | Platform-level answer: promoted ongoing notifications (`ProgressStyle`, `POST_PROMOTED_NOTIFICATIONS`, `requestPromotedOngoing`), top of drawer, lock screen with segmented progress bars, 96dp status chip. Full support landed Android 16 QPR1 (late 2025). Bridges to Wear OS. |
| **Samsung One UI** | **Now Bar** (One UI 7+, bottom of lock screen/AOD) + upper-left compact pill after unlock; **"Moment Effects"** leaked for One UI 9.5 / Galaxy S27 (Nov 2026) — a true camera-wrapping animated pill on Android's Live Notifications API, carousel-swiping between activities. Earlier: quiet ellipse status chip for calls/stopwatch/recording (One UI 6/7). |
| **OnePlus / OxygenOS** | **Fluid Cloud** (OxygenOS 14, 2023) → **Live Alerts** (OxygenOS 15, 2024) | Pills now wrap the front camera; tap opens app / long-press expands (configurable); third-party support initially just Swiggy & Zomato; works with Android 16 Live Updates (with OPPO). |
| **Xiaomi / MIUI / HyperOS** | **Live Island** (MIUI 14/15) → **Dynamic Capsule** / **Hyper Island** (HyperOS 3) | First mover among Android OEMs — even a third-party MIUI *theme* ("Grumpy UI") cloned the island within days of Apple's Sept 2022 event. Deep Mi Home integration; reportedly absent on some budget Redmi models. Digital Chat Station reported China's澎湃 OS (HyperOS) shipped "AI assistant into the island" before iOS 27. |
| **OPPO / ColorOS** | **Smart Capsule** / **Aqua Dynamics** ("Fluid Cloud" design language) | Deep ColorOS integration, AI-powered suggestions, dual-app display; missing on some budget A-series (community complaints). |
| **Realme / realme UI** | **Mini Capsule** (debut Realme C55, 2023) → 2.0 | Among the *first* Android clones (with Xiaomi); essentials: charging, calls, music, navigation. |
| **vivo / Funtouch & OriginOS** | **Smart Notch** | Stiffer animations, limited support; Funtouch OS 16 (Android 16) tipped to add fuller Dynamic-Island-style floating notifications inspired by OriginOS. |
| **Huawei / HarmonyOS** | **Live Window** (HarmonyOS 4, 2023) | Pill-shaped real-time alerts, top-left, tap to expand. |
| **Meizu / Flyme** | **Live notification** (2024) | Pill in status bar for trips, countdowns, game resurrection, calls; tap → banner → app; reappears as pill after exit. |
| **Honor** | **Smart Capsule** (original, V20 2018/19) + later Magic-series cutout expansions | The priority claimant; CEO called Apple's version derivative (MWC Shanghai 2023). |
| **Nothing** | **Dynamic Spot** + **Glyph Interface** (Phone 3) | Screen capsule + rear LED patterns work together; ambient awareness when face-down. |
| **itel / Transsion** | **Dynamic Bar** | Budget-segment clone. |
| **POCO / others** | Various "Dynamic Island Clone" toggles | Often buggy; ads in MIUI skins. |

**Android fragmentation problem:** Android 14 introduced **Live Notifications** as the data layer and Android 16 standardized **Live Updates**, but each OEM builds its own pill UI on top → apps must support many shells. Google's platform API is converging the data layer; the visual layer remains OEM-specific.

### 2.3 Desktop OSes

**macOS**
- Native (OLED MacBook Pro only) since Nov 2026.
- Third-party island/notch apps are a mature category:
  - **DynamicNotch** (open source, GPL, Swift) — live activities, gestures, physics, floating capsule for non-notch Macs.
  - **Boring Notch** (free, open source) — music + visualizer + file shelf; brew-installable.
  - **NotchNook** (Pro €19 or €3/mo) — Pomodoro, to-dos, **Claude Code & Codex approvals**.
  - **Alcove** ($12.99), **DynamicLake**, **Perch**, **Notchy** ($24.99), **Seam**, **MediaMate**, **Atoll** (open source: OCR screenshots, AI chat, Claude/Codex/Cursor/Gemini usage quotas, animated characters).
  - Older: **TopNotch** (hides the notch entirely — the anti-island).

**Windows**
- **PILLAR** (Tauri + React + Rust, MIT) — media, Pomodoro, notifications, CPU/RAM, volume mixer, private AI assistant "Prism."
- **Atoll / dynamic-island-windows** (.NET 10, MIT) — music + synced lyrics, live activities, OCR screenshots, QR, weather, AI chat, animated characters.
- **Liebert Dynamic Island (Lidi)** (Rust/egui, Windows + Linux X11/Wayland) — notifications, media, 60fps karaoke lyrics (LRCLIB), Pomodoro, todos, Google Calendar; "Top Notch" and "Floating Island" modes; click-through layered canvas.
- **Windows Dynamic Bar** — telemetry, encrypted clipboard, search launcher, pixel-art desktop companion.
- Commercial/free Store apps: **NotchiDex** (free + $9.99 Pro, pixel-cat pet), **Notchify** (20+ widgets, lyrics), **NotchPixel**, **OrixNotch**, **DynamicWin**, **Yata Notch**, **WinIsland**.
- Ecosystem context: **Rainmeter** (GPL, 5.0 RC, 2026) + skins like *dynamic-island-rainmeter* (Bloom-style physics); **Seelen UI** (full desktop env with widgets); **DeskDash**, **Themia**, **GadgetPack**. XWidget discontinued.

**Linux**
- **kde-dynamic-island** (eslam733) — KDE Plasma widget *and* GNOME 46–48 extension; Arabic RTL, prayer times, health reminders, KDE Connect, GitHub checks; GPL-2.
- **dynamic-island-linux** (XaMiNeZH/eave) — native GNOME Shell extension (Fedora/GNOME 49–51), in-process St/Clutter, MPRIS/UPower/BlueZ.
- **cisco-juan/linux-dynamic-island** — KDE Plasma 6 Wayland `zwlr_layer_shell` overlay.
- **heditrigui/kde-dynamic-island** — cursor-revealed pill, CPU/RAM/temp rings, album-art color extraction (QML + Python).
- **hervox-lyn/dynamic-island-linux** — GTK overlay (Indonesian project): clock, MPRIS, D-Bus notifications, UPower.
- Design constraints worth noting: Mutter lacks wlr-layer-shell → GNOME must do it *inside* the shell; Wayland forbids apps positioning their own windows → layer-shell or extension required; `org.freedesktop.Notifications` allows only **one** notification daemon → islands must integrate with, not replace, the daemon.

### 2.4 Wearables, auto, spatial

- **watchOS Smart Stack** — automatic island-to-wrist continuation (see2.1).
- **Wear OS** — Google says Live Updates bridge to Wear OS devices; Samsung routes them into Now Bar on Galaxy Watch AODs.
- **CarPlay** — compact presentation on Dashboard; interactive elements off while driving (distraction rules).
- **Android Automotive / AAOS** — driver-distraction UX rules (48dp targets, 2–3 taps, voice-first) make a top-of-screen island a natural fit for turn-by-turn/media; AR HUDs (Mercedes Hyperscreen, Panasonic AR HUD 2.0) are the "island" idea projected onto the windshield.
- **Foldables:** iPhone Duo's side-column island; Samsung WIPO design filings (Aug 2026) show an **"Ambient Island"** cover-screen camera layout for future Z Flips; Z Fold inner under-display cameras remain the weak link island-style UI could mask.
- **Smart TVs / consoles / VR:** still nascent; visionOS chose a 3D Siri object over a 2D island — a deliberate divergence.

### 2.5 Web & browser

- **Browser extension "Glance" (2026)** — injects an Apple-style island into every webpage: global media shortcuts, cross-tab PiP, synced lyrics for Spotify/Apple Music/YouTube, iOS spring curves, AMOLED mode. Zero-framework vanilla JS/CSS.
- **Landing-page trend:** floating, context-aware notification pills, live countdowns, scroll-reactive CTAs "inspired by Dynamic Island" (case studies claim +25% sign-ups, −18% cart abandonment — treat as marketing claims, not verified research).
- Web components (below) let any SaaS embed a native-feeling island for uploads, ETAs, calls.

---

## Part 3 — GitHub Ecosystem (Open-Source Landscape)

### 3.1 Mobile

| Project | Platform | Highlights |
|---|---|---|
| **ajitpal/dynamic-island-android** | Android 12+, Kotlin | MIT, **no internet permission**, privacy-first; music/calls/timers/quick-reply/live scores/deliveries; modular add-ons (automation, calendar, updater); ~2.5MB; built with AI pair-programming; 16+ releases, v2.4.1 (Nov 2026). |
| **agupta07505/SmartIsland** | Android 8+, Kotlin/Compose/Material 3 | GPLv3, Hilt, Shizuku optional; idle states show clock/weather/net-speed/alarm; Telegram community; v7.6.0 (Oct 2026). |
| **ethxnn88/VisibleIsland** | iOS jailbreak (16.0–16.6.1) | Enable/configure island on *notched* iPhones: X/Y offsets, scale, color, transparency, hide-when-idle, move banners below island; open source (Logos/ObjC). |
| **DynamicCow / DynamicCowTS** | iOS | The original tweak that ported the island to unsupported devices (misakaX et al. follow). |
| **mineland** | iOS | Moves island below the notch; dynamic hide. |
| **limneos/DynamicPeninsula** | iOS 12–16 | Commercial-grade tweak: calls, timers, music, DND, BT, battery, Maps nav, Face ID alerts — on LCD *and* OLED, even fake-notch on iPhone 6/7/8. |
| **Dipangshu6/dynamic-island** | React demo | Spring physics + hook API reference implementation. |

### 3.2 Desktop

- **macOS:** jackson-storm/DynamicNotch (Swift, GPL-3), Atoll macOS, superisland, notch apps (see 2.3).
- **Windows:** warpirate/pillar-dynamic-island-for-windows (Tauri/React/Rust, MIT), Fuwni/dynamic-island-windows (Atoll, .NET 10, MIT), Zahwan316/liebert-dynamic-island (Rust, Win+Linux), Super-cod/dynamic-island (Windows Dynamic Bar), itznotnelo/dynamic-island-rainmeter, SuperIsland, Skerry.
- **Linux:** eslam733/kde-dynamic-island, XaMiNeZH/eave, cisco-juan/linux-dynamic-island, heditrigui/kde-dynamic-island, hervox-lyn/dynamic-island-linux.
- **GitHub topic `dynamicisland`:** 31+ public repos as of late 2026 (Swift, Kotlin, Rust, TypeScript, .NET), including hackathon challenges and Portuguese/Indonesian localized projects.

### 3.3 Web / components

| Library | Stack | Notes |
|---|---|---|
| **opencoredev/islandcn** (islandcn.dev) | React + shadcn registry | `npx shadcn@latest add …/island-core.json`; activity stack; 4 presentations (idle/compact/split/expanded); springs **fitted frame-by-frame to recordings of the real island**; presets (upload, timer, now-playing, call, ride ETA, recording, battery); playground + docs; agent skill for AI coders; MIT. |
| **cult-ui DynamicIsland** | React + Motion + shadcn | 14 size presets (compact→massive), `useScheduledAnimations` queue, `useDynamicIslandSize`. |
| **SmoothUI dynamic-island** | React + Motion | `npx smoothui-cli add dynamic-island`; queueing, a11y announcements, reduced-motion. |
| **EmilM32/dynamic-island-svelte** | Svelte 5 (npm `dynamic-island-svelte`) | One spring drives W/H/radius; snippets per state; `RollingDigits`; publint-published. |
| **Jinjiang/v-dynamic-island** | Vue 3 (`v-dynamic-island`) | Leading/trailing/expanded slots; "super element" cross-state scaling; TrueDepth-safe zone (137×40px); archived Jan 2024. |
| **jhaemin/dynamic-island** | Vanilla web | "Most accurate web implementation"; live demo. |
| **webdevpuneet snippet** | HTML/CSS/JS (+ React/Vue/Tailwind ports) | 3 states (100×30 → 190×34 → 272×128), overshoot `cubic-bezier(0.32,1.35,0.45,1)`, vessel-leads-content-follows choreography, `pointer-events:none` on inactive layers. |
| **react-dynamic-island-docs** | React | State-map API (`components` + `value`), spring default. |

**Notable engineering pattern across all good implementations:** animate the *container* first, cross-fade content ~180ms later; use spring/overshoot curves; keep all layers mounted with only opacity toggling; guard clicks with `closest()`; respect `prefers-reduced-motion`.

---

## Part 4 — Social Media & Cultural Trends

### 4.1 The launch moment (Sept 7–8, 2022)

- The name was the meme. MKBHD: *"Apple naming the pill cutout the 'Dynamic Island' is the most Apple thing they've ever Appled."*
- Viral jokes: "sounds like a trashy TV dating show," "Notchification Center," "a notch, but make it sexy," "I call it Lonely Island," "packing my bags and moving to Dynamic Island," "you can use satellite SOS to get rescued from the dynamic island," "static island" (for the old notch).
- The **"Dynamic Island Island"** wallpaper (BasicAppleGuy, Oct 2022) — a real Thai island photo positioned so the cutout becomes an island in the sea; spawned a genre of illusion wallpapers (Venom wrapping the pill, pixel pets, retro layouts).
- Early Android reaction: within **5 days** of the event, a MIUI theme (Grummy UI) already cloned it on Xiaomi (Sept 12, 2022); Twitter users posted Android-skin concepts before any OEM shipped one.

### 4.2 Ongoing trends (2023–2026)

- **TikTok #dynamicisland** became a durable format: animation showcases ("Dynamic Island Animations >>>" — 280K+ likes), customization hacks (photos/stickers in the pill via third-party widget apps like iScreen, MicoWidget, Themify), jailbreak tutorials (enabling it on iPhone X/13), FPS/match-tracking "12 apps that supercharge your island" listicles, and regional-language explainers (Russian, Vietnamese, Indonesian, Spanish).
- **Engagement sentiment:** flyby.tech's "best hardware-software integration ever" take went viral; CarterPCS framed it as "the best accidental feature."
- **Press narrative arc:** awe (2022) → usefulness ranking lists (2023–25: Flighty, Uber, FotMob, CARROT Weather, Forest as "top 5") → AI-era reinvention coverage (2026) → obituary/speculation pieces about its death.
- **Design-community signal:** Dribbble/Behance concept shots (e.g., Pratik Dash's Uber Island concept) kept the pattern circulating; Mobbin's archive now catalogs "Dynamic Island tweaks" as a standard iOS pattern alongside foldable layouts — a sign it's institutionalized.
- **Industry-recognition:** Flighty won an Apple Design Award partly for its Live Activities/island implementation (2023).

### 4.3 The dark trend: island advertising

A significant 2024–26 trend: apps abusing Live Activities as ad slots — Duolingo's "Super Offer" countdown, Pinduoduo coupon reminders, Baidu/Himalaya/JD.com, video platforms promoting "S-level dramas." Apple's HIG explicitly prohibits ads in Live Activities ("only information directly related to the event"), but enforcement is reactive. This is the island's principal **platform-governance battleground**.

---

## Part 5 — Adoption, Data & Best-in-Class Apps

**Reported metrics (treat third-party figures with caution):**
- Live Activities apps see **2–3× higher re-engagement** vs standard push; **4.2 interactions/session vs 1.1** for push (Kanopy Labs/consultancy data).
- Uber reportedly saw **+25% rider app opens** during active trips with Live Activities.
- Delivery/commerce apps: **15–20% fewer "where is my order" support tickets**.
- Pomodoro/focus apps: users report ~40% more completed focus sessions when the timer is persistent.
- Users check lock screen ~80–100×/day — a persistent activity captures attention a transient banner can't.

**Canonical best apps:** Flighty (the reference implementation — countdown, gate, arc progress; ADA winner), Uber, DoorDash/Uber Eats, FotMob/theScore/ESPN, CARROT Weather, Spotify/Apple Music, Forest, SmartGym, Lumy, Maps navigation, timers/voice memos/screen recording.

**System-level coverage (~30+ info types):** Apple Pay confirmations, privacy mic/cam indicators, AirDrop, AirPods/charging/battery, silent mode, Face ID, CarKey, Watch unlock, NFC, AirPlay, Focus changes, Shortcuts, airplane/SIM alerts, accessories, Find My, flashlight, Maps turns, calls, song time, timers, sports scores, SharePlay, screen recording, voice memos, hotspot.

---

## Part 6 — Critiques, Accessibility & Controversies

1. **Reachability / thumb zone (the strongest UX criticism).** 75% of users are one-handed (Hoober research); the island sits in the hardest-to-reach zone. It also made **opening Notification Center harder** — users must now swipe from *above* the pill (Reddit threads: gesture works "~50% of the time" for some). Workarounds: Reachability, Back Tap, AssistiveTouch. Apple added one-handed Reachability support in iOS 16.1 beta.
2. **Smudged cameras.** Constant tapping around the cutout greases the selfie lens — blurry video calls/photos; screen protectors (especially matte/etched) can break Face ID on iPhone 18 Pro's under-display IR camera.
3. **Visible hardware in bright light.** The pure-black illusion breaks outdoors; gap between the two physical cutouts can be seen.
4. **Distraction & animation fatigue.** Grabby transitions can interrupt reading/gaming; some users want a global off switch (there is none — only per-app Live Activities toggles + Focus customization).
5. **Fixed small size limits content design;** truncated text in landscape; 28pt circle constraint for minimal views.
6. **Game/UI obstruction reports** (iPhone 17 era): island overlapping game HUD elements.
7. **Ad abuse** (see 4.3).
8. **Battery:** island idle draw is negligible (black pixels off on OLED), but always-updating activities cost app background energy; Android clones historically drained battery (later optimized 5–10% better; Nothing Glyph can cost 5–8%/day).
9. **"Form over function?"** Atomic Media's UX teardown (60% of surveyed users called it "a clever PR idea") vs XDA's counter: Apple *embraced* the hole while Android spent 2018 hiding it — and the island delivers real utility.
10. **Fragmentation on Android:** inconsistent animation quality, missing third-party support (OnePlus lacking Google Maps/Uber early; YouTube Music vs Spotify quirks), budget devices getting buggy clones.

---

## Part 7 — Rumors & Near-Future Roadmap (as of Dec 2026)

### 7.1 Confirmed / shipped

| Date | Event |
|---|---|
| Sept 2026 | **iPhone 18 Pro**: smaller island, IR camera under display (REWA teardown: pixel-density gap top-left, 3 cables, ~2× brightness compensation on that patch), **3 Live Activities**, iOS 27. |
| June 2026 (WWDC) | **Siri AI lives in the island** — glow on "Search or Ask," Liquid Glass result card, swipe for full conversation; dedicated Siri app; on-screen awareness; third-party engines (ChatGPT, Gemini, Claude as options); visionOS gets 3D object instead. |
| Oct 28 / Nov 6, 2026 | **MacBook Pro PROLED XDR** — first Mac with native island (Spotlight + Live Activities + Siri AI). |
| Dec 2026 | **macOS 27.3** — Live Activities in menu bar for all Apple silicon Macs. |
| 2026 | Apple support doc (Mar) systematizing island management; island spread to **5 Apple devices** in 2026 (MacRumors). |

### 7.2 Leaked / rumored

- **iPhone 19 / 20th-anniversary iPhone (2027):** full under-display Face ID **and** camera → no cutout; "single slab of glass." Two-phase roadmap (Ross Young/DSCC, Ming-Chi Kuo): under-panel Face ID first (2026 ✓), selfie camera behind glass by **2027–2028** once image quality passes Apple's bar. **Consensus:** the *hardware* island dies; the *software* island likely survives as an overlay (9to5Mac, Technobezz: "the island shrinks; the experience persists"). Apple patents describe shifting "transparent windows" via selective pixel activation — a movable island with no fixed hole.
- **Digital Chat Station (Mar 2026):** gradual shrink → single punch-hole → hidden sensors; also a four-curved-display commemorative prototype.
- **iPhone 18 timeline drama:** early "top-left punch-hole" claims (The Information, Prosser) were **wrong**; corrected by Instant Digital/Ross Young/ShrimpApplePro to "IR sensor internal move, pill stays center." MacRumors noted "considerable disagreement between reliable sources" — and the *same* smaller-island rumor had already false-positived on iPhone 17.
- **Samsung "Moment Effects"** (SamMobile leak, Nov 2026): animated pill wrapping the camera on **Android Live Notifications** (third-party compatible), swipe carousel, Google Sports data; target **One UI 9.5 / Galaxy S27** (early 2027); unclear if base S27's smaller cutout can host it or if it backports.
- **Samsung "Ambient Island"** WIPO designs for future Z Flip cover screens.
- **Chinese OEMs racing:** reported pre-emptive development of "AI voice assistant on the island" before iOS 27 (rumored Xiaomi HyperOS "Super Xiaoai").
- **Regulatory:** Siri AI unavailable on iOS/iPadOS/watchOS in EU at launch (DMA); not launching in China initially.

### 7.3 Pattern analysis of the rumor cycle

The island rumor ecosystem demonstrates classic supply-chain whiplash: component-level facts (flood illuminator vs IR camera vs dot projector moving under glass) get mistranslated across Chinese/Korean sources into product-design stories ("island eliminated!" → "top-left punch hole!") → corrected by teardowns months later. **Reliable heuristic:** component relocations are real early; form-factor conclusions drawn from them are usually premature.

---

## Part 8 — Future Possibilities & Innovative Ideas

### 8.1 Probable near-term (1–2 years)

1. **Island-as-AI-agent-surface** — already shipped (Siri AI). Expect: agent task progress bars in the pill, approval prompts, multi-agent "who's working" indicators, memory/context cards.
2. **More simultaneous activities** (3 → 4+), smaller hardware, foldables' cover/side islands.
3. **Android convergence:** more OEMs adopting Google's Live Updates API → finally one data layer, many skins.
4. **Desktop as first-class home:** AI-coding approvals (already live: NotchNook, Atoll, farouqaldori's Claude Code tool → Vibe Island, Ping Island, MioIsland, EchoIsland), build status, CI/CD, deploy progress.
5. **Wrist + car + headset continuation** as a single activity handoff standard (like Handoff but for live state).

### 8.2 Plausible mid-term ideas (from concepts, patents & hacks)

| Idea | Source/precedent |
|---|---|
| **Movable / virtual island** — transparent-window patents let the "hole" shift anywhere on screen; no fixed hardware anchor | Apple patents (2025–26): sub-pixel removal, rerouted control lines, shifting windows |
| **Teleprompter mode** — island beside the camera = eye-line-correct script display for meetings | Existing third-party apps (2026) |
| **Polaroid-camera exit** — island as the developing-photo slot | Codex-built concept (36kr coverage) |
| **Electronic pets / pixels-in-the-pill** | Island Widgets, NotchiDex's cat, Atoll characters |
| **Gesture-command notch** — Action Notch maps 5 gestures (tap/double/long/swipe L/R) to system commands; island as a *button*, not just a display | BGR-app roundup |
| **Material Capsule-style theming** — wallpaper-matched islands, 50+ animations, DM replies from overlay (Android) | BGR-app roundup |
| **Cross-tab/OS ambient media layer** | Glance browser extension |
| **Health/ambient biometrics** (heart rate, steps, glucose trends as idle island content) | Island Widgets, standby pills (TheNotch) |
| **Holographic / under-panel projection islands** for AR glasses | Speculative; visionOS chose spatial objects instead |
| **Car HUD island** — turn-by-turn pill at top of windshield HUD, context-aware per driver monitoring | AR HUD 2.0 eye-tracking (Panasonic/Phiar) |
| **Haptics-rich "liquid" islands** — using new engine/motor tech for physical-feeling morphs | Extrapolation from Apple's motion investments |
| **Personalized AI saliency ranking** — island shows *only* the one thing that matters now (urgent > calendar > media) | Design-commentary suggestions post-3-activity iPhone |
| **Ad-free, user-owned islands** — open-source privacy islands as a selling point vs OEM ad-injection | ajitpal repo positioning, Nothing ethos |
| **Hologram/status-bar fusion** — Windows "island mode" for non-notch displays suggests islands become *screen-anchored* rather than *cutout-anchored* everywhere | Notchy/Seam/Alcove pattern |

### 8.3 Speculative long-term

- **Death of the notification banner:** if live state always has a home, transient popups shrink to true emergencies.
- **Island as the universal agent inbox:** every AI assistant (Siri, Gemini, Copilot, local models) queues work and results through one morphing surface — the "command line of the ambient era."
- **Full-screen gesture islands:** side/bottom islands for accessibility (reachability inversion).
- **Regulated islands:** DMA-style rules could force iOS to let users reposition/disable the island or default third-party assistants into it.
- **Endgame:** when the camera disappears under glass, the island becomes a *pure software widget with a memory of its hardware origin* — like the home-button gesture bar that outlived the home button.

---

## Part 9 — Synthesis: Why This Matters

**The Dynamic Island is a case study in five transferable principles:**

1. **Turn constraints into signature moves.** The cutout was a defect; Apple made it the brand. (Honor had the capsule first; Apple had the *story* and the *system*.)
2. **Platforms beat pixels.** ActivityKit/Live Activities — not the animation — is why it survived. Android's parallel lesson: Google fixed the data layer (Live Updates) 3 years after Apple; OEMs without APIs shipped toys.
3. **Motion is meaning.** Spring physics, vessel-leads-content choreography, sub-pixel AA: the feel *was* the feature.
4. **Ambient > interruptive.** Persistent, glanceable, dismissible state beats popups — the same insight as Moto Display, Live Tiles, and LG's Second Screen, finally executed at scale.
5. **Everything becomes an island.** The pattern has already escaped hardware: any surface that can host a morphing, live, dismissible pill (browser, desktop notch, watch stack, car HUD, AR scene) becomes an island. The next frontier is **agent activity** — and whoever owns the island owns the attention layer of the AI era.

---

## Source Index (selected, with URLs)

**Official / technical**
- Apple Newsroom — Siri AI announcement: https://www.apple.com/newsroom/2026/06/apple-introduces-siri-ai-a-profoundly-more-capable-and-personal-assistant/
- Apple Developer — Live Activities HIG: https://developer.apple.com/design/human-interface-guidelines/live-activities
- Apple Developer — ActivityKit: https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities
- Android Developers — Live Updates: https://developer.android.com/develop/ui/views/notifications/live-update
- OneSignal — Android Live Update guide: https://documentation.onesignal.com/docs/en/android-live-notifications
- Google Blog — Android 16: https://blog.google/products/android/android-16/

**History & analysis**
- MacRumors — Dynamic Island guide: https://www.macrumors.com/guide/dynamic-island/
- MacRumors — How to use it: https://www.macrumors.com/how-to/use-dynamic-island-iphone-14-pro/
- CNET — What it does: https://www.cnet.com/tech/mobile/dynamic-island-is-one-of-the-most-helpful-parts-of-your-iphone-and-its-right-under-your-nose/
- COOL HUNTING — Dye & Federighi interview: https://coolhunting.com/tech/apples-alan-dye-and-craig-federighi-on-dynamic-island/
- 9to5Mac — "Years of discussion": https://9to5mac.com/2022/10/03/dynamic-island-ui/
- MacObserver — Notch history: https://www.macobserver.com/news/iphone-notch-history-how-apples-cutout-evolved-into-the-dynamic-island/
- HowToGeek — History of the phone notch: https://www-howtogeek-com.translate.goog/the-history-of-the-phone-notch/
- PhoneArena — History of the notch: https://www.phonearena.com/news/history-of-the-notch-and-bezel-less-smartphone-design_id105800
- TechCrunch — Status-bar critique: https://techcrunch.com/2022/09/14/dynamic-island-might-push-phonemakers-to-better-use-status-bar/
- XDA — Android competition editorial: https://www.xda-developers.com/apple-dynamic-island-utility-android-competition-editorial/
- PocketNow — LG V10 Second Screen: https://pocketnow.com/lg-v10-second-screen/
- PhoneArena — Honor's copy accusation: https://www.phonearena.com/news/Company-that-Apple-copied-Dynamic-Island-from-calls-it-out-for-lack-of-innovation_id148569
- Huawei Central — Honor capsule priority: https://www.huaweicentral.com/apple-stolen-dynamic-island-feature-from-huawei/
- BGR — Android island apps: https://www.bgr.com/2316305/apps-replicate-apple-dynamic-island-on-android/
- GadgetSpecs — 7 best Android islands: https://gadgetspecs.my/best-phones-with-dynamic-island-like-features-in-android/
- Android Police — OnePlus Live Alerts: https://www.androidpolice.com/oneplus-live-alerts-trump-iphones-dynamic-island/
- Android Central — Fluid Cloud: https://www.androidcentral.com/phones/oxygenos-14-dynamic-island-ui-clone
- 9to5Google — Samsung One UI 7 leak: https://9to5google.com/2024/07/25/samsung-iphone-dynamic-island-live-activities-one-ui-7-leak/
- World Today Journal — Moment Effects leak: https://world-today-journal.com/samsungs-moment-effects-dynamic-island-clone-leaked-for-possible-galaxy-s27-debut/
- Android Headlines — HarmonyOS Live Window: https://www.androidheadlines.com/2023/08/huawei-harmonyos-4.html
- 36kr — "Dynamic Island in the AI Era": https://eu.36kr.com/en/p/3863536003126278
- Android Police — Android 16 Live Updates: https://www.androidpolice.com/android-16-qpr-1-full-live-updates/

**Rumors & future**
- MacRumors — iPhone 18 Pro smaller island: https://www.macrumors.com/2026/02/24/iphone-18-pro-smaller-dynamic-island/
- Gadget Hacks — Evidence analysis: https://apple.gadgethacks.com/news/iphone-18-pro-smaller-dynamic-island-leak-what-the-evidence-shows/
- JerryCards — IR camera teardown analysis: https://www.jerrycards.com/news/iphone-18-pro-under-display-face-id-camera-smaller-dynamic-island-2026/
- AppleInsider — Days numbered: https://appleinsider.com/articles/26/03/26/iphone-dynamic-island-isnt-going-away-yet-but-its-days-are-numbered/
- MacRumors — Five devices in 2026: https://www.macrumors.com/2026/02/25/five-apple-devices-dynamic-island/
- MacRumors — Siri redesign: https://www.macrumors.com/2026/05/12/ios-27-siri-redesign/
- PhoneArena — Siri in island: https://www.phonearena.com/news/new-and-smarter-siri-now-lives-inside-dynamic-island-and-knows-you-personally_id180951
- Crast — Under-screen Face ID patent: https://crast.net/268217/under-screen-face-id-patent-suggests-what-could-be-the-next-generation-dynamic-island
- Mashable — 2027 under-display rumor: https://mashable.com/article/apple-kills-dymanic-island-under-display-camera
- heise — OLED MacBook island: https://www.heise.de/en/news/New-OLED-MacBook-Pro-How-the-Dynamic-Island-works-11513324.html
- Sammy Fans — Ambient Island WIPO: https://www.sammyfans.com/2026/08/14/samsung-galaxy-z-flip-may-adopt-ambient-island-and-potentially-three-cameras/

**GitHub / libraries**
- https://github.com/ajitpal/dynamic-island-android · https://github.com/agupta07505/SmartIsland · https://github.com/opencoredev/islandcn · https://github.com/topics/dynamicisland · https://github.com/warpirate/pillar-dynamic-island-for-windows · https://github.com/Fuwni/dynamic-island-windows · https://github.com/Zahwan316/liebert-dynamic-island · https://github.com/jackson-storm/dynamicnotch · https://github.com/eslam733/kde-dynamic-island · https://github.com/XaMiNeZH/eave · https://github.com/EmilM32/dynamic-island-svelte · https://github.com/Jinjiang/v-dynamic-island · https://github.com/ethxnn88/VisibleIsland · https://github.com/jhaemin/dynamic-island · https://www.cult-ui.com/docs/components/dynamic-island · https://smoothui.dev/docs/components/dynamic-island

**Culture**
- BGR — Twitter meme fest: https://www.bgr.in/news/twitter-meme-fest-is-back-after-the-iphone-14-series-apple-event-1322193/
- Basic Apple Guy — Dynamic Island Island wallpaper: https://basicappleguy.com/basicappleblog/the-dynamic-island-island
- TikTok — #dynamicisland / #dynamique-island discovery pages
- Dribbble — Uber Island concept: https://dribbble.com/shots/24522456-Uber-Dynamic-Island-Concept

**Critique**
- Medium/Design Nerd — UX flaws (thumb zone): https://medium.com/@design_nerd/why-apples-dynamic-island-ux-is-flawed-bf830305f5a7
- Atomic Media — "UX improvement?": https://www.atomicmedia.co.uk/insights/is-apples-new-dynamic-island-a-ux-improvement/
- r/apple — Notification Center complaints: https://www.reddit.com/r/apple/comments/xfwwyt/dynamic_island_makes_it_considerably_harder_to/

**Adoption / apps**
- Kanopy Labs — Live Activities metrics: https://kanopylabs.com/blog/how-to-build-live-activities-dynamic-island-features
- Appiod — Top 5 apps 2026: https://appiod.com/dynamic-island-apps-2026/
- iOSAppLists — Best island apps: https://iosapplists.com/best-dynamic-island-apps-iphone-2026/

**Windows/Mac roundups**
- Notchidex — Windows island comparison: https://notchidex.dev/blog/dynamic-island-alternatives-for-windows/
- getseam — Mac island apps: https://getseam.app/blog/free-dynamic-island-for-mac
- meowdoro — Mac island guide: https://meowdoro.com/guides/dynamic-island-mac.html

---

## Part 10 — Patent & Trademark Landscape

### 10.1 Patents (the technical moat)

| Patent / filing | Date | What it covers |
|---|---|---|
| Apple's original "hole in display with camera" concept | 2010 | Hardware form-factor foundation, 12 years before the brand |
| **"Methods and Configurations for Improving the Performance of Sensors Under a Display"** (US 12,201,004) | Granted Jan 14, 2025 | Removing *subpixels* (not whole pixels) + rerouting horizontal/vertical control lines + trimming touch mesh to let IR light through; nearest-same-color subpixel elimination keeps the image visually uniform. 7 inventors. |
| Under-screen Face ID + **movable transparent windows** (via Patently Apple / 9to5Mac) | Granted Feb 7, 2023 | A *next-gen Dynamic Island*: tiny transparent windows whose apparent size/position shift by selectively activating pixels; randomly rotated/offset "to increase non-periodicity"; non-linear edges; transparency gradients. Explicitly extends to **Watch, iPad, Mac, eyeglasses, mixed-reality headset, and vehicle HUDs**. Lists embeddable sensors: Touch ID, air gestures, pressure, IMU, health, lidar/ToF, humidity, gaze tracking. |
| **Black masking layer with transparent openings** (granted patent 11,864,452) | Jan 9, 2024 (5th granted under-display patent since Sept 2022) | Grid of high-transmittance apertures free of TFTs; diffraction-mitigation patches; *dual pixel-removal regions with complementary layouts* so two optical sensors can reconstruct one artifact-free image. Notes typical OLED stack = 13 layers cutting transmission to <20% visible / 80% IR loss. |
| Post-patent coverage (Patently Apple) | Sept 2022–Dec 2023 alone | **8 patent reports** on under-display Face ID/camera — the single most active Apple display-patent program of the era. |

**Strategic reading:** Apple's patents describe an island that is (a) *relocatable* — no fixed hardware anchor, (b) *multi-sensor* — a general under-display sensing window, and (c) *cross-device* — explicitly Mac, Watch, glasses, HUD. The physical pill is a temporary scaffold for a permanent capability: **a software-defined transparent window in the display.**

### 10.2 Trademark (the brand moat)

- **"Dynamic Island®"** appears in Apple's official trademark list as a registered mark, generic term "hardware and software feature."
- **Secret filing trick:** Apple first filed DYNAMIC ISLAND with the **Jamaican Intellectual Property Office on July 12, 2022** — two months *before* the iPhone 14 Pro launch — because Jamaica (like Liechtenstein, Trinidad & Tobago, Barbados, Peru) has **no online trademark database**; searches require an in-person visit to Kingston. Using §44(d) priority of the Paris Convention, Apple then filed at the USPTO on **Sept 9, 2022** (pre-order day), claiming the July priority date. (Same playbook used for iPhone 7 names in 2017; Google did it with Chromecast in Tonga.)
- China filings: multiple 灵动岛 / "DYNAMIC ISLAND" marks filed Sept 15, 2022 alongside A16 Bionic and Action Mode marks.
- **Why it matters:** OEMs deliberately avoid the name (Smart Capsule, Now Bar, Live Alerts, Dynamic Capsule…) — Apple owns the vocabulary, even when the mechanics are imitated. OSS projects add disclaimers: *"'Dynamic Island' is used descriptively; not affiliated with Apple."*

---

## Part 11 — Accessibility Deep-Dive (VoiceOver & Beyond)

**The verdict is nuanced: technically accessible, operationally awkward.**

- **Six Colors' Jason Snell (Feb 2023):** VoiceOver *does* read island content — explore-by-touch near the pill, or flick through the status bar; double-tap opens the app, double-tap-hold/rotor expands; rotor offers Activate/Dismiss. Surprisingly, VO is *better than the visual UI* in one way: swiping into the island while audio plays announces track+artist, whereas sighted users only see a thumbnail + waveform. Ending a Maps route from the expanded island saves multiple gestures. FlightAware/Flighty updates are a real time-saver for blind travelers.
- **The critical gap:** VoiceOver **does not announce that new information appeared on the island** (unlike notifications). Users must *hunt* for it — "it is not tapping you on the shoulder." Anthony Corona (2026): accessible but "not exactly intuitive from a non-visual workflow"; many blind users find the Watch, AirPods, or Lock Screen faster.
- **Real bugs:** AppleVis 2025 Report Card — one low-vision user rated island iPhones 3/5 because *"when things pop up in the Dynamic Island, it entirely screws with the focus of VoiceOver."* iOS 18 beta reports: accessing the island from Home Screen/folder with VO **crashed VoiceOver back to the lock screen**. Apple Developer Forums: Live Activity updates cause VoiceOver to read compact leading/trailing text **2–4× per update** (duplicate-announcement bug tied to content updates, not update rate).
- **Design-side constraints:** Apple HIG requires 28pt-diameter adaptation for minimal views, no custom backgrounds, unified leading/trailing typography, content snug against TrueDepth with no padding — tight rails that third-party a11y work must respect.
- **Broader trend:** AppleVis' 2025 survey showed *declining* VoiceOver satisfaction YoY overall, with focus-jump bugs (partly island-related) as a recurring theme — evidence that the island's arrival added a new class of focus-management regressions.

---

## Part 12 — Regional & Market Context (2025–2026)

### 12.1 China — the imitation arms race with local branding
- Chinese OEMs run a **naming war**: Huawei "**Smart Island**"/Live View (furthest match to iOS per reviews — expands to cards with pause/stop, supports deliveries, rides, flights, custom third-party layouts on HarmonyOS 4+/EMUI 14+), vivo "**Atomic Island**", Xiaomi "**Hyper Island**"/Dynamic Capsule, Honor, OPPO, realme. Reviewers note some Chinese implementations now *exceed* the iPhone (dual-app display, lyrics in capsule, AI suggestions) — "genuine improvements, not just copies."
- **Samsung deliberately diverges** in China-facing comparisons: S25 Ultra/One UI 8 shows info top-left rather than a camera-wrapping island — proof the industry has *not* uniformly adopted Apple's exact form.
- Market backdrop: Q3 2026 mainland China shipments −12% YoY (59.3M, lowest Q3 since 2013) on memory-cost inflation; Huawei #1 (21%), Apple #2 (20%). AI-agent task completion and cross-app integration are now the OS battleground — the island is becoming the *stage* for that fight (Digital Chat Station: HyperOS shipped "AI assistant on the island" before iOS 27).
- 28% of Chinese consumers would switch brands for better AI features (Omdia) — islands as AI surfaces are becoming a purchase driver.

### 12.2 India — where the mid-range island lives
- India ≈ 11% of global shipments; 2026 down ~13% YoY on memory prices (sub-₹15k segment hardest hit, −45% in Q2 2026).
- The **$200–399 band** (≈⅓ of Indian shipments) is exactly where Xiaomi Dynamic Capsule, realme Mini Capsule, OPPO Smart Capsule, and OnePlus Live Alerts compete — i.e., the island feature is now a **mass-market Android battleground**, not a flagship luxury.
- India = 42% of realme's global volume, 33% of vivo's, 29% of OnePlus', 25% of OPPO's → feature decisions made for India shape global mid-range island quality.
- OnePlus' earliest third-party Live Alerts integrations were literally **Swiggy and Zomato** — island features localized to Indian food delivery before Uber/Google Maps support.

### 12.3 Global budget tier: the clone you've never heard of
- **Infinix "Magic Ring"** (Smart 8/20, Hot 40/70, Note 40/60) — face unlock, calls, charging, recording.
- **TECNO "Dynamic Port"** (HiOS: Spark 20/30, Camon 30–50, Phantom) — charging, face-recognition progress, call duration, media.
- **itel "Dynamic Bar"** (A70, P55+, A100 Pro) — the cheapest genuine island in the world.
- **realme Mini Capsule** on C53/C55/C67/C75/C85 + Narzo — charging, SuperVOOC alerts, steps, weather.
- **Huawei Live View** — closest to iOS parity on Android-side skins.
- **Market context:** Counterpoint/Omdia — global smartphone market hit lowest Q3 since 2012 (−19% YoY, Q3 2026) on memory costs; premium resilient, mass market crushed. Paradox: island features keep *trickling down* even as the entry tier shrinks, because they're cheap software differentiation.

---

## Part 13 — Developer's Guide (ActivityKit / Live Updates) — Condensed Playbook

### 13.1 iOS / ActivityKit architecture
```
ActivityAttributes (static, Codable)     — order #, restaurant, immutable
└── ContentState (dynamic, Codable+Hashable) — ETA, step, distance  ← keep MINIMAL
Views: DynamicIsland { leading, trailing, center, bottom } + compact + minimal + expanded
Lifecycle: Activity.request() → activity.update() / push-to-update → activity.end()
```

**Hard rules & limits:**
- Start only in **foreground** (or push-to-start, iOS 17.2+ / scheduled start).
- Per-activity **push token ≠ app push token**; rotates; invalidates on end. Register via `activity.pushTokenUpdates`.
- APNs headers: `apns-push-type: liveactivity`, `apns-topic: <bundle-id>.push-type.liveactivity`, priority 5 or 10. **Payload ≤ 4KB** (aim <1KB; diffs only).
- Update throttle ≈ **1/15s** unless `NSSupportsLiveActivitiesFrequentUpdates = YES` (still budgeted; Low Power Mode reduces it).
- Duration: **12h cap** (iOS 18+; was 8h) → auto-ends; Lock Screen persistence +4h (`dismissalPolicy: .default/.immediate/.after`).
- `staleDate` → `context.isStale` → show "Updating…" fallback. End on *every* terminal path (success/error/cancel/logout) or it lingers on Lock Screen.
- iOS 18+: `.standard` vs `.transient` presentation persistence; `supplementalActivityFamilies` (.medium iOS/macOS, .small watchOS).
- Broadcast-channel updates (WWDC26) for thousands of concurrent identical activities (sports) — subscription model instead of per-device push.
- **Common mistakes:** 4KB overshoot; caching dead tokens; fixed-frame text clipping the island; pushing every GPS tick (batch 5–10s; use `Text(date:style:.timer)` for clocks); heavy logic in widget views; cross-platform (RN/Flutter) teams managing lifecycle in JS/Dart instead of native; no fallback when app suspended.

### 13.2 Android / Live Updates architecture
- Requirements: `Notification.ProgressStyle` (or Standard/BigText/Call/Metric), `FLAG_ONGOING_EVENT`, contentTitle, **no** customContentView, not group summary, not colorized, channel ≠ IMPORTANCE_MIN.
- Manifest: `android.permission.POST_PROMOTED_NOTIFICATIONS` (non-runtime).
- Request promotion: `EXTRA_REQUEST_PROMOTED_ONGOING` / `NotificationCompat.Builder#setRequestPromotedOngoing(true)` (API 36.1 / androidx.core 1.17+).
- Helpers: `Notification.hasPromotableCharacteristics()`, `NotificationManager.canPostPromotedNotifications()`, settings intent `ACTION_MANAGE_APP_PROMOTED_NOTIFICATIONS`.
- Rules: ongoing + user-initiated + time-sensitive only; **no ads, no promos, no chat messages, no ambient info**; status chip ≤96dp with `setShortCriticalText`; users can demote/dismiss — don't repost dismissed.
- Version split: Android <16 QPR1 still renders as ordinary ongoing notification → keep both paths; OEM eligibility varies (Pixel yes; Samsung gates 3rd-party Live Notifications behind "Live notifications for all apps" dev toggle for Now Bar).

### 13.3 Third-party Android islands (overlay apps)
Three-permission stack: `SYSTEM_ALERT_WINDOW` (draw over apps) + Notification Listener (read alerts) + Accessibility Service (gestures over cutout). `DisplayCutout API` (Android 9+) supplies cutout geometry. Red flags: lock-screen ads, 2-year-stale builds (OEMs break overlays via OTA background-kill policies — Xiaomi Autostart, Samsung Sleeping apps). dynamicSpot ($4.99 Pro) and Action Notch (1M+ downloads, 4.57★) are category leaders; open-source ajitpal/SmartIsland offer the privacy-first alternative (no internet permission).

---

## Part 14 — OEM Head-to-Head Quality Matrix (2026)

| Implementation | Animation polish | 3rd-party support | Customization | Battery | Standout weakness |
|---|---|---|---|---|---|
| **Apple iOS (native)** | ★★★★★ (dedicated sub-pixel AA, spring physics) | ★★★★★ (ActivityKit standard) | ★☆☆☆☆ (no global off, no reorder) | ~0 idle (OLED off) | Reachability; ads abuse |
| **Xiaomi Dynamic Capsule** (14T Pro etc.) | ★★★★★ (best on Android per 4-week tests) | ★★★★ (Spotify, YT, Maps, Grab, FoodPanda) | ★★★★ (per-app, speed, disable) | 1–3%/day | MIUI learning curve; bloat |
| **OPPO Smart Capsule** (Find X9) | ★★★★★ | ★★★★ (dual-app display) | ★★★★★ (best-in-class) | 1–3%/day | Only upper-tier models fully |
| **Huawei Live View** | ★★★★ | ★★★★ (deliveries, rides, flights) | ★★★ | moderate | HarmonyOS-only |
| **Realme Mini Capsule 2.0** | ★★★★ | ★★ (mostly first-party) | ★★ | low | Budget positioning |
| **OnePlus Live Alerts** | ★★★½ | ★★ (Swiggy/Zomato early; Maps/Uber late) | ★★★ (tap/hold behavior configurable) | low | YouTube Music gap |
| **Samsung Now Bar** | ★★★ (conservative) | ★★→★★★ (19→35 apps by One UI 8; 3rd-party via Android 16 API) | ★☆ (no resize/reposition) | **<1%/day (most efficient)** | Lock-screen/AOD-first, not camera-wrap (until "Moment Effects") |
| **Nothing Dynamic Spot+Glyph** | ★★★ | ★★★ | ★★★ | **5–8%/day (Glyph LEDs)** | Camera quality; battery |
| **vivo Smart Notch** | ★★ | ★★ | ★☆ | moderate | "Half-baked" reviews |
| **POCO clone** | ★½ | ★ | ★ | buggy drain | Ads; crashes until reboot |
| **dynamicSpot (app)** | ★★★ (close to native) | ★★★★★ (uses Android's universal notification system — *broader than Apple's opt-in Live Activities*) | ★★★★ | moderate | Needs 3 sensitive permissions |
| **Top Android vs iPhone** | 90–95% as good (gadgetspecs 4-week panel) | iPhone wins system consistency; Android wins customization + sometimes app coverage | | | |

**Architectural asymmetry worth noting:** Android overlay apps inherit *all* notifications for free (universal listener) while Apple requires per-app ActivityKit adoption — Android's ceiling is higher for breadth, Apple's floor is higher for quality.

---

## Part 15 — Samsung Now Bar: The Anti-Island That Won

Samsung's path is the most instructive counter-strategy:

1. **One UI 6/7 (2024):** Ice Universe confirmed Samsung would **not** copy the island — instead an ellipse status chip for calls/stopwatch/recording.
2. **One UI 7 (Jan 2025, S25):** **Now Bar** = pill widget at the **bottom of the Lock Screen + AOD** (not around the camera) — music, timers, sports (Google Sports "Pin live score"), Maps, modes/routines. Expand by tap, stack+swipe between activities, long-press dismiss. Settings: *Lock screen and AOD → Now bar → per-app toggles*.
3. **App growth:** ~19–20 apps (June 2025: Samsung apps + Google Sports/Maps + Uber, Uber Eats, Waymo) → **35 targeted by One UI 8** (Android 16 Live Notifications API opens the floodgates).
4. **One UI 8 (Z Flip 7):** Now Bar reaches the **cover screen**.
5. **"Moment Effects" (leaked Nov 2026):** finally the camera-wrapping animated pill on Live Notifications — One UI 9.5 / Galaxy S27.

**Lesson:** Samsung avoided fragmenting its lock-screen design language, grew utility *first*, standardized on Google's API, and only added the camera-wrap visual when the platform API made third-party support free. Form followed data layer.

---

## Part 16 — Consolidated Future-Feature Wishlist (from patents, concepts & user demand)

**High-probability (platforms already moving):**
1. 4+ simultaneous activities; smaller hardware every year
2. AI agent task/permission surfaces (Siri AI ✓; Claude Code approvals ✓; more agents coming)
3. Full third-party Android parity via Live Notifications/Updates
4. Island continuation across Watch/Car/Mac/VR as one activity handoff
5. User controls Apple still lacks: global disable, reorder/pin activities, custom gestures (most-requested in Reddit threads)

**Medium-probability (patented or prototyped):**
6. Relocatable/movable island (transparent-window patents)
7. Island as teleprompter, camera-viewfinder HUD, Polaroid exit
8. Health/biometric ambient capsules; context-aware AI saliency ranking
9. Foldable cover-screen islands (Samsung "Ambient Island" WIPO; iPhone Duo side column)
10. Vehicle HUD islands (Apple patent explicitly lists heads-up displays)

**Speculative:**
11. Ad-free, user-owned island standards; regulatory right to disable (DMA pressure)
12. Holographic/projected islands for glasses; island as the universal agent command line
13. Endgame: cutout disappears ~2027–28 → island becomes a pure-software "memory" widget, like the home-indicator bar that outlived the home button

---

## Appendix — New Sources for Parts 10–16

- Apple trademark list: https://www.apple.com/legal/intellectual-property/trademark/appletmlist.html
- Justia TM 97750662: https://trademarks.justia.com/977/50/dynamic-97750662.html
- IPOsgoode — Jamaica filing strategy: https://www.yorku.ca/osgoode/iposgoode/2022/10/17/apples-dynamic-use-of-trademark-law-and-jamaica-for-its-dynamic-island-feature/
- MacObserver — hidden TM: https://www.macobserver.com/news/apple-hid-dynamic-island-trademark-behind-almost-forgotten-jamaican-search-requirements/
- PhoneArena — US 12,201,004: https://www.phonearena.com/news/patent-allows-under-display-face-id-iphone_id166708
- 9to5Mac — movable transparent windows: https://9to5mac.com/2023/02/07/under-screen-face-id/
- Patently Apple — 5th granted patent: https://www.patentlyapple.com/2024/01/apple-has-won-its-fifth-granted-patent-since-september-2022-regarding-a-future-iphone-with-its-face-cameras-under-the-display.html
- 9to5Mac — subpixel solution: https://9to5mac.com/2025/01/15/apple-may-have-solved-the-biggest-problem-with-embedding-face-id-in-the-display/
- Six Colors — VoiceOver review: https://sixcolors.com/member/2023/02/checking-in-on-the-accessibility-of-the-dynamic-island/
- AppleVis 2025 Report Card: https://www.applevis.com/blog/apple-vision-accessibility-2025-applevis-report-card
- Apple Dev Forums — duplicate announcements: https://developer.apple.com/forums/thread/719235
- AppleVis iOS 18 VO crash: https://www.applevis.com/blog/ios-18-ipados-18-accessibility-summary-voiceover-braille-issues-improvements
- Omdia China Q3 2026: https://www.mobilityindia.com/mainland-china-smartphone-shipments-drop-to-lowest-q3-level-since-2013-omdia/
- Counterpoint India Q2 2026: https://counterpointresearch.com/en/insights/india-smartphone-shipments-fall-10-percent-yoy-june-quarter
- Omdia India 2027 outlook: https://telecomlead.com/smart-phone/india-smartphone-market-2027-why-chinese-oems-need-better-growth-not-just-more-volume-127846
- Mix Vale — Chinese island naming war: https://www.mixvale.com.br/2026/04/30/chinese-smartphones-adopt-iphone-visual-features-and-create-their-own-identity-en/
- TechCartel — Infinix/TECNO/itel/Huawei islands: https://techcartel.net/top-android-phones-with-dynamic-island/
- Kanopy Labs — production ActivityKit guide: https://kanopylabs.com/blog/how-to-build-live-activities-dynamic-island-features
- WWDC26 — Live Activities essentials: https://developer.apple.com/videos/play/wwdc2026/223/
- Furkan Çetinkaya — production APNs/invalidation: https://furkan.one/blog/building-production-grade-live-activities-and-dynamic-island-in-ios-activitykit-apns-push-to-start-and-resilient-state-invalidation
- Apple skill (ActivityKit SKILL.md): https://github.com/dpearson2699/swift-ios-skills/blob/main/skills/activitykit/SKILL.md
- MakeUseof — Now Bar: https://www.makeuseof.com/use-now-bar-samsung-phone/
- Android Authority — Now Bar 35 apps: https://www.androidauthority.com/samsung-now-bar-double-apps-3580334/
- Samsung support — Now Bar setup: https://www.samsung.com/us/support/answer/ANS10004605/
- gadgetspecs.my — 4-week OEM matrix: https://gadgetspecs.my/best-phones-with-dynamic-island-like-features-in-android/
- Androxus — overlay permission stack: https://androxus.com/blogs/best-dynamic-island-apps-android

---

## Part 17 — Spatial Computing & Smart Glasses: The Island Escapes the Phone

### 17.1 Meta Ray-Ban Display ($799, Sept 2025) — "the glanceable island, worn"
- **600×600 monocular LCoS display in the right lens, 20° FoV, 5,000 nits**, positioned *off to the side* of central vision — Meta's director explicitly frames it: *"we designed this to be a glanceable display… you get in for seconds at a time, you get the information, then it's out of your way."* That is the Dynamic Island philosophy transplanted to the face.
- Content = short cards only: messages triage, navigation arrows, live captions/translations (20 languages by July 2026), camera viewfinder, album art, AI answer cards, calendar/stocks.
- **Sept 2026: "Mirrored notifications"** — phone notifications appear on the glasses as glanceable cards with per-app opt-out. This is literally *Live Activities for your face*.
- **Neural Band** (sEMG wristband): pinch-select, pinch-middle-back, finger-swipes — no line-of-sight hand tracking needed. The input model for a hands-down island.
- Limitation that echoes the island debate: at launch **only SMS/calls/Meta-app notifications** showed — reviewers flagged notification breadth as "the biggest issue," exactly the fragmentation problem Android OEM islands had before Live Updates.
- Competitor FoV ladder: Meta 20° < Even G2 27.5° < Rokid 30° < RayNeo Air 3s Pro 46° < XReal One Pro 57° — wider glasses become *more* island-like (floating cards), narrower ones *more* HUD-like.

### 17.2 visionOS — Apple's deliberate non-island
- Siri AI on Vision Pro is a **3D spatial object placed anywhere**, invoked by *looking at it and speaking* — not a 2D pill. Apple judged that on spatial canvases, anchoring to a screen edge is the wrong metaphor.
- Implication: the island is a **screen-bound paradigm**. It dies or transforms when displays stop being rectangles — but the *underlying contract* (glanceable, dismissible, live, peripheral) continues as spatial cards.

### 17.3 The patent foresight
Apple's 2023 transparent-window patent explicitly lists **eyeglasses, mixed-reality headsets, and vehicle HUDs** as target form factors — i.e., Apple has patented the island for the post-phone era. Combined with the Mac's arrival (Oct 2026) and Watch Smart Stack, the pattern is clear: **one activity contract, every surface** (phone → watch → car → computer → face).

---

## Part 18 — HCI Research Foundations (Why the Island *Works*, Academically)

The island didn't come from nowhere academically either — it operationalizes ~30 years of HCI research:

| Research thread | Key finding | How the island applies it |
|---|---|---|
| **Calm technology** (Weiser & Seely Brown, 1995) | Systems should move fluidly between center and periphery of attention | Island content lives in peripheral vision until it matters |
| **Ambient displays** (Georgia Tech, MIT Media Lab, CMU, late 90s–00s: Ambient Orb, Information Percolator, Live Wire) | Users absorb actionable info via light/motion/periphery with **dramatically lower cognitive overhead** than screen notifications | Morphing black pill = pre-attentive channel |
| **Glanceable interface research** (in-vehicle HUDs, wearables) | Primary message must land in **≈1 second**; use pre-attentive features (color, motion, position), not text layouts; calibrate to ambient context | Compact/minimal views sized for ~1s comprehension; motion announces updates |
| **Peripheral notification studies** | Wrist/peripheral delivery reduces compulsive phone-checking | Live Activities cut "where is my order" checks (15–20% support-ticket drop reported) |
| **Glance-session measurement** (Gouveia et al., UbiComp 2016; arXiv 2603.21609) | **60–70% of tracker sessions are "glances" (median ~5s)**; users glanced watches ~107×/day; 41% followed a notification; 10-min goals triggered walking within 1 min 29% of the time | Quantifies the island's actual usage mode: brief, repeated, context-triggered |
| **Nielsen Norman Group (2025, cited)** | Users report higher satisfaction with dynamic context-adaptive interfaces (~15% perceived efficiency gain) | Validates adaptive morphing over static banners |

**The theoretical tension worth naming:** calm-tech research says *communicate less, more quietly* — but the island is an *animated, attention-grabbing* surface, and its ad-abuse problem shows the risk. The island succeeds commercially because it's **delightful**; it succeeds academically because it's **brief**. The design frontier is keeping the second property while the incentive structure (apps wanting eyeballs) erodes the first.

**Design-spec numbers (Infinum/Swiggy case studies):** island height 36px; icons 24px bounding box; text 15pt/22 line-height; expanded ≤144pt (Lock Screen truncates >160pt); corner radius 44pt (matches TrueDepth hardware); leading+trailing must read as *one* piece of information; **illustration-first hierarchy** (Swiggy put ETA/progress-bar below illustration weight to avoid "progress-bar anxiety" when updates stall).

---

## Part 19 — Social Culture Deep-Dive: China, India, and the Widget Economy

### 19.1 China (灵动岛, "Língdòngdǎo")
- **Launch-day Weibo hot search** (Sept 7, 2022); rival **ZTE trolled Apple by branding its full-screen design "无岛" ("no island")** hours after the keynote.
- Zhihu/Douyu debate centered on whether Android could ever copy it well — consensus then: no (Android lacks the Face-ID sensor stack + motion polish), a take that aged poorly.
- **Xiaomi Community petition** to add the island to Mi 12S series gathered **2,000+ upvotes**; Xiaomi declined → Coolapk developer built **"灵动鸟" (Dynamic Bird) desktop widget**, 140,000+ downloads — the Chinese precursor to the Play Store overlay scene.
- **vivo OriginOS "原子通知" (Atomic Notification)** was praised domestically as the closest design-philosophy match *before* Chinese OEMs standardized their own island names.
- **Pixel Pals went viral in Chinese tech media** (Sina, 36kr) as the "best creative use" of the island — Tamagotchi-on-the-pill became a template.
- By 2026: island naming war (Part 12) + **island-themed theme stores** — Chinese users treat iOS animation fidelity as a benchmark; volunteer theme communities replicate iOS island behaviors "with impressive fidelity."
- Early-API frustration (Sept 2022, QQ/Nanfang Daily): WeChat/Douyin couldn't "上岛" (board the island) until iOS 16.1 — white notification banners clashing under the black pill was the top domestic complaint.

### 19.2 India — the customization & content market
- India = **world's largest Instagram Reels market (413.85M Reel users)**; Hindi + regional-language (Tamil/Telugu/Kannada/Marathi) short-video tutorials are a primary discovery channel for iPhone tricks — "dynamic island setup," "charging island," "island widgets" are durable Reels/Shorts formats alongside global TikTok #dynamicisland.
- Indian creator economy angle: bilingual Hinglish tutorials outperform pure-English; island customization codes (iScreen "mag222"/"mag123") spread through exactly these reels.
- Market reality check (Part 12): Apple = only ~6% of India's shipments, but Ultra-premium (>₹45k) is the resilient tier where island iPhones sit; meanwhile **71% Indian market share belongs to Chinese OEMs** whose mid-range capsules are the island most Indians actually touch.

### 19.3 The widget economy around the island (a real business category)
| App | Model | What it sells |
|---|---|---|
| **Pixel Pals** (Christian Selig, ex-Apollo) | Free + $1.99/mo, $14.99/yr | Tamagotchi pets *living on the island*; spun out of Apollo Sept/Oct 2022; **was 40% of Apollo's revenue**; standalone app → ~**50K subscribers, 3.33M installs, ~$625K/quarter** (Apptopia), on track for ~$1M ARR (The Verge, Oct 2023) — proof the island creates standalone indie revenue |
| **iScreen** (Xiamen ShenZhuo) | $7.99/mo, $19.99/yr | Pet/Plant/Animation/Charging/Panel/Calendar/Launcher/Timer/DIY islands; share-codes ("mag222") as a viral distribution mechanic; fully adapted for iPhone Duo & iOS 27 (Nov 2026) |
| **Island Widgets** | $3.99/yr | Activity, weather, photos, launcher, stocks, heart-rate capsules |
| **MicoWidget, Widget Lab, Widget Able, Themify, iScreen** | mix | Stickers/emojis on the pill, couple-widgets, mood islands |
| Charging Island genre | often free w/ ads | Character pops up on plug-in — "makes charging feel like a tiny reward"; the single most-shared island customization on Reels/TikTok |

**Pattern:** Apple's Live Activities API unintentionally created a **micro-SaaS category** — personalization of a system surface Apple itself doesn't let you customize. The island's rigidity (black only, no user themes) is exactly what the third-party economy monetizes.

---

## Part 20 — Fresh GitHub Finds (Nov 2026 wave)

| Repo | Platform | Notable |
|---|---|---|
| **renish-1111/dynamic-island** | GNOME 45–50 | Full *notification takeover* (pill replaces banners), urgency red-glow for HIGH/CRITICAL, queue with unread badge + per-app mute, MPRIS media pill with seek bar, album-art pulse; `dynamic-island@claude.local` (AI-built) |
| **sharifmdathar/dynamic-island-omarchy** | Omarchy/Hyprland bar widget | Collapses to zero width when idle; theme-aware (no hardcoded colors); label modes (title/artist/album); IPC (`omarchy-shell island state`) — islands as *programmable* surfaces |
| **eohashzinXD/DynamicIsland** | **Samsung One UI 7/8/9 via LSPosed** | Runs *inside System UI*: replaces Now Bar capsule with camera-wrapping pill + cards for every ongoing activity; OTP codes get Copy buttons; rubber-band card dragging; importance stack (calls > heads-up > nav > recording > timers > music); no network permission |
| **Shivam5560/GlassLauncher Phase 3** | Android launcher overlay | Island + iOS-style Control Center + Notification Center with per-app stacks; `TYPE_ACCESSIBILITY_OVERLAY` with DisplayCutout calibration sliders; hides on lock screen/landscape/games; unit tests (IslandArbiterTest for priority/split-slot rules) |
| **sadeeshasathsara/dynamic-island-on-windows** | Win11/.NET 8 WPF+WinRT | Replaces native toasts entirely (registry DND suppression); deterministic per-app accent colors; layered architecture (Core/Services/UI) — islands as *notification infrastructure*, not decoration |
| Earlier wave (recap) | | ajitpal (MIT, offline), SmartIsland (GPL), PILLAR (Tauri/Rust), Atoll (.NET), Liebert (Rust cross-OS), islandcn (React/shadcn), DynamicNotch (macOS), 5 Linux variants |

**Emerging meta-trend:** 2026's repos are **system replacements** (take over notifications, control centers, SystemUI) rather than cosmetic pills — the island is maturing from *feature* to *shell*. Also notable: several repos are explicitly AI-authored (`@claude.local`, agent-built), mirroring the vibe-coding → agent-approval-island loop (Part 8).

---

## Part 21 — Final Master Timeline (all sources consolidated)

| When | Milestone |
|---|---|
| 1995 | Weiser/Seely Brown "calm technology" |
| 1996–2000s | Nokia/BlackBerry LED beacons; status bars |
| 2008–2012 | HTC TouchFLO/Sense live surfaces; TouchWiz widgets |
| 2010 | Apple patents "hole with camera inside"; Windows Phone Live Tiles |
| 2013–16 | Moto Display/Nokia Glance/AOD; **LG V10/V20 Second Screen**; Samsung Continuum earlier |
| Aug 2017 | Essential Phone & Sharp Aquos S2 — first modern notches |
| Nov 2017 | iPhone X notch |
| Dec 2018 | Galaxy A8s & **Honor V20 punch-hole + "Smart Capsule"** |
| 2018 | Android 9 DisplayCutout API |
| 2019 | Smart Capsule priority claim begins (Honor) |
| 2020–21 | Under-display cameras (ZTE, Samsung) |
| Jul 12, 2022 | Apple files DYNAMIC ISLAND trademark **in Jamaica** (hidden) |
| Sept 7, 2022 | iPhone 14 Pro + Dynamic Island unveiled; memes explode |
| Sept 9, 2022 | USPTO filing (priority to Jamaica) |
| Sept 12, 2022 | MIUI theme already clones it |
| Sept 16, 2022 | Selig's Pixel Pals cat tweet → viral |
| Sept 2022–2023 | 8 Apple under-display patents; ZTE "无岛" troll; Xiaomi Community petition → 灵动鸟 |
| Oct 2022 | First API opened (iOS 16.1 beta); Dye/Federighi interviews; Dynamic Island Island wallpaper |
| 2023 | Fluid Cloud (OnePlus), Mini Capsule (realme), Live Window (Huawei), Smart Capsule accusation (Honor CEO); island spreads to all iPhone 15 |
| Feb 2023 | Movable transparent-window patent |
| 2024 | Pixel Pals ~$1M ARR; Live Alerts rename (OxygenOS 15); VisibleIsland/mineland jailbreak scene; Samsung One UI 7 rumor cycle; Flyme live notifications |
| Jan 2025 | US 12,201,004 subpixel patent; Samsung Now Bar ships (S25) |
| Jun 2025 | Android 16 Live Updates (limited) → QPR1 full (late 2025) |
| Jun 8, 2026 | WWDC: **Siri AI lives in the Dynamic Island** |
| Sept 9, 2026 | iPhone 18 Pro: smaller island, IR cam under glass, **3 Live Activities** |
| Sept 2026 | Meta "mirrored notifications" on glasses |
| Oct 28 / Nov 6, 2026 | **MacBook Pro PROLED XDR — first native Mac island** |
| Nov 2026 | Samsung "Moment Effects" leak (S27); AI-built GNOME islands; macOS 27.3 beta |
| Dec 2026 | macOS 27.3 stable expected (menu-bar Live Activities for all Macs) |
| 2027–28 | Rumored: full under-display Face ID + camera; 20th-anniversary iPhone "slab of glass"; island survives as pure software |

---

## Closing Thesis

The Dynamic Island is best understood not as a feature but as a **three-layer stack** that other companies are now replicating at different depths:

1. **Hardware layer** — a cutout to hide (dying; will be gone by ~2028)
2. **Surface layer** — a morphing pill that shows live state (won; copied by 15+ OEMs and every desktop OS)
3. **Contract layer** — *ongoing, user-initiated, time-sensitive, glanceable, dismissible, ad-free* information that follows you across devices (the real prize; Apple has ActivityKit, Google has Live Updates, Samsung/OnePlus/Xiaomi have skins, and AI agents are about to demand it)

Whoever controls layer 3 controls the attention channel of the ambient-computing era. The island started as an apology for a hole in the glass — and became the front door of the AI operating system.

---

---

## Part 22 — Per-App Design Teardowns (How the Best Apps Actually Use the Island)

### 22.1 Flighty — the reference implementation (Apple Design Award 2023)
- **Auto-start rule:** Live Activity begins **3 hours before departure** — captures the entire airport-stress window (delays, gate changes, seat number).
- **Offline problem → island solution:** "Whenever someone takes off, we have to assume we won't see them again until they land." Before takeoff the island switches to **progress bars + a circular minimal-view chart** tracking flight duration using *estimated* data.
- **The famous hack:** Live Activities updates ride the **same protocol as iMessage** → Flighty pushes updates over airlines' **free messaging-only Wi-Fi while the phone is in Airplane Mode** (JetBlue, Delta, Alaska, Southwest, United) — a 4KB payload sneaking through iMessage lanes (Nov 2022).
- **Design philosophy:** modeled on **airport split-flap boards** — "one line per flight; they've had 50 years of figuring out what's important." Concept phase demands **20 design sketches per idea** ("what fits on a sheet of paper").
- **Behavioral goal (Ryan Jones):** *"There's something comforting about information always being there"* — eliminate the 32→29-minute re-check compulsion.

### 22.2 Uber — WWDC's poster child (shipped Feb 2023)
- **Priority stack** (their own P0/P1/P2 labels):
  - **P0:** time-to-pickup / destination countdown — the "should I go outside now" question
  - **P1:** license plate + vehicle photo, driver name/photo — real-world identification & safety
  - **P2:** trip progress bar with a **non-linear display curve: the last 20% of the bar = the final 2 minutes** regardless of total trip length (arrival anxiety compresses at the end)
- **Engineering pain (Uber Engineering blog):** Live Activities have **no network, no state, no back-channel**. Solutions:
  - **App Groups** shared directory: main app serializes driver/vehicle image URLs to disk; the widget reads them
  - **Background-entitlement reliance was a bug magnet** during beta ("activity stopped updating / never dismissed") → switched to backend **push-to-update**
  - **Server-driven DSL:** a "semi-descriptive" language containing *only* UI elements legal in Live Activities (no text fields/segmented controls), shared across iOS + Android push — one content pipeline, two platforms
  - **OOA ("Out Of App") Service:** dedicated backend that decides whether a state change is *important enough* to spend an APNs update on, and **debounces** rapid successive changes — an editorial layer between the app and the island
- **Result:** the single most-copied pattern in the category (Lyft, DoorDash, Swiggy).

### 22.3 Lyft — mini-app architecture + protobuf discipline
- Treated each Live Activity as a **"mini app"** running above the main app — mirroring their org structure (multiple teams, independent ownership).
- **Fully server-driven UI (SDUI)** reusing existing SDUI models; **protobuf encoding** to squeeze under the **4KB payload cap**.
- **RichText component** (formatted text + image + timer) and a **proximity progress bar** ("how fast the car is approaching").
- **Two-image problem:** couldn't reliably show driver photo *and* car photo → sent **driver photo as base64 inline in the APNs payload** (instant, no download) and accepted the car photo as secondary — a deliberate UX priority encoded into a payload budget.
- Images only downloadable while app active/backgrounded → App Groups file handoff again.

### 22.4 Swiggy — constraint-first visual design (India's flagship)
- **Anti-anxiety hierarchy:** the obvious choice (ETA number + progress bar as hero) was rejected — "user anchors to a progress bar that stalls → unnecessary anxiety." Swiggy made **illustrations the hero**, demoting progress/ETA weight while keeping them present.
- **Glanceability as the goal:** illustrations communicate order state *without* being over-specific — precisely the pre-attentive HCI principle from Part 18.
- **Four presentations designed as a set:** compact (icon left / ETA right), minimal (icon only), expanded (full status card), Lock Screen.
- **Unknown canvas:** admitted "we still don't know how many exact pixels can be used" — HIG leaves grey areas because the island *morphs* beyond its resting cutout size.
- **Failure handling mandated:** start-request can fail (user hit the 5-activity limit) — must surface *why* and offer an alternative, not loop silently.

### 22.5 Cross-teardown lessons (the island design playbook)
1. **Answer one question per surface** — Uber's P0 ("when do I leave?"), Flighty's ("when do I board?"), Swiggy's ("is it coming?")
2. **Design the offline/degraded state first** — Flighty's circular chart, Swiggy's illustration-first hierarchy
3. **Budget every byte** — 4KB forces protobuf/base64/DSL discipline; *the constraint improves the design*
4. **Server-side editorial control** — Uber's OOA service = "is this worth the island's attention?"
5. **Non-linear progress** — compress the anxious final stretch (Uber's last-20%-is-2-minutes)
6. **Never trust the app process** — push-to-update + disk handoff + every-terminal-path cleanup
7. **Auto-start on the real-world clock** (T-3h), not on app open

---

## Part 23 — The AI-Interface Thesis (Where This Is All Going)

The 2026 convergence — Siri AI in the island, Claude Code approvals in the Mac notch, agent task cards — points at a design problem the industry is only articulating now:

**Forbes Tech Council (Jul 2026): "Your AI Agent Needs an Interface That Moves"**
- Gartner: **>40% of agentic AI projects will be canceled by end-2027** — cost, unclear value, *and interface failure* cited; "the interface rarely gets attention, and in my experience, that is the part that fails first."
- Core argument: two variables are always moving — **the agent's confidence** and **the human's trust**. A static UI is blind to both.
  - High confidence + low risk → **action should recede** (get out of the way)
  - Low confidence → **sit higher in view, signal uncertainty, demand deliberate confirmation**
  - "You are not informing the person of the agent's confidence. You are **spending their attention where the risk is**."
- Trust must be a **dial** (review → suggest+edit → full auto), movable in both directions in one step.

**Why this is the island's next chapter:** the Dynamic Island is *already* the industry's best "interface that moves" —
- Morphs with context (idle → compact → split → expanded)
- Scales attention with importance (minimal bubble vs expanded card)
- Is dismissible, peripheral, and time-bounded

The natural synthesis: **the island becomes the confidence-calibrated surface for agents.** A routine agent action = a quiet minimal bubble; a risky action = an expanded card with deliberate confirm; agent progress = compact activity; failure = urgent alert state. Apple's Siri-in-island, Samsung's Moment Effects on Live Notifications, and the Claude Code notch approvals are all independent attempts at exactly this.

**Prediction stack (ranked by confidence):**
1. **High:** islands will standardize as *the* agent activity/consent surface on every OS (already happening)
2. **High:** per-agent confidence styling (color/scale/animation intensity) will emerge as a pattern within 18 months
3. **Medium:** OS-level "agent permission inbox" consolidated into one island queue with trust dials
4. **Medium:** regulation (EU DMA-style) will mandate user control over island placement/disable
5. **Speculative:** islands become programmable user-owned surfaces (the Omarchy IPC / open-shell direction) vs platform-owned

---

---

## Part 24 — Under the Hood: ActivityKit vs Android Live Updates (The Opposite Contracts)

The 2026 cross-platform reality: **the product requirement is identical; the contracts underneath are opposites** (freecodecamp React Native Live Activities Handbook).

### 24.1 The core asymmetry
| | iOS ActivityKit | Android 16 Live Updates |
|---|---|---|
| Who renders | **System-owned SwiftUI widget** (system launches a separate process, runs your pure-function closure, kills it) | Your app's ongoing notification, mutated in place |
| Who updates | **APNs push-to-update** — *your app code never runs* | Data-only **FCM message wakes a background service** — your code re-posts the notification every time |
| API surface | `ActivityAttributes` (static, immutable after birth) + `ContentState` (dynamic, replaced **wholesale** each update) | `Notification.ProgressStyle` + `setRequestPromotedOngoing(true)` + `POST_PROMOTED_NOTIFICATIONS` permission |
| Promotion surfaces | Lock Screen + Dynamic Island + StandBy | Status-bar chip + elevated lock-screen slot + notification shade top |
| Permission model | **Provisional first activity** (no prompt), user toggle after | Requires `POST_NOTIFICATIONS` (API 33+) **and** OS promoted-notifications setting |
| Lifetime | **8h active + 4h stale on Lock Screen** (12h total); iOS 18 extended update window to 12h | Runs for the activity's duration (no fixed 8h cap) |
| Payload | **4KB combined** static+dynamic+push | Notification-sized; protobuf/base64 discipline still applies in practice |
| Focus/DND | Persists through Focus modes | Persistent notification |

### 24.2 Hard-won engineering lessons (2026 field reports)
- **"When in doubt, put the field in ContentState."** A static field you later need to change costs you the entire activity stack (the courier-reassignment war story: `courierName` was static → couldn't express a driver swap → had to end + restart the card mid-delivery). A dynamic field costs a few bytes per push; a wrongly-static field costs everything.
- **The two compilations problem:** the app target and widget extension each compile their own copy of `DeliveryAttributes.swift`. Rename a field in one copy and both still compile — then the **system daemon throws at runtime**, where your breakpoints don't exist. The match is *structural* (type name + Codable shape), across a process boundary.
- **Widget closures are pure functions from state to view** — no `@State`, no timers, no network, no `onAppear` work. The system renders and caches; a push re-runs the closure.
- **Android's collapse-ID trick:** every update must carry the same deterministic notification ID (derived server-side from the activity ID) or updates stack as new notifications instead of landing in place — the entire point of a live surface.
- **Backports:** `androidx.core` 1.17.0 added `Notification.ProgressStyle` for pre-36 compile targets; pre-Android-16 devices gracefully degrade to a plain ongoing notification with a determinate progress bar (no chip, no promotion).
- **Push budget (iOS):** high-priority ActivityKit pushes count against an hourly budget; Apple recommends `apns-priority 5` for routine updates (doesn't count) and reserving `priority 10` for what matters now. **Push-to-start tokens** (iOS 17.2+) let a server start an activity with the app never opened.
- **Cross-platform SDKs exist** (Shiny/.NET, Expo, CleverTap, OneSignal, Customer.io, Sendora) — all hit the same wall: iOS needs a compile-time concrete `Codable` type, so generic wrappers flatten app fields into string dictionaries and eat the 4KB cap faster.

### 24.3 Rules the OS enforces (and how users fight them)
- **HIG bans:** no ads/promotions in Live Activities (Duolingo was caught red-handed running a "Super offer" ad through the island, Jan 2026 — a guidelines violation); avoid sensitive info (Lock Screen is public); don't duplicate the same content as both notification and Live Activity.
- **The battery lever:** `More Frequent Updates` (per-app) is the officially-documented battery trade-off — Apple warns it "can drain the battery faster." Combined with Always-On Display, Live Activities were named in iPhone 14/15 battery-saving guides (MacRumors, Oct 2023).
- **Measured cost:** island + AOD overhead is real but small — roughly **1–2%/day** typical (macswire); the bigger AOD draws are wallpaper-on (0.8%/h vs 0.6%/h off, PhoneBuff) — DXOMARK measured AOD as up to **4× standby drain** in worst-case always-on tests (iPhone 14 Pro: 122h with AOD vs 466h without).
- **Launch-era bugs (Oct 2022):** Forbes documented graphics glitches — bubble moving to the wrong place, sticking mid-animation, refusing to close — plus battery drain complaints in the first weeks; Reddit's early verdict: *"I'm using the Dynamic Island less than I expected"* (no persistence, 5-second auto-dismiss of controls, distracting equalizer).
- **Stuck-activity failure mode:** a crashed app can leave an **orphaned activity** occupying an island slot, blocking new activities until released — now a standard troubleshooting category (macswire iPhone 17 guide).
- **2026 capacity upgrades:** iPhone 18 Pro's narrower island holds **three simultaneous Live Activities** (was two) — but a code explorer found the third slot only ever goes to a **system** activity (navigation etc.), so third-party apps still max at two. iPhone Duo puts the island on the **outer right edge** of the foldable.

---

## Part 25 — Category Deep Dives (Sports · Airlines · Finance · Fitness)

### 25.1 Sports — the highest-frequency glance
- **Apple Sports** (free, Feb 2024) made Live Activities the *primary* interface: follow teams → games appear in island automatically; v4.5 (Oct 2026) added **key stats during breaks in play** — using the moment when the clock has stopped and people actually glance — plus 5 more soccer leagues (monthly league additions since Jul 2026). **The Live Activity *is* the alert** — no push notifications at all in the app; "a score that changes in one panel is easier to read than a stack of banners."
- **Coverage:** NFL, NCAAF, MLS, MLB, NBA, WNBA, NWSL, Premier League, Bundesliga, LaLiga, Liga MX, Ligue 1, Serie A + expanding global leagues; on Apple Watch via watchOS 11 (no separate watch app).
- **ESPN** added Live Activities (per-favorite-team toggles, modify-alerts menu) — Reddit consensus: *"MLB live activities suck compared to Apple Sports"*; theScore/Bleacher Report/league apps all shipped.
- **First-wave history:** iOS 16.2 (Dec 2022) put Follow buttons in the Apple TV app for MLB/NBA/Premier League — removed in iOS 18 when Apple Sports took over.
- **Community build (Nov 2026):** a vorssaint-utils PR adds island live scores from **ESPN's public undocumented scoreboard JSON** (no API key) — 10s refresh while live, 5s with page open, 20s in Low Power Mode, parsed defensively so an ESPN schema change degrades to a missing detail, not a blank island.
- **UX pattern:** swipe left/right between multiple followed games in the island; one-to-two "actually watch" clubs advised — a busy Saturday with every switch on fills the Lock Screen.

### 25.2 Airlines — the killer category after rideshare
- **United (May 2023): first U.S. airline** with Live Activities. Numbers: customers open the flight-status page **~800,000×/day**; **65M+ travelers** used the feature in its first year; ex-COO Linda Jojo (2026): app users **save up to 30 minutes** on average airport time. Shows boarding countdown, gate, seat, boarding pass (swipe to open), in-flight countdown-to-landing, then **baggage carousel**.
- **Flighty's T-3h** pattern became the industry standard: **Delta** starts its island timeline **3 hours before departure** (pre-boarding → boarding zones → gate → in-flight → carousel).
- **iOS 26 Wallet boarding passes** turned the *pass itself* into a Live Activity: **United first** (Oct 2025), then Air Canada, **Delta** (server-side rollout, no app update) — flight number, gate, boarding time, one-tap Maps directions to terminal, Find My/AirTag bag tracking, and **shareable flight tracker via iMessage** (companion sees live status minus your seat/boarding group). 8 more airlines committed (American, JetBlue, Southwest, Lufthansa, Qantas, Virgin Australia, Jetstar…).
- Delta: **97% of Medallion members** use the app day-of-travel; Live Activities + Android Live Updates both cited as core engagement.

### 25.3 Finance — the category that mostly *didn't* happen (yet)
- As of mid-2026, **Live Activity support in consumer finance remains uneven** — most majors (YNAB, Monarch, PocketGuard, Spendee, Goodbudget, Honeydue) chose **widgets** instead. Two structural reasons: bank-sync latency (minutes-to-hours) makes "live" figures stale, and manual-entry apps only update when the user types.
- **The patterns that do work:** *category cap warning* in the compact island (catch mid-purchase) vs *monthly burn-rate fraction* on the Lock Screen; Finny pairs tap-to-track/AI entry so the island figure reflects **actual logged spend**, not eventual bank sync. Best practice: warnings at **80% not 100%** (time to adjust), one activity at a time, expire after the dinner-time peak.
- **Privacy design:** show a progress bar without dollar amounts — "behavioral nudge without exposing exact figures" (Lock Screen is visible to anyone nearby).
- **Payment confirmation** is the finance island that *did* ship: Apple Pay's Face ID swirl → green check in the island; Russian third-party island apps (Akira9021/Dynamic-Island) parse wallet/bank SMS + "Hold near reader" NFC screens to show **"Paid · amount"** the instant the wallet's checkmark appears — before the bank's own notification (which "often comes later or never"). India: OrbitPay demo puts **scan → pay → "✓ Paid · ₹240"** into a real Live Activity.

### 25.4 Fitness — the rest-timer empire
- The dominant pattern is boring and perfect: **rest timer + current set in the island**. Shipped by Progress (Ian Farr), Vora (voice-logged sets, StandBy-mode gym setups), WorkoutLive, Musklr, GymPsycho, and open-source Forge (coral `#ff6b4a` dumbbell, 64pt compact cap, `staleDate` = rest end so a locked phone redraws "Rest's up" without the app).
- **Apple's own Fitness app** adopted Live Activities with iOS 26.1 + AirPods Pro 3 heart-rate sensing — workout duration/type/pause on Lock Screen and island, part of Apple's shift **away from workouts being Apple-Watch-only**.
- **Cross-device rule:** the same activity renders on iPhone island, Lock Screen, **and Apple Watch Smart Stack / watchOS** (`.supplementalActivityFamilies`); one workout, three surfaces.
- **Steps-in-island** works but is fundamentally limited: 8h cap, push budget, "the system decides when updates land" — honest freshness beats fake per-step refresh (StepIsland/Upmoat design notes).

---

## Part 26 — The Rest of the World: OEM Deep Dives, Wearables, and the Design-Tool Layer

### 26.1 China's full OEM matrix (beyond Xiaomi/Honor)
- **Huawei — Live Window → Live View** (HarmonyOS 4, Aug 2023; the *left* side of the status bar, not center): real-time capsule for timers, screen recording, delivery, ride-hailing, flight departures; tap expands to interactive card with real controls (pause/stop screen recording). Ships across **phones, tablets, and smartwatches** — the first multi-device island. HarmonyOS ecosystem: **700M+ devices, 2.2M developers** at launch. **HarmonyOS 6.1 (testing, Mar 2026): swipe-to-hide privacy** — "I don't want others to judge what I am doing through the live view information… now I only need to swipe left or right to quickly hide it." (An island privacy affordance no other OEM has shipped.)
- **Realme — Mini Capsule:** one of the earliest (C53/C55/C67/C75/C85, select Narzo): SuperVOOC charge alerts, low battery, step achievements, weather — **budget-segment first**.
- **Infinix — Magic Ring:** face-unlock, calls, charging, voice recording (Smart 8/20, Hot 40/70, Note 40/60).
- **TECNO — Dynamic Port** (HiOS): charging, face recognition, call duration, media (Spark 20/30, Camon 30–50, Phantom).
- **itel — Dynamic Bar:** the feature reaching the **cheapest tier** (A70, P55+, A100 Pro) — "something that previously felt exclusive to premium devices."
- **Key structural gap:** OEM islands are mostly **first-party system alerts only** — third-party developer integration is "very rare" (vs iOS where Uber/etc. push directly). The Play Store (dynamicSpot etc., accessibility-overlay pills) fills the gap with *better* notification integration than factory islands on phones without one (Samsung/Pixel historically).

### 26.2 Wearables — the island reaches the wrist
- **Samsung Galaxy Watch:** Live Notification pill shipped *after* Apple's debut; **One UI 9.5 (beta Nov 2026) is repositioning it from left-side pill to center, wrapping the selfie camera** — literally adopting Dynamic Island geometry on the watch/phone, smaller than 9.0's version, "edges not adequately softened" per leaks. One UI 9 Watch (Wear OS 7) global rollout began Nov 17, 2026.
- **Wear OS 8 system status bar (Google, previewed Nov 2026):** a persistent bar at **12 o'clock** across apps — uniform clock typography + **one priority system icon at a time** (mic, location, connectivity, battery, airplane, DND) chosen by OS prioritization; auto-hides on scroll, returns after 2s idle; full-screen dialogs suppress it; `StatusBarSuppression` for immersive screens. Requires API 35+ / Compose for Wear OS 1.8.0-alpha02+. **Not in Wear OS 7.1 — planned for Wear OS 8.** This is the island philosophy applied to a round screen: *glanceable, priority-filtered, system-owned status*.
- **Apple Watch:** Live Activities arrive via watchOS 11 (Apple Sports scores, workouts) — no separate app; the island's data contract extends to the wrist for free.

### 26.3 Design-tool layer (how the industry prototypes islands)
- **Figma Community** is saturated: "iOS17 Dynamic Island Components" (safe-zone-marked iPhone 15 template + expanded/compact/minimal parts), "Dynamic Island Animation" (Shift+Space preview), "Dynamic Island – Status Bar Widgets Kit" (Apr 2026: "real-time, context-aware widgets that live right inside the Dynamic Island and status bar area"), Alejandro Ausejo's kit (1185284212197565174), 32+-variant kits, the official-style iOS 16/17 UI Kits.
- **Published pt-specs the kits encode:** compact leading/trailing ≈ **52×37pt** (14 Pro) / 62×37pt (Pro Max); minimal circle Ø37pt (up to 45pt); expanded small **84×371pt**, large **160–192×371pt**; icons 24pt, text 14–15pt/22pt line-height; **leave center-top space (sensors, no screen there)**; rounded icons preferred — and the honest caveat: *"it doesn't hurt to have a square-shaped image… one of the reasons many UX designers said it was bad UX by Apple — avoid it if your app doesn't require it, don't go with the trend unnecessarily."*
- The kits mark **why** the pattern is hard to design for: the island has no fixed canvas — it morphs — so designers prototype *states* (compact/minimal/expanded/split), not screens.

### 26.4 Honor's priority claim (settled)
Honor CEO Zhao Ming (MWC Shanghai, Jul 2023): *"Apple has stopped innovating"* — Dynamic Island copies Honor V20's **Smart Capsule (2019)**; PhoneArena notes the lineage honestly (V20 capsule → LG V10 secondary display before that) but also that "Honor left it half-baked and didn't even talk much about it." The claim is real prior art for the *hardware-adjacent pill*; Apple's irrefutable contribution remains the *morphing software surface* (Part 1, Layer 2).

---

---

## Part 27 — Consoles, TVs, and Calls: The Pattern Beyond Phones

### 27.1 PlayStation 5 — the first "Activity" platform (and its cautionary tale)
- Sony's **PS5 Activities** (revealed Oct 2020, shipped Nov 12, 2020) predate Dynamic Island by two years and are the closest console cousin: **Activity Cards** in the Control Center deep-link into specific missions/levels with **progress %, time estimates, objectives, and picture-in-picture Game Help videos** (PS Plus exclusive) — "a beacon for developers to point players toward objectives."
- **The decline arc:** the killer "Resume Activity" feature was **quietly removed** (Oct 2024) — the headline launch selling point — then cards began **showing 0% on completed activities** (FF XVI, Alan Wake II complaints, Dec 2024), some degenerating into redundant trophy lists occupying UI space. Sony's Feb 2025 beta restored "activity details fully displayed" with spoiler-hiding, but resume is gone.
- **Lesson for the island thesis:** an activity surface is only as good as its **data contract** — when the platform stopped enforcing the developer-side progress APIs, the cards rotted. (Contrast: Apple's 4KB/push-budget discipline keeps Live Activities honest.) Xbox's **Quick Resume** survived the same era because its contract is simpler (suspend state, not live progress).

### 27.2 Smart TVs — the slow arrival of the pill
- **Android TV / Google TV** has a top-right status strip (clock + icon quick-menu) and a **notification card at the top of the Home screen** (Spotify etc.), but no morphing pill — until **Google TV's Sept 2025 redesign**: navigation moved into a **pill-shaped bar at top** (Home/Live/Apps + a second pill for Settings/screensaver) — the *layout grammar* of the island arriving on the biggest screen, even if not yet live-updating.
- **Community launcher islands:** Gathin23/cleanyourtv's **now_playing bar** (Oct 2026) — a live media bar under the clock that "folds into a pill in the top bar," reading media sessions via notification listener, no network, tested on Philips Android TV 11. A literal island-for-TV, in a debloat launcher.
- **Phone→TV notification forwarding** (smrtprjcts/atvnotif) remains a workaround — TVs still lack a system live-activity surface; the category is open.

### 27.3 Calls — the island's oldest continuous job
- **CallKit priority rule:** calls get the island even over other activities — the competing activity demotes to a side bubble. Supported broadly: Phone, FaceTime, **WhatsApp, Google Voice, Instagram, Skype, Telegram** (TechWiser round-up).
- **Live Activities for calls:** WhatsApp began shipping Live Activities (Oct 2024) for active calls/messages on Lock Screen + island; island apps show live call timers with waveform animation.
- **Bug-of-record (Oct 2026):** a Samsung SystemUI island module (sampple-korea) reported WhatsApp's timer **counting during ringing, before answer** — the call-timer semantics edge case that only exists because calls live in a shared morphing surface now.

---

## Part 28 — The Fourth Screen: Automotive, and What Happens When an Island Sells Ads

### 28.1 The dashboard is becoming an island (or fighting one)
- **Screen trend:** avg vehicle dashboard display 9.6" (2024) → projected 10.6" by 2030 (S&P Global Mobility); Mercedes **Hyperscreen** (56" across A-pillars), BMW **Panoramic iDrive** (CES 2025: dash-width black surface at windshield base with **up to six priority widgets** in driver line-of-sight — turn-by-turn, driver-assist, weather secondary), Lincoln Nautilus 48" 4K, Porsche Macan's three-screen + AR HUD (notifications rendered in the AR area "so drivers register them more quickly").
- BMW's **Panoramic Vision six-widget limit** is literally the island's minimal-state philosophy: a *priority-filtered* glance surface, not an infinite feed. IIHS/DMS research frames the same constraint: visual distraction causes "a lion's share" of distracted-driving crashes — hence auto-hiding, priority-chosen, one-glance status.
- **Mercedes DICE (CES 2012)** — the deep precursor: full-windshield HUD with floating notification icons "in the corner that you can activate and read off to the side" — an island on glass, 14 years early.
- **Porsche communication light:** a 56-LED animated strip across the dash visualizing vehicle states (charging, drive modes, door-open/cyclist warnings) — the island's morphing-state language expressed in *ambient hardware light*, echoing the calm-tech lineage of Part 18.

### 28.2 The BMW Spider-Man incident (Aug 2026) — the island's moral opposite
- BMW pushed a **Spider-Man: Brand New Day** banner to in-car Control Displays in **70+ markets** (Jul 27–Aug 10, 2026): tap → full-screen 19-second animation, music, ambient-light show. Owners of $100k+ cars: *"classless and tacky," "disgusting"*; demands for opt-out.
- BMW's defense: *"not an ad… part of a broader brand partnership"* — while **Daring Fireball noted BMW had explicitly promised (late 2023) it would not sell advertising on in-car displays**, and executives had called the cabin a "private space."
- **Why it matters for this research:** it's the cleanest natural experiment in *who owns the glance surface*. Apple's HIG **bans ads in Live Activities** (the Duolingo case, Part 24); BMW's cabin banner shows what happens without that rule — and the backlash predicts the regulatory fight over islands-as-ad-inventory (Part 23's prediction #4). Post-purchase monetization of a privately-owned status surface is now a live consumer-rights question.

---

## Part 29 — Build It Yourself: The ActivityKit Walkthrough + The Law of the Surface

### 29.1 A complete minimal implementation (synthesized from 2026 guides)
**Setup:** Xcode Widget Extension target with *Include Live Activity* checked; Info.plist `NSSupportsLiveActivities=YES` (add `NSSupportsLiveActivitiesFrequentUpdates` **only** if you genuinely need sub-second updates — "abusing it tanks your budget"); shared data model file with **target membership on both app and widget**.

```swift
// 1. The contract: static identity vs dynamic reading
struct DeliveryAttributes: ActivityAttributes {
    public struct ContentState: Codable, Hashable {
        var status: String        // dynamic — replace wholesale
        var etaMinutes: Int       // dynamic
        var progress: Double      // dynamic
    }
    var orderNumber: String       // static — set once, never changes
}

// 2. The widget: two closures, pure functions state → view
struct DeliveryLiveActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: DeliveryAttributes.self) { context in
            LockScreenView(state: context.state)      // Lock Screen + banner
        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.leading) { Text(context.attributes.orderNumber) }
                DynamicIslandExpandedRegion(.trailing) { Text("\(context.state.etaMinutes)m") }
                DynamicIslandExpandedRegion(.bottom)  { ProgressBar(value: context.state.progress) }
            } compactLeading: { Image(systemName: "bag.fill") }
              compactTrailing:  { Text("\(context.state.etaMinutes)m") }
              minimal:          { Image(systemName: "fork.knife") }
        }
    }
}

// 3. Start (foreground only), from the app
guard ActivityAuthorizationInfo().areActivitiesEnabled else { return }
let content = ActivityContent(state: .init(status: "Preparing",
                                           etaMinutes: 25, progress: 0.1),
                              staleDate: Date().addingTimeInterval(900))
let activity = try Activity.request(attributes: DeliveryAttributes(orderNumber: "X-987"),
                                    content: content, pushType: .token)

// 4. Listen for the rotating token (AsyncSequence — never read once!)
Task.detached { for await token in activity.pushTokenUpdates {
    await Server.register(token.hexString, id: activity.id) } }

// 5. Update (full state each time) → End (final state + dismissal policy)
await activity.update(ActivityContent(state: newState, staleDate: nil))
await activity.end(finalContent, dismissalPolicy: .after(.now + 300))
```

**The gotchas every 2026 guide repeats:**
1. `pushType: .token` for server updates, `nil` for app-only; **push-to-start tokens** are per-*type* (register at launch, not at order time).
2. APNs headers: `apns-topic: <bundle>.push-type.liveactivity`, `apns-push-type: liveactivity`, `apns-priority: 5` routine / `10` critical, short `apns-expiration`.
3. `staleDate` grays the card (`context.isStale`) — it does **not** fetch new data; set it where your data naturally expires (ETA past).
4. `dismissalPolicy` (.immediate / .default / .after) controls the up-to-4h Lock Screen tail; always send a **final ContentState** — the ended card lingers.
5. iOS 18+: `style: .transient` kills the activity on lock/quit (no manual end needed).
6. `relevanceScore` biases which activity wins the compact slot; `AlertConfiguration` on update = sound + forced expand.
7. System ignores your animation modifiers — Apple's timing drives all motion; text changes animate with blurred content transitions.
8. Test on **real devices** — Simulator support is limited.

### 29.2 The law of the surface (regulatory layer of Layer 3)
- **DMA Article 6(7)** (interoperability) is the legal expression of the island question: gatekeepers must give third parties the **same OS hardware/software features** their own services get. Designation: Apple (App Store, iOS, Safari — upheld **July 8, 2026**, all three challenges dismissed; gatekeepers cannot preemptively litigate obligations), Google, Amazon, Meta, Microsoft, ByteDance, Booking.
- **The record:** first DMA fine €500M (Apple anti-steering, Apr 2025) + €200M (Meta); **€890M against Google** (Jul 23, 2026 — self-preferencing + anti-steering, largest to date); Apple's **Siri AI blocked from EU iPhones for iOS 27** after the Commission refused an 18-month blanket exemption — meaning **the Siri-in-island agent console (Part 23) launches without its flagship feature in the EU**.
- **FSFE finding (Mar 2026):** **0 of 56** formal Apple Article 6(7) interoperability requests had produced a working solution — denials cited NFC, BLE Audio, JIT compilation as "outside scope." Open Commission proceedings specifically scrutinize whether iOS connectivity/interoperability implementation is *genuinely* effective.
- **Synthesis:** Layer 3's "cross-device state contract" now has a *legal* dimension — if the island is the attention channel of the AI era (Part 21), then **DMA-style interoperability decides whether third-party/agent surfaces may legally occupy it**. Apple's position (island = integrated hardware+software experience) vs Brussels' position (island-class features = gatekeeper-controlled choke points) is the defining unresolved conflict. Prediction #4 from Part 23 is no longer speculative — it's in active litigation.

---

---

## Part 30 — The Portability Layer: Cross-Platform Libraries, System Mods, and the Jailbreak Underground

### 30.1 Cross-platform SDKs (write once, island twice)
- **Flutter `live_activities`** (pub.dev, dimitridessus.fr): ActivityKit + Android RemoteViews bindings; requires a hand-written **Swift Widget Extension** ("it's not currently possible to only use Flutter"); attributes must be named **exactly** `LiveActivitiesAppAttributes` or the activity silently never renders; App Group + URL-scheme data bridge; `relevanceScore` controls which activity wins the island slot.
- **React Native ecosystem** (fragmented, revealing):
  - `react-native-island` (tristanheilman): snapshots ordinary RN components to PNGs via App Groups and renders them in the widget — "you **cannot** run live React Native views inside an iOS Live Activity" (separate process = static SwiftUI). Slot API maps lockScreen/body/compactLeading/compactTrailing/minimal.
  - `react-native-dinamicisland` (Expo config plugin auto-creates the Widget Extension); `@noobdigital/react-native-dynamic-island` (one API for Uber/Swiggy-style tracking on both platforms, branded step icons, deep links); `@brainsbeards/react-native-better-dynamic-island` (Sep 2022 — one of the first).
  - **The recurring constraint:** the extension's iOS deployment target must be ≤ the app's, or ActivityKit renders *nothing* — the #1 support question across every wrapper.
- **Pattern:** every wrapper eventually exposes the same three verbs (`start`/`update`/`end`) and the same wall (Swift must be written by a human; 4KB; push budget).

### 30.2 The LSPosed/SystemUI mod scene (Android system-level islands)
- **sampple-korea/dynamicisland** (v0.1.17, Nov 2026): the deepest One UI island mod — hooks **private SystemUI classes**, replaces Samsung's Now Bar capsule entirely; ships a **Korean rule file built from 1.5 years of recorded notifications** translating raw notifications into staged cards (*ordered → cooking → on the way → delivered*); OTP-code cards with sensitive-marked auto-copy; VoIP call cards (KakaoTalk, Discord); island-styled system popups as a fourth display mode; Edge Lighting/Brief-popup coexistence hacks (suppressors, pinned-banner handshakes); landscape/game persistence.
- **eohashzinXD/DynamicIsland**: LSPosed module for One UI 7/8/9 — every SystemUI ongoing activity becomes pill+card; ordinary notifications replace heads-up banners; rules-as-data (LiveBridge dictionary format), Korean+English detection; **no network permission**.
- **Common failure modes documented in their issue trackers:** battery drain/lag while music island active (S23 FE, One UI 8.5), WhatsApp timer starting during ringing, duplicate native/OA call cards — the operational reality of living inside SystemUI.

### 30.3 The jailbreak/sideload retrofits (the island on hardware that doesn't have one)
- **DynamicCow** (Jan 2023): sideloadable, no jailbreak — enables the *real* Dynamic Island on iOS 16–16.1.2 notched iPhones by flipping system settings; infamous red status bar on iPhone 11, half the island buried under the notch, "must disable before uninstalling or you're stuck with it" (9to5Mac review: can't recommend for daily use — but gold for screenshots/testing).
- **DynamicPeninsula** (limneos): the jailbreak classic — iOS 12→16, calls/timers/music/DND/recording/Bluetooth/charging/FaceID/Maps in the notch, even a "Fake Notch" for home-button iPhones.
- **VisibleIsland** (ethxnn88, open-source Logos/ObjC): position/scale/color/transparency/hide-when-idle + moving banners below the notch; "fake offsets" calibrated per notch size (XR, 11, 13 mini…).
- **mineland** (Huy Nguyen): auto-hides the idle black pill — solving the "obtrusive black bar" complaint natively Apple never addressed.
- **K2geIsland** (mafu, ¥750/$3.99–4.99, iOS 16–17): the commercial one — notifications *inside* the island with configurable gestures/haptics/duration, four color modes, per-element blacklists, position/size sliders; sold via personal license + WeChat reseller (Chinese payment channel).
- **HTMLHomeScreen** (iOS 15 rootless/Dopamine): full island on iOS 15 — live media with "Figma component specification" layouts, split bubbles, Focus-mode theming, privacy dots with timers.
- **The retrofit market proves Layer 2's demand:** users want the morphing surface *regardless of which phone they own* — enough that a paid-tweak economy ($3.99–4.99) and a sideload-tweak economy both sustain themselves.

---

## Part 31 — The Science of the Glance (Expanded Academic Record)

The island's design rules are not folk wisdom — they rest on a measurable perceptual literature:

### 31.1 Time thresholds (how long a glance *actually* takes)
- **Blascheck et al., IEEE TVCG 2019 / InfoVis 2018** (Microsoft Research): comparison tasks on smartwatch charts complete in **<300ms (bar), <220ms (donut), <1780ms (radial)** — radial charts are 6–8× slower; randomized data raised thresholds only 1.14–1.35×. **Design implication: the island's compact view must be bar-like (linear/simple), never radial.**
- **Visuri et al., CHI 2017** (n=307): sessions split into **peeks (≤5s) vs interactions (>5s)**; **>50% of all sessions were peeks**; user-initiated ~8s, notification-initiated ~11s.
- **Pizza et al., CHI 2016** (wearable cameras, 1009 instances): ~50% of smartwatch uses = checking time (~2s avg); notifications ~7s, ~17% of uses.
- **CHI 2024 replication** (While, Blascheck, Gong, Isenberg, Sarvghad — older adults 65+): same ranking (Donut 312ms < Bar 485ms < Radial 2211ms) but consistently slower; gap widens with data size (7→12→24 points) — **island density must shrink for accessibility, not just screen size.**

### 31.2 Glanceability as a design quality (what makes it work)
- **Gouveia et al., UbiComp 2016:** 21 concepts → 6 design qualities: *abstract, integrated with existing activities, supports comparison to targets/norms, actionable, habit-forming, proxy to further engagement*; **>70% of activity-tracker usage = 5-second glances** (the canonical stat).
- **UMich factorial study (233 participants):** **low stylization + high granularity** win for step-goal feedback; high stylization actively *hurts* subjective ratings — "pretty" hurts comprehension at a glance.
- **Blascheck et al. 2021 taxonomy** (Mobile Data Visualization): characterizing glanceable viz "from perception to behavior change" — the academic frame for why the island is an *ambient display*, not a UI.
- **JMIR mHealth 2026** (Li, Newman, Klasnja): new design-space exploration of glanceable smartwatch feedback — the literature is still actively growing in 2026.

### 31.3 Social and notification-level findings
- **Cecchinato et al., CHI 2017 "Always On(line)?"** (diary + interviews): the core smartwatch value = **decide whether to interrupt** without pulling out the phone; glancing is **socially less rude** than phone-checking mid-conversation — the island inherits this etiquette on the *phone itself*.
- **Choo, MobiSys 2016 poster:** **63.5 notifications/day average**; 33% of Amazon-review evidence (under-reported) says **glanceability of notifications is what supported wearable notification access** — "perfect early warning system."
- **Akkil et al., CHI 2015:** haptic preferred over visual for glance *feedback* on watches (9/12) — relevant to the island's use of system haptics on expand/collapse.
- **Driving studies (Giang/Hoekstra-Atwood/Donmez HFES'14):** watch glances are *longer* than phone glances while driving — a caution for automotive islands (Part 28): glanceable ≠ zero-distraction.

**Synthesis:** the island sits at the intersection of three measured facts — (1) humans extract simple comparisons in <300ms, (2) >50% of micro-sessions are ≤5s peeks, (3) glanceability reduces perceived interruption and social rudeness. Every HIG rule (one question per view, illustration-first, bar-not-radial, 15pt max) is applied psychophysics.

---

## Part 32 — Markets in Motion: Southeast Asia, Latin America, and the Feature-Phone Frontier

### 30.1 Southeast Asia — where the OEM islands actually ship
- **Market shape (Canalys):** 2024 = **96.7M units (+11%)**, snapping two years of decline; **OPPO #1 (18%)**, Samsung 17%, **Transsion + Xiaomi tied 16%** (Transsion +41% YoY), vivo 13%. Q4 2024: **Transsion first-ever lead** (4.1M, 17%). Indonesia = 38% of regional volume; Philippines +77% recovery (Jan 2024).
- **Why it matters for islands:** the region's volume leaders are precisely the brands shipping island-clone hardware — **Transsion (Infinix Magic Ring, TECNO Dynamic Port, itel Dynamic Bar)**, OPPO/realme (Mini Capsule on C55/C67/C75/C85 — "first official Dynamic Island clone by an Android OEM," Mar 2023, $195), vivo (Atom Island). **Sub-$100 phones now ship morphing-camera-pill UIs** — the pattern crossed the price floor in 2023–24.
- **Feature-phone frontier:** India/Africa/SEA remain the core feature-phone markets ($10–50 devices, Nokia 23% share) — islands don't exist there yet, but the *budget-segment ambition* (itel A70 etc.) shows the trickle-down direction.

### 32.2 Latin America — the delivery/e-commerce context island apps will colonize
- **Market:** $191.25B retail e-commerce 2025 (+12.2% — **fastest-growing region globally** since 2021); Mercado Libre + Amazon projected to capture ~2/3 of the next $54B; Brazil+Mexico >55% of volume; **Pix processed 79.8B transactions in 2025** (Brazil's dominant rail).
- **Mercado Libre's flywheel** (Q3 2026: $10.75B revenue, +45% YoY; 79% of fast shipments <48h; MELI Places micro-hubs; Mercado Pago MAU +35–40%): a **Uber-scale tracking surface waiting for an island** — order status, rider/courier progress, payment confirmation are exactly the Live Activity patterns from Part 22, and no major LatAm app has shipped a flagship island implementation yet (search gap = opportunity).
- **Cultural note:** K2geIsland's **WeChat payment reseller** (Part 30.3) and China's 灵动岛 verb show the island economy already runs on local payment rails; LatAm's wallet/Pix rails are the next infrastructure for island-adjacent commerce.

### 32.3 Japan/Korea direct findings
- **Korea:** the LSPosed mod scene (Part 30.2) is *Korean-led* (sampple-korea, eohashzinXD) with Korean-language rule files — Korean power users mod Samsung's SystemUI before Samsung fully ships the pattern; KakaoTalk VoIP island cards are a first-class case.
- **Japan:** no domestic OEM island found (Google Pixel/Samsung/Apple dominate premium; domestic brands exited phone hardware) — Japan's contribution is the **tweak economy** (K2geIsland sold in JPY with Japanese docs) and Line's sticker-economy culture, which parallels the widget-app economy (Part 19).

---

*End of research document — Parts 1–32, ~49 search batches, full source index. Companion deliverables: `dynamic-island-timeline.html` (interactive visual timeline) and `dynamic-island-executive-summary.md` (one-pager).*

### Additional sources for Parts 22–23
- Apple Behind the Design: Flighty — https://developer.apple.com/news/?id=970ncww4
- 9to5Mac — Flighty Airplane Mode hack — https://9to5mac.com/2022/11/21/flighty-tracking-update-app-airplane-mode/
- 9to5Mac — Flighty island launch — https://9to5mac.com/2022/10/24/flighty-dynamic-island-iphone-live-activities/
- Uber Engineering — Pickup in 3 minutes — https://www.uber.com/us/en/blog/live-activity-on-ios/
- InfoQ — Lyft SDUI/protobuf — https://www.infoq.com/news/2024/04/lyft-live-activities-ios/
- Swiggy Design — Designing with constraints — https://medium.com/swiggydesign/designing-with-constraints-live-activity-and-dynamic-island-71271c454bcb
- Engadget — Uber rollout — https://www.engadget.com/uber-ride-tracker-iphone-lock-screen-060908235.html
- Forbes — Interface that moves — https://www.forbes.com/councils/forbestechcouncil/2026/07/31/your-ai-agent-needs-an-interface-that-moves/
- 9to5Mac — macOS 27 MenuBarAgent island assets — https://9to5mac.com/2026/10/28/on-the-day-of-the-touchscreen-mac-launch-dynamic-island-elements-found-in-macos-27/

### Additional sources for Parts 24–26
- freecodecamp — React Native Live Activities Handbook — https://www.freecodecamp.org/news/react-native-live-activities-handbook/
- OneSignal — Live Activities vs Push — https://onesignal.com/blog/live-activities-vs-push-when-a-lock-screen-widget-beats-a-notification/
- Shiny Platform — Live Activities contract table — https://shinylib.net/client/liveactivities/
- Apple — Displaying live data with Live Activities — https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities
- CleverTap SDK PR #1055 — Android live updates parity — https://github.com/CleverTap/clevertap-android-sdk/pull/1055
- Customer.io — Live Activities payload reference — https://docs.customer.io/integrations/sdk/ios/live-activities/reference/
- Forbes — iPhone 14 launch bugs/battery — https://www.forbes.com/sites/gordonkelly/2022/10/11/apple-iphone-14-pro-max-lockscreen-dynamic-island-ios-16-battery-drain-problems/
- Reddit r/iphone — "using the Dynamic Island less than I expected" — https://www.reddit.com/r/iphone/comments/xqrixw/im_using_the_dynamic_island_less_than_i_expected/
- macswire — iPhone 17 island troubleshooting — https://macswire.com/iphone-17-dynamic-island-not-working/
- MacRumors — iPhone 15 battery tips (Live Activities drain) — https://www.macrumors.com/guide/iphone-15-battery-tips/
- SlashGear/DXOMARK — AOD battery — https://www.slashgear.com/1838346/does-always-on-display-drain-phone-battery/
- MacRumors — low-battery alerts moved to island + ~30 launch functions — https://www.macrumors.com/2022/09/14/iphone-14-pro-low-battery-alerts-dynamic-island/
- MacRumors — iPhone 18 Pro three activities / macOS 27.3 menu bar — https://www.macrumors.com/how-to/use-dynamic-island-iphone-14-pro/
- The Verge — follow live sports on lockscreen — https://www.theverge.com/23693319/iphone-live-activities-sports-lock-screen-apple-tv-mlb
- MacRumors — Apple Sports + TV app Live Activities history — https://www.macrumors.com/how-to/enable-live-activities-ios/
- AppDook — Apple Sports how-to (island patterns) — https://appdook.com/news/how-to-follow-teams-live-activities-apple-sports-app-iphone
- macdailynews — Apple Sports 4.5 stats-during-breaks — https://macdailynews.com/2026/10/15/apple-sports-update-improves-live-activities-and-adds-soccer-leagues-from-around-the-world/
- GitHub vorssaint issue #4314 — ESPN JSON island scores — https://github.com/vorssaint/vorssaint-utils/issues/4314
- PRNewswire — United first U.S. airline Live Activities — https://www.prnewswire.com/news-releases/united-becomes-first-us-airline-to-add-live-activities-for-iphone-301830687.html
- AFAR — United feature explainer (800K opens/day) — https://www.afar.com/magazine/you-wont-miss-your-flight-with-this-new-united-app-feature
- 9to5Mac — iOS 26 Wallet boarding passes, United first — https://9to5mac.com/2025/10/05/ios-26-wallet-app-new-boarding-pass-features-united-airline-support/
- The Points Party — Delta iOS 26 boarding pass Live Activities — https://thepointsparty.com/articles/delta-ios-26-boarding-passes-apple-wallet
- Delta News Hub — T-3h island timeline + 97% Medallion usage — https://news.delta.com/6-ways-delta-app-can-save-you-time-airport-season
- Finny — Live Activities for budget tracking (2026) — https://getfinny.app/blog/live-activities-budget-tracking-iphone-2026
- Superapp — Live Activities limits/HIG table — https://superapp.dev/blog/live-activities-what-they-are
- App Store — Progress: Workout Tracker (island rest timer) — https://apps.apple.com/us/app/progress-workout-tracker/id6756503314
- 9to5Mac — iOS 26 Fitness Live Activities — https://9to5mac.com/2025/12/30/ios-26s-fitness-app-has-three-upgrades-ready-for-new-years-goals/
- GitHub longle7/Forge PR #11 — open-source workout island — https://github.com/longle7/Forge/pull/11
- Upmoat — step counter in the island — https://blog.upmoat.com/dynamic-island-step-counter
- TechCartel — Android OEM island matrix (Mini Capsule/Magic Ring/Dynamic Port/Live View) — https://techcartel.net/top-android-phones-with-dynamic-island/
- TechNode — HarmonyOS 4 Live Window reveal — https://technode.com/2023/08/07/huawei-reveals-harmonyos-4-with-live-window-similar-to-apples-dynamic-island/
- ts2.tech — HarmonyOS 4 full feature breakdown — https://ts2.tech/en/huawei-introduces-harmonyos-4-during-developer-conference-2023/
- Huawei Central — Live View swipe-to-hide privacy (HarmonyOS 6.1) — https://www.huaweicentral.com/huawei-could-soon-introduce-new-changes-to-live-view-feature/
- PhoneArena — Honor V20 Smart Capsule priority claim — https://www.phonearena.com/news/Company-that-Apple-copied-Dynamic-Island-from-calls-it-out-for-lack-of-innovation_id148569
- Sammy Fans — One UI 9.5 center-pill redesign — https://www.sammyfans.com/2026/11/17/samsung-initiates-global-one-ui-9-watch-rollout/
- GSMArena — Wear OS status bar experiment — https://www.gsmarena.com/google_is_experimenting_with_a_status_bar_for_wear_os__here_is_what_it_looks_like-news-75311.php
- Android Authority — Wear OS 8 status bar confirmed — https://www.androidauthority.com/wear-os-8-system-status-bar-icons-3731018/
- Figma Community — iOS17 Dynamic Island Components — https://www.figma.com/community/file/1149646743554397454/
- Figma Community — Dynamic Island Status Bar Widgets Kit — https://www.figma.com/community/file/1625449401812688478/
- UX Planet — Unlimited Guide to Dynamic Island (pt-specs) — https://uxplanet.org/unlimited-guide-to-dynamic-island-48700ecc094f/

### Additional sources for Parts 27–29
- Polygon — PS5 UI reveal: Activities deep-link into missions — https://www.polygon.com/2020/10/15/21517430/ps5-interface-user-experience-ui/
- PlayStation.Blog — First look at PS5 UX (Activities/Game Help) — https://blog.playstation.com/2020/10/15/first-look-playstation-5s-next-generation-user-experience/
- Root-Nation — Sony quietly removed Activity Cards' Resume — https://root-nation.com/en/games-en/games-articles-en/en-ps5-activity-cards/
- PlayStation LifeStyle — Activity Cards broken (0% stuck) — https://www.playstationlifestyle.net/2024/12/06/ps5-activity-cards-now-broken/
- Extremetextech — PS5 beta revamps activity card details — https://www.extremetech.com/gaming/ps5-beta-update-transforms-activity-cards
- Android Police — Google TV pill-shaped nav bar redesign — https://www.androidpolice.com/google-tv-homescreen-redesign-is-official/
- GitHub Gathin23/cleanyourtv PR #2730 — TV launcher now-playing pill bar — https://github.com/Gathin23/cleanyourtv/pull/2730
- Reddit r/AndroidTV — status bar/notification card reality — https://www.reddit.com/r/AndroidTV/comments/n7ac19/
- TechWiser — 25 apps on Dynamic Island (CallKit priority) — https://techwiser.com/apps-and-services-that-dynamic-island-supports-on-iphone/
- GitHub sampple-korea issue #23 — WhatsApp ringing-timer bug — https://github.com/sampple-korea/dynamicisland/issues/23
- MotorTrend — in-car screen arms race (Hyperscreen/Panoramic iDrive) — https://www.motortrend.com/features/in-car-infotainment-technology-big-screens
- Porsche Newsroom — Macan display concept + communication light — https://newsroom.porsche.com/en/press-kits/the-new-porsche-macan/Display-and-control-concept.html
- The Verge — Mercedes DICE full-windshield HUD concept (2012) — https://www.theverge.com/2012/1/16/2711225/mercedes-benz-gesture-control-car-interior-concept
- MacRumors — BMW Spider-Man dashboard ad backlash — https://www.macrumors.com/2026/08/06/bmw-spider-man-ads/
- Firstpost — BMW owners furious over in-car ads — https://www.firstpost.com/lifestyle/bmw-owners-furious-after-spider-man-movie-ad-appears-on-dashboard-screens-14036090.html
- Swift Crafted — Live Activities iOS 26 complete guide (code) — https://swiftcrafted.dev/article/live-activities-dynamic-island-ios-26-swiftui-activitykit-guide
- Tanaschita — Getting started with Live Activities in SwiftUI — https://tanaschita.com/activitykit-live-activities-swiftui/
- Spaceport — Live Activities + Dynamic Island on iOS 27 — https://spaceport.build/blog/live-activities-dynamic-island-swiftui
- Apple WWDC26 — Live Activities essentials (video 223) — https://developer.apple.com/videos/play/wwdc2026/223/
- European Commission — DMA citizens Q&A (Art. 6(7) interoperability) — https://digital-markets-act.ec.europa.eu/citizens-and-whistleblower-portal/eu-citizens-qa_en
- Curia — General Court Press Release 96/26: Apple gatekeeper designation upheld — https://curia.europa.eu/site/upload/docs/application/pdf/2026-07/cp260096en.pdf
- EFF — Apple cannot shirk interoperability requirements (Jul 2026) — https://www.eff.org/deeplinks/2026/07/european-court-apple-can-not-shirk-its-interoperability-requirements
- People of Internet — Google €890M DMA fine analysis — https://peopleofinternet.com/articles/google-s-890-million-dma-fine-shows-brussels-now-regulates-by-redesign-not-by-ruling.html
- CSIS — DMA gatekeeper enforcement lessons — https://www.csis.org/blogs/charting-geoeconomics/guarding-gates-digital-markets-act-and-lessons-ex-ante-regulation

### Additional sources for Parts 30–32
- pub.dev — live_activities Flutter plugin — https://pub.dev/packages/live_activities
- Reddit r/FlutterDev — Live Activities plugin launch (Sep 2022) — https://www.reddit.com/r/FlutterDev/comments/xr2rtm/
- GitHub tristanheilman/react-native-island — cross-platform island snapshots — https://github.com/tristanheilman/react-native-island
- npm react-native-dinamicisland — Expo island wrapper — https://libraries.io/npm/react-native-dinamicisland
- GitHub NoobDigital/react-native-dynamic-island — one API both platforms — https://github.com/NoobDigital/react-native-dynamic-island
- npm @brainsbeards/react-native-better-dynamic-island — early RN island lib (Sep 2022) — https://www.npmjs.com/package/@brainsbeards/react-native-better-dynamic-island
- GitHub sampple-korea/dynamicisland v0.1.17 — One UI SystemUI island (Korean rule files) — https://github.com/sampple-korea/dynamicisland/releases/tag/v0.1.17
- GitHub eohashzinXD/DynamicIsland — LSPosed One UI island module — https://github.com/eohashzinXD/DynamicIsland
- 9to5Mac — DynamicCow brings island to any iPhone (Jan 2023) — https://9to5mac.com/2023/01/12/dynamic-island-on-any-iphone/
- onejailbreak — VisibleIsland tweak — https://onejailbreak.com/blog/visibleisland/
- GitHub ethxnn88/VisibleIsland — open-source island retrofit — https://github.com/ethxnn88/VisibleIsland
- iDownloadBlog — VisibleIsland + mineland — https://www.idownloadblog.com/2024/02/09/mineland-and-visibleisland/
- iDownloadBlog — K2geIsland customization tweak — https://www.idownloadblog.com/2025/02/25/k2geisland/
- m4fn3 repo — K2geIsland docs/pricing (¥750) — https://m4fn3.github.io/repo/web/K2geIsland.html
- limneos.net — DynamicPeninsula (iOS 12–16) — https://limneos.net/dynamicpeninsula/
- GitHub adambialaten2026-cyber/HTMLHomeScreen-DynamicIsland — iOS 15 rootless island — https://github.com/adambialaten2026-cyber/HTMLHomeScreen-DynamicIsland
- CHI 2024 — Glanceable visualizations for older adults (While et al.) — https://dl.acm.org/doi/full/10.1145/3613904.3642776
- IEEE TVCG/Microsoft Research — Blascheck et al. glanceable comparison thresholds — https://www.microsoft.com/en-us/research/wp-content/uploads/2018/08/GlanceableVis-InfoVis2018.pdf
- UbiComp 2016 — Gouveia et al. glanceable feedback design space — https://dl.acm.org/doi/abs/10.1145/2971648.2971754
- CHI 2017 — Cecchinato et al. Always On(line)? smartwatch UX — https://discovery.ucl.ac.uk/id/eprint/1536348/1/Smartwatch_Cecchinato.pdf
- CHI EA 2015 — Akkil et al. glance awareness and gaze interaction — https://dl.acm.org/doi/10.1145/2702613.2732816
- UMich Deep Blue — Glanceable smartwatch feedback design (stylization/granularity) — https://deepblue.lib.umich.edu/handle/2027.42/168555
- JMIR mHealth 2026 — glanceable smartwatch feedback design space — https://doi.org/10.2196/81972
- MobiSys 2016 — Choo poster: notifications/day + glanceability — https://core.ac.uk/download/pdf/111756894.pdf
- JMIR 2024 — holistic integrated viz for time-critical contexts (systematic review) — https://www.jmir.org/2024/1/e58088/
- Android Central — realme C55 Mini Capsule launch (first official OEM clone) — https://www.androidcentral.com/phones/realme-c55-launch
- Android Authority — realme Mini Capsule official clone — https://www.androidauthority.com/realme-c55-dynamic-island-3295049/
- Androxus — Best Dynamic Island Android apps 2026 (DisplayCutout API mechanics) — https://androxus.com/blogs/best-dynamic-island-apps-android
- Androxus — How to get Dynamic Island on any Android — https://androxus.com/blogs/how-to-get-dynamic-island-on-android
- CNBC/Canalys — SEA smartphone market surges 20% (Jan 2024) — https://www.cnbc.com/2024/03/08/southeast-asias-smartphone-market-surges-to-kickstart-2024.html
- Canalys via LightReading — SEA shipments soar 20% — https://www.lightreading.com/smartphones-devices/southeast-asian-smartphone-shipments-soar-with-20-annual-surge-to-kickstart-2024-canalys
- Communications Today/Canalys — SEA 2024 rebound: 96.7M units, Transsion +41% — https://www.communicationstoday.co.in/southeast-asia-smartphone-market-rebounds-with-11-growth-in-2024/
- TelecomLead/Canalys — SEA Q2 2024 share — https://telecomlead.com/smart-phone/smartphone-share-in-southeast-asia-for-q2-canalys-117611
- eMarketer via nocnoc — LatAm retail e-commerce $191B 2025 — https://nocnocstore.com/resources/how-to-sell-internationally-online-latin-america
- Yahoo Finance — Mercado Libre Q3 2026 results — https://finance.yahoo.com/markets/stocks/articles/mercado-libre-revenue-reaches-10-220900118.html
- Riot Times — Mercado Libre explained 2026 — https://www.riotimesonline.com/what-is-mercado-libre-explained-2026/
- openPR — feature phone market forecast (India/Africa/SEA) — https://www.openpr.com/news/3347598/feature-phone-market-forecast-4-2-cagr-growth-leading-to-851b
- AP News — Line/Kakao Asian chat app landscape — https://apnews.com/article/id-c0ceed5268a64b7aabbd4ca0ac94e49b
