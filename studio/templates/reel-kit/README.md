# Template: reel kit (data-driven, made 23 Nov 2026)
One page, many reels: all text lives in cfg.js (see examples in the 2026-11-23 week run). Scenes: hook (3D globe with Delhi routes, or gold emblem icon + particles), middle (slam / officer chat / refusal letter with highlighter + lens), 3 cards with progress bar, keyword CTA + WhatsApp.
1. `bash studio/toolkit/install.sh`, then `cp -r ~/ak-toolkit/motionmaxxing/runtime studio/templates/reel-kit/`
2. QA stills: `make.sh cfg.js work/ x stills 1.5,5,8,12,16`
3. Full: `make.sh cfg.js work/ out.mp4` (renders, places SFX Kit CC0 sounds on every motion event, masters to about -14 LUFS, muxes)
Easing: motionmaxxing softLand / snapSettle / crashIn / popOver; hook word animates letter tracking + font weight.
Added 30 Nov 2026: `passport: {cover, coverSub, stamp}` = 3D passport flip hook (Three.js via M.hero3d, cover opens on a hinge to a stamped page); chat labels `qWho / badWho / goodWho`. Examples in examples-2026-11-30/.
Added 14 Dec 2026: `calendar: {months: [[MONTH, sub], ...], circle}` = 3D desk-calendar flip hook (pages hinge on the gold wire binding and fly off one by one, faster each time; the last page is gold with a red circled word). Example examples-2026-12-14/r78.js.
Added 21 Dec 2026: `globe: {earth: true, routes: [...]}` = photoreal Earth (NASA Blue Marble, public domain, assets/earth-blue-marble.jpg) instead of the dotted sphere; new icons `clock`, `mic`; the passport flip now stays fully in frame. Examples in examples-2026-12-21/.
