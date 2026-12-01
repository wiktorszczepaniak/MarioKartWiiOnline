# Mario Kart Wii Online / GrahubaBuba

Project plan, 2026-12-01. Development branch: grahubabuba-dev. Upstream web-port remains untouched.

## First playable build (Windows)
1. Download this branch as ZIP; extract to C:\MarioKartWiiOnline.
2. Place one personally dumped, unmodified PAL RMCP01 disc image (RVZ preferred, ISO/WBFS supported) in web/game/. The upstream build validates main.dol and StaticR.rel against known hashes.
3. For Retro Rewind, place a compatible RetroRewind6 folder containing Binaries/Code.pul and xml/RetroRewind6.xml in web/game/. Keep mod data local and verify compatibility.
4. Run build.bat, then start-server.bat. Open http://localhost:8080 in Chrome/Edge with WebGPU and JSPI support. Upstream recommends at least 20 GB free disk and 8 GB RAM.
5. Test a complete race, input, audio, reload and persistence. Test both vanilla and Retro Rewind. Report errors from web/build/build.log, not disc data.

Do not commit disc images, extracted files, translated code, game-derived WASM, web/dist, or copyrighted mod content. Preserve GPL-3.0 source and third-party notices. A private room or repository does not confer distribution rights. For shared hosting, only distribute content for which we have permission; otherwise keep game-derived builds local per player and host only the permitted networking components. Local-per-player preparation is supported by the upstream local host, not yet by a hosted browser importer.

## Networking gate (before production hosting)
- Inventory native network HLE, socket lifecycle, DNS, authentication, UDP addressing, peer traffic and deferred worker assumptions. Web build disables networking and excludes the Retro-WFC payload.
- Prototype a transport for virtual UDP datagrams and TCP stream calls over a restricted WebSocket relay. Avoid a general-purpose open proxy; require authenticated rooms, validate sizes, rate-limit and isolate sessions. Test without game assets first.
- Evaluate Retro WFC compatibility on a private test backend; do not assume public Retro WFC accepts modified browser clients.
- Restore guest network calls incrementally. Verify JSPI suspension and async callbacks, timeouts, disconnect and reconnect. If reliable WebSocket causes excessive head-of-line delays, evaluate WebRTC DataChannels with ICE/TURN.
- Acceptance: two independent clients on separate networks finish a race, agree on positions/items/results and enter a second race; then repeat with 4 and 8 participants. Test jitter and reconnect. No multiplayer-ready label before success.

## Hosting and integration
- Keep the CPU-intensive build separate from serving. Use the existing Range-capable server or equivalent; HTTPS, application/wasm, compression for WASM, Range 206 for game data, immutable cache for hashed outputs. Do not rely on ephemeral Render storage for data that must survive deploys.
- Render can host the permitted lobby/relay over HTTPS/WSS; validate private/backend UDP topology before selecting WFC infrastructure. No new paid service without approval.
- Test restart/persistence and access control. Add a link to GrahubaBuba only after the multiplayer acceptance gate.
- Later: private room codes, Grand Prix, profiles and durable records. Keep other games untouched.

## Current status
Fork access confirmed; upstream code read. No game image, compiled build, deployed service or multiplayer test yet. This file records planned work, not implemented gameplay.
