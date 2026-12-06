# suyash.pro — brief for the next round of improvements

Paste this file (plus `index.html`) into Claude Fable when you want to push the site further.
It explains what's already built, the design rules, and where everything lives.

## What the site is
Personal portfolio of **Suyash Jain Singhvi** — DGCA Authorised Remote Pilot & Drone Instructor,
builder of surveillance, mapping and agricultural drones. **Currently Project Manager at NewSpace Research and
Technologies, Bangalore (since Nov 2026)**; before that Project Manager at Garuda Aerospace, Chennai (Aug–Oct 2026).
Bangalore is the current base (HUD, hero "Now" chip, map, pilot card, footer, JSON-LD); Jaipur is the long-time home base. Static site on GitHub Pages (`CNAME` → suyash.pro).
Single `index.html` (HTML + CSS + JS inline) plus `assets/`. No build step.

## Visual direction (reference: "creative studio" style reel — dark WebGL + pixel type)
- **Space-black canvas** (`#04050b`) with soft violet/blue haze, film grain and faint scanlines.
- **WebGL particle field** (three.js, self-hosted) that *morphs between drone shapes* as you scroll:
  quadcopter (hero) → fixed-wing → mapping terrain with a scan line → figure-8 flight path → star field → quadcopter (footer).
  Each section picks its shape with `data-scene="quad | quadC | plane | terrain | loop | stars"`.
  Shape positions/opacity per scene live in the `P = {…}` presets near the bottom of the file.
- **Dot-matrix display type** (Doto) for big headings and numbers; **Geist Mono** for UI labels; **Geist** for body copy.
  Doto draws "." as a plus shape, so headings use `<i class="pd"></i>` as a square full stop.
- **Glass panels** (`.glass`), cyan corner brackets (`.brk`), pill nav (Work —— Contact), drone-reticle cursor,
  HUD frame with live ALT / SPD / HDG readouts, a smooth curtain transition with small particle streaks on in-page jumps (follows scroll direction), decode/scramble effect on headings.
- **Particle interactions:** particles assemble from star dust after the loader, scatter away from the cursor,
  and a click/tap (not a scroll) sends a shockwave ring. The scroll-speed smear is desktop-only; on phones the
  canvas is sized to `100lvh` so it never stretches when the browser bar slides in and out. Live HUD callouts (GNSS mast, gimbal, motor, landing gear) track the
  spinning hero quadcopter (`#callouts`, `coAnch` in the WebGL module).
- **Rotor sound** (WebAudio, no files): off by default, toggle in the top bar; pitch rises with scroll speed.
- Accent palette: cyan `#8ae8ff`, violet `#9d7dff`, magenta `#ff6bd6`, amber `#ffc46b` (achievements only).

## Sections (in order)
1. **Hero** — headline, "What are you looking for?" quick links, **Ask me anything** with instant
   answers built only from facts on the page (the `KB` list in the script) and an email fallback.
2. **Flagships** (`#work`) — "Flight path" timeline (2020 → today), seven mission rows with stat cards
   (ids: `m-newspace`, `m-garuda`, `m-smartswift`, `m-reconense`, `m-zerogravity`, `m-iot`, `m-rockwell`),
   and a **Field of operations** map: real locations plotted on a lat/long grid (deliberately no country outline).
3. **Field notes** (`#field`) — scroll-driven 3D fly-through of photos (static grid under reduced motion).
4. **Flight log** (`#log`) — ground-control-station player: one muted YouTube feed + channel list, OSD overlay.
5. **Build log** (`#builds`) — 3D "hangar" carousel of every build, spec panel, filters (fixed wing / multirotor / model),
   and a 3D / Grid toggle (clicking a card in grid view flies it into the 3D view).
6. **Toolkit**, 7. **Proof of work** (count-up numbers), 8. **Crew**, 9. **The record** (holographic pilot card), **Footer/contact**.

## How to add content (no code changes needed)
- **New build:** copy an `<article class="build">` block, paste it at the end of the list, set `data-type`
  (`fixed` | `multi` | `model`), image (`assets/web/planes/…webp`), BL number, name and spec rows. Newest shows first;
  counts and filters update automatically.
- **New flight clip:** copy an `<li>` in `#chans`, change `data-yt` (YouTube ID), EP number and title.
- **New field photo:** copy a `<figure class="fly-card">`; `data-x`/`data-y` position it (% of screen), `data-r` tilts it.
- **Map location:** copy an `<li>` in `#opsList`; set `data-lat`, `data-lon`, `data-label`, `data-side` (`l`/`r`).
- **Timeline role:** copy a `.tl-row`; set `data-s` / `data-e` (YYYY-MM, or `now` for a current role — add class `live`)
  and `data-go` (the mission id to jump to).
- **Ask-me-anything answer:** add `{k:['keyword',…], a:'answer'}` to `KB`. Only use facts that are on the page.
- **Images:** builds use `assets/web/planes/sm/` (640 px) in the carousel and the full 1100 px file in the viewer;
  photos use `assets/web/pics/sm/` (900 px) on cards and the 1600 px file in the viewer.

## Guardrails
- Keep it fast: images are pre-optimised (~3.6 MB total vs ~75 MB originals); particle count drops on phones.
- Keep fallbacks working: no-WebGL → CSS star background; `prefers-reduced-motion` → no loader, no 3D, static layouts.
- No horizontal overflow on mobile (it makes phones zoom the whole page out). Test at 360 / 390 / 768 px.
- All facts on the page come from Suyash; don't invent numbers, clients or dates.

## Also in the repo
`404.html` ("Signal lost" page), `robots.txt`, `sitemap.xml`, JSON-LD Person data in `<head>`, an Apple touch icon,
and a print stylesheet that turns the page into a clean CV-style printout.

## Ideas for the next round
- Highlights (3–4 bullets each) for the NewSpace and Garuda roles — only from what Suyash provides.
- Refresh `resume.pdf` and the "2 Yrs Corporate / 6 Yrs Business" badges in The record to include 2026 roles.
- Real titles/specs for the unnamed builds (BL.02, 09, 10, 14, 16, 19–22, 24) and the missing BL.26
  (`assets/planes/17.png` — "TRG V2" — is in the repo but not on the page).
- A case-study page per flagship (Talon mapping, TRG/Victor for the Army, Krishakti spraying) with maps and metrics.
- Swap the hero quadcopter point cloud for one sampled from a real 3D model of TRG V1 or Victor V2.
- Short muted loop videos for build cards on hover.
- Light analytics (e.g. Plausible) to see which builds people open.
- An "Open to new roles / projects" badge in the hero, if and when that's true.
