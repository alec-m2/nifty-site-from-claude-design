# Nifty Fifty Solutions 2026 Site — Working v1

## Project context

A recreation/redesign of the Nifty Fifty Solutions homepage based on screenshots of a draft 2026 site.

### Design direction
- **Typography:** Zalando Sans (variable font, local files in `fonts/`)
- **Color:** Mostly black/white, with a pale-blue video band and a warm cream accent (#E8D9C4)
- **Tone:** Editorial, dark, premium, restrained — no gradient bg slop, no emoji
- **Layout:** Standard centered for index.html; an alternate editorial.html explores asymmetric 12-col

### Key features built
- Hero + sticky nav with Zalando Sans
- Pale-blue video placeholder band
- Problem statement section
- **Logo marquee** with 14 real client logos (white) — 62px tall, slow scroll
- **Services carousel** with geometric symbol tiles, auto-scroll + arrows
- **Nifty Launch** + **Nifty Core** product cards with "Learn more" CTAs → placeholder landing pages
- "Talk Nifty Launch / Core" buttons that scroll to schedule form + preselect topic
- **Case study stats** (Aplin + Texas Outdoor Oasis) with:
  - Real white logos
  - Service-chip icons (Social Media for Aplin; Paid Media + Social Media for Texas)
  - Animated count-up numbers (~2.2s ease-out, staggered) on scroll-into-view
- **Case study peek carousel** with view-icon button on each slide
  - Core Scientific x Cadillac Formula 1 Launch Video links to a placeholder case study page with Vimeo embed
- **Schedule a Call** CTA — inline expanding form with:
  - Topic radios (Launch / Core / Video / Other) — no default
  - Dynamic budget field that swaps options/label/helper per topic:
    - Launch: project budget tiers
    - Core: monthly retainer tiers
    - Video: per-project tiers
    - Other: open text fallback
  - Fields: budget, description, how-they-heard, name, company, preferred date/time
- **Tweaks panel** with:
  - Accent color picker
  - Kerning + line-spacing sliders for Headings, Subheadings, Body
- Closing CTA + cert row + footer

### Files in project

- `index.html` (47,022 chars)
- `editorial.html` (46,251 chars)
- `nifty-launch.html` (8,196 chars)
- `nifty-core.html` (8,253 chars)
- `case-studies/core-scientific-cadillac-f1.html` (8,346 chars)

### Asset folders
- `Client Logos (White)/` — 14 white client logos
- `Case Study Images/Core Scientific Cadillac F1/` — F1 case study hero image
- `fonts/` — Zalando Sans variable font files (TTF)

---

## Source files

Each file below is the full source. Copy it into a new project to continue working.


### `index.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nifty Fifty Solutions — Marketing Built to Scale</title>
<style>
  @font-face {
    font-family: "Zalando Sans";
    src: url("fonts/ZalandoSans-VariableFont.ttf") format("truetype-variations");
    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
  }
  @font-face {
    font-family: "Zalando Sans";
    src: url("fonts/ZalandoSans-Italic-VariableFont.ttf") format("truetype-variations");
    font-weight: 100 900;
    font-style: italic;
    font-display: swap;
  }
  :root {
    --bg: #0a0a0a;
    --card: #131313;
    --text: #f0f0f0;
    --muted: #9a9a9a;
    --accent: #E8D9C4;
    --pale: #d9e6ee;
    --radius: 14px;

    /* Typography tweaks */
    --h-track: -0.01em;
    --h-leading: 1.08;
    --sh-track: 0em;
    --sh-leading: 1.3;
    --b-track: 0em;
    --b-leading: 1.6;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { background: var(--bg); color: var(--text); font-family: "Zalando Sans", system-ui, sans-serif; -webkit-font-smoothing: antialiased; }
  body { letter-spacing: var(--b-track); line-height: var(--b-leading); }

  /* Broad typography tweak hooks */
  body h1, body h2, body .hero h1, body .section-narrow h2,
  body .proven h2, body .final-cta h2, body .stat .big {
    letter-spacing: var(--h-track) !important;
    line-height: var(--h-leading) !important;
  }
  body h3, body h4, body .prod-title, body .cs-title,
  body .t-name, body .case-sub, body .nav-links a, body .wordmark,
  body .prod-kicker, body .stat .chan, body .cs-tags, body .foot h5 {
    letter-spacing: var(--sh-track) !important;
    line-height: var(--sh-leading) !important;
  }
  body p, body li, body .hero p, body .section-narrow p,
  body .trust-lead, body .partners-copy, body .prod-body,
  body .t-body, body .cs-sub, body .stat .note, body .final-cta p,
  body .foot li, body .foot-brand p, body .video-caption {
    letter-spacing: var(--b-track) !important;
    line-height: var(--b-leading) !important;
  }

  .container { max-width: 1180px; margin: 0 auto; padding: 0 32px; }

  /* Nav */
  .nav {
    display: flex; align-items: center; justify-content: space-between;
    padding: 22px 32px;
    position: sticky; top: 0; z-index: 20;
    background: rgba(10,10,10,0.85); backdrop-filter: blur(12px);
    border-bottom: 1px solid #1a1a1a;
  }
  .wordmark { font-weight: 800; font-size: 18px; letter-spacing: -0.02em; color: var(--text); text-decoration: none; }
  .wordmark .dot { color: var(--accent); }
  .nav-links { display: flex; gap: 28px; list-style: none; }
  .nav-links a { color: #c4c4c4; text-decoration: none; font-size: 13.5px; transition: color .15s; }
  .nav-links a:hover { color: var(--text); }

  /* Hero */
  .hero { padding: 100px 0 60px; max-width: 880px; }
  .hero h1 {
    font-size: clamp(36px, 5vw, 60px);
    font-weight: 800;
    letter-spacing: -0.03em;
    margin-bottom: 22px;
    text-wrap: balance;
  }
  .hero h1 .accent { color: var(--accent); font-style: italic; font-weight: 500; }
  .hero p { color: var(--muted); font-size: clamp(15px, 1.4vw, 17px); max-width: 640px; text-wrap: pretty; }

  /* Buttons */
  .btn {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 13px 24px;
    border-radius: 999px;
    font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase;
    font-weight: 600;
    text-decoration: none;
    border: 1px solid transparent;
    cursor: pointer;
    transition: transform .15s, background .15s, color .15s, border-color .15s;
    font-family: inherit;
  }
  .btn-light { background: var(--text); color: #000; }
  .btn-light:hover { transform: translateY(-1px); }
  .btn-dark { background: #111; color: #fff; border: 1px solid #2e2e2e; }
  .btn-dark:hover { border-color: #fff; }
  .btn-outline { background: transparent; color: #fff; border-color: #2e2e2e; }
  .btn-outline:hover { background: #1a1a1a; }

  /* Video band */
  .video-band {
    background: var(--pale);
    color: #1a1a1a;
    padding: 70px 0;
    margin-top: 40px;
  }
  .video-band .vb-inner {
    max-width: 1180px; margin: 0 auto; padding: 0 32px;
    display: grid; grid-template-columns: 1.2fr 1fr; gap: 48px; align-items: center;
  }
  .video-band h2 { font-size: clamp(28px, 3vw, 38px); font-weight: 800; letter-spacing: -0.02em; margin-bottom: 14px; }
  .video-band .video-caption { color: #4a4a4a; font-size: 15px; max-width: 460px; }
  .video-frame {
    aspect-ratio: 16/9;
    background: #c0d0db;
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    color: #6b8090; font-size: 13px; letter-spacing: 0.12em; text-transform: uppercase;
  }

  /* Section narrow */
  .section-narrow { max-width: 760px; margin: 100px auto; padding: 0 32px; text-align: center; }
  .section-narrow h2 { font-size: clamp(28px, 3.2vw, 40px); font-weight: 800; margin-bottom: 16px; letter-spacing: -0.02em; }
  .section-narrow p.trust-lead { color: var(--muted); font-size: 15.5px; max-width: 580px; margin: 0 auto; }

  /* Logo marquee */
  .marquee {
    overflow: hidden;
    position: relative;
    margin: 50px 0;
    mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent);
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent);
  }
  .marquee-track {
    display: flex; gap: 70px; align-items: center;
    width: max-content;
    animation: scroll-x 60s linear infinite;
  }
  .marquee:hover .marquee-track { animation-play-state: paused; }
  .logo {
    color: #d8d8d8;
    opacity: 0.85;
    display: inline-flex; align-items: center;
    height: 62px;
  }
  .logo img {
    max-height: 62px; max-width: 200px;
    width: auto; height: auto;
    object-fit: contain;
    opacity: 0.9;
    transition: opacity .2s;
  }
  .logo:hover img { opacity: 1; }
  @keyframes scroll-x {
    from { transform: translateX(0); }
    to   { transform: translateX(-50%); }
  }
  .partners-copy {
    text-align: center; color: #a6a6a6;
    max-width: 720px; margin: 64px auto 10px;
    font-size: 15px;
  }
  .partners-copy .em { color: #cfcfcf; display: block; margin-top: 18px; font-weight: 500; }

  /* Services carousel */
  .services-section { padding: 80px 0 40px; }
  .services-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 28px; }
  .services-head h2 { font-size: 28px; font-weight: 700; letter-spacing: -0.02em; }
  .services-arrows { display: flex; gap: 8px; }
  .circle-btn {
    width: 44px; height: 44px; border-radius: 999px;
    background: #111; color: #fff; border: 1px solid #2a2a2a;
    display: inline-flex; align-items: center; justify-content: center;
    cursor: pointer;
    transition: background .15s, border-color .15s;
  }
  .circle-btn:hover { background: #141414; border-color: #3d3d3d; }

  .services-track-wrap {
    overflow: hidden;
    mask-image: linear-gradient(90deg, transparent, #000 4%, #000 96%, transparent);
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 4%, #000 96%, transparent);
  }
  .services-track {
    display: flex; gap: 18px;
    width: max-content;
    animation: services-scroll 70s linear infinite;
  }
  .services-track.paused { animation-play-state: paused; }

  .service {
    flex-shrink: 0;
    width: 200px; height: 220px;
    background: var(--card);
    border-radius: 14px;
    border: 1px solid #1b1b1b;
    text-decoration: none; color: var(--text);
    display: flex; flex-direction: column; justify-content: space-between;
    padding: 22px;
    transition: border-color .2s, transform .2s;
  }
  .service:hover { border-color: #3a3a3a; transform: translateY(-2px); }
  .service .tile {
    width: 60px; height: 60px;
    background: #f0f0f0;
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
  }
  .service .label { font-size: 16px; font-weight: 600; }
  @keyframes services-scroll {
    from { transform: translateX(0); }
    to   { transform: translateX(-50%); }
  }

  /* Proven path */
  .proven { padding: 60px 0 100px; }
  .proven h2 {
    font-size: clamp(30px, 3.2vw, 40px);
    font-weight: 800; letter-spacing: -0.02em;
    max-width: 620px; margin: 0 0 36px;
  }
  .prod-card {
    background: var(--card);
    border-radius: var(--radius);
    padding: 28px 32px;
    margin-bottom: 16px;
    border: 1px solid #1b1b1b;
  }
  .prod-head { display: flex; gap: 16px; align-items: center; margin-bottom: 14px; }
  .prod-glyph { width: 30px; height: 30px; color: #fff; }
  .prod-kicker {
    font-size: 11px; letter-spacing: 0.16em; text-transform: uppercase;
    color: #cfcfcf; font-weight: 600; margin-bottom: 4px;
  }
  .prod-title { font-size: 19px; font-weight: 700; margin: 0; }
  .prod-body { color: #9f9f9f; font-size: 14.5px; max-width: 720px; margin: 0; }
  .prod-card .prod-link {
    display: inline-flex; align-items: center; gap: 8px;
    margin-top: 18px;
    color: #e6e6e6;
    font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase;
    font-weight: 600;
    padding: 10px 16px;
    border: 1px solid #2a2a2a;
    border-radius: 999px;
    text-decoration: none;
    transition: border-color .15s, background .15s, color .15s, transform .15s;
  }
  .prod-card .prod-link:hover { border-color: #fff; color: #fff; background: #141414; transform: translateY(-1px); }
  .prod-card .prod-link .arrow { transition: transform .15s; }
  .prod-card .prod-link:hover .arrow { transform: translateX(3px); }
  .cta-row { display: flex; gap: 12px; margin-top: 24px; }

  /* Case study stats */
  .case-studies { padding: 30px 0 40px; }
  .case-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 56px;
    max-width: 880px; margin: 0 auto;
  }
  .case-head { text-align: center; margin-bottom: 30px; }
  .case-logo { height: 76px; margin: 0 auto 14px; display: flex; align-items: center; justify-content: center; }
  .case-logo img { max-height: 76px; max-width: 240px; width: auto; height: auto; object-fit: contain; }
  .case-services {
    display: flex; gap: 8px; justify-content: center; flex-wrap: wrap;
    margin: 0 auto 16px;
  }
  .case-service {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 6px 12px 6px 8px;
    border: 1px solid #2a2a2a; border-radius: 999px;
    font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase;
    color: #d8d8d8; font-weight: 600; background: #0e0e0e;
  }
  .case-service .ic {
    width: 22px; height: 22px;
    background: #f0f0f0; border-radius: 999px;
    display: inline-flex; align-items: center; justify-content: center;
  }
  .case-service .ic svg { width: 14px; height: 14px; }
  .case-sub { color: #a6a6a6; font-size: 13.5px; max-width: 280px; margin: 0 auto; }
  .stat { padding: 16px 0; border-top: 1px solid #1a1a1a; }
  .stat .chan {
    font-size: 13.5px; letter-spacing: 0.16em; text-transform: uppercase; color: #8a8a8a;
    margin-bottom: 6px;
  }
  .stat .big { font-size: 30px; font-weight: 800; }
  .stat .big .count {
    display: inline-block;
    transform: translateY(6px); opacity: 0;
    transition: transform .9s cubic-bezier(.22,.61,.36,1), opacity .6s ease;
  }
  .stat.in-view .big .count { transform: translateY(0); opacity: 1; }
  .stat .chan, .stat .note {
    opacity: 0; transform: translateY(8px);
    transition: opacity .5s ease, transform .6s cubic-bezier(.22,.61,.36,1);
  }
  .stat.in-view .chan { opacity: 1; transform: translateY(0); transition-delay: .05s; }
  .stat.in-view .note { opacity: 1; transform: translateY(0); transition-delay: .55s; }
  .stat .note { color: #8a8a8a; font-size: 16px; margin-top: 4px; }
  .placeholder-tag {
    display: inline-block; margin-left: 8px; font-size: 10px; letter-spacing: 0.12em;
    text-transform: uppercase; padding: 3px 8px; border-radius: 999px;
    background: rgba(232,217,196,0.12); color: var(--accent);
    border: 1px solid rgba(232,217,196,0.3); vertical-align: middle;
  }

  /* Testimonial */
  .testimonial {
    max-width: 740px; margin: 100px auto 60px; text-align: center; padding: 0 32px;
  }
  .t-head { display: flex; align-items: center; justify-content: center; gap: 14px; margin-bottom: 26px; }
  .avatar { width: 44px; height: 44px; border-radius: 999px; background: linear-gradient(135deg, #2a2a2a, #1a1a1a); border: 1px solid #2e2e2e; }
  .t-name { font-weight: 700; font-size: 14px; }
  .t-role { font-size: 12px; color: #8a8a8a; }
  .t-body { font-size: 19px; color: #d8d8d8; font-style: italic; line-height: 1.6; }

  /* Case study peek carousel */
  .cs-peek { padding: 70px 0 30px; position: relative; }
  .cs-peek h2 { font-size: 28px; font-weight: 700; margin-bottom: 28px; padding: 0 32px; max-width: 1180px; margin-left: auto; margin-right: auto; letter-spacing: -0.02em; }
  .cs-stage { position: relative; overflow: hidden; padding: 20px 0; }
  .cs-viewport { display: flex; gap: 22px; will-change: transform; }
  .cs-slide {
    flex-shrink: 0; width: 580px;
    transition: transform .55s cubic-bezier(.22,.61,.36,1), opacity .4s;
    opacity: 0.45; transform: scale(0.95);
  }
  .cs-slide.active { opacity: 1; transform: scale(1); }
  .cs-media {
    width: 100%; aspect-ratio: 16/10;
    border-radius: 14px; overflow: hidden; position: relative;
    background: #111;
  }
  .cs-media .ph {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
  }
  .cs-meta { padding: 18px 4px 6px; position: relative; }
  .cs-title { font-weight: 700; font-size: 16px; padding-right: 56px; }
  .cs-sub { color: #9e9e9e; font-size: 13.5px; margin-top: 3px; padding-right: 56px; }
  .cs-tags { color: #7c7c7c; font-size: 11px; letter-spacing: 0.14em; text-transform: uppercase; margin-top: 10px; }
  .cs-view {
    position: absolute; top: 18px; right: 4px;
    width: 42px; height: 42px;
    border: 1px solid #2a2a2a; border-radius: 999px;
    background: transparent; color: #d8d8d8;
    display: inline-flex; align-items: center; justify-content: center;
    text-decoration: none;
    transition: border-color .15s, background .15s, color .15s, transform .15s;
  }
  .cs-view:hover { border-color: #fff; color: #fff; background: #141414; transform: translateY(-1px); }
  .cs-view svg { transition: transform .15s; }
  .cs-view:hover svg { transform: translate(2px, -2px); }
  .cs-view[aria-disabled="true"] { opacity: 0.35; pointer-events: none; }
  .cs-arrows {
    position: absolute; inset: 0; pointer-events: none;
    display: flex; justify-content: space-between; align-items: center; padding: 0 18px;
  }
  .cs-arrows .circle-btn { pointer-events: auto; }

  /* Final CTA */
  .final-cta { padding: 100px 0 70px; text-align: center; max-width: 760px; margin: 0 auto; }
  .final-cta h2 { font-size: clamp(32px, 4vw, 48px); font-weight: 800; letter-spacing: -0.025em; margin-bottom: 16px; text-wrap: balance; }
  .final-cta p { color: #a6a6a6; font-size: 16px; margin-bottom: 8px; }

  /* Schedule form */
  .schedule-wrap {
    max-width: 760px; margin: 30px auto 0;
    display: none;
  }
  .schedule-wrap.open { display: block; }
  #scheduleCard {
    background: #0f0f0f; border: 1px solid #1f1f1f;
    border-radius: 18px; padding: 30px;
    text-align: left;
  }
  .sc-close {
    float: right; background: transparent; color: #9a9a9a;
    border: 1px solid #2a2a2a; border-radius: 999px;
    padding: 6px 12px; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase;
    cursor: pointer; font-family: inherit;
  }
  .sc-close:hover { color: #fff; border-color: #fff; }
  .sc-h3 { font-size: 22px; font-weight: 700; margin-bottom: 6px; letter-spacing: -0.01em; }
  .sc-sub { color: #9a9a9a; font-size: 13.5px; margin-bottom: 22px; }
  .topic-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 22px;
  }
  .topic {
    position: relative; cursor: pointer;
  }
  .topic input { position: absolute; opacity: 0; pointer-events: none; }
  .topic-card {
    border: 1px solid #2a2a2a; border-radius: 12px;
    padding: 14px 12px; text-align: center;
    font-size: 12.5px; font-weight: 600; color: #b8b8b8;
    transition: border-color .15s, color .15s, background .15s;
  }
  .topic input:checked + .topic-card { border-color: #fff; color: #fff; background: #141414; }
  .form-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 14px;
  }
  .form-grid .full { grid-column: 1 / -1; }
  .field label { display: block; font-size: 11px; letter-spacing: 0.14em; text-transform: uppercase; color: #8a8a8a; margin-bottom: 6px; font-weight: 600; }
  .field input, .field select, .field textarea {
    width: 100%; background: #0a0a0a; border: 1px solid #1f1f1f;
    border-radius: 10px; padding: 12px 14px;
    color: var(--text); font-family: inherit; font-size: 14px;
    transition: border-color .15s;
  }
  .field input:focus, .field select:focus, .field textarea:focus {
    outline: none; border-color: #4a4a4a;
  }
  .field textarea { resize: vertical; min-height: 80px; }
  .field input:disabled, .field select:disabled { opacity: 0.5; cursor: not-allowed; }
  .field-help { font-size: 11px; color: #6a6a6a; margin-top: 4px; }
  .sc-submit { margin-top: 22px; }
  .sc-success { display: none; padding: 30px; text-align: center; }
  .sc-success .check {
    width: 50px; height: 50px; margin: 0 auto 16px;
    border-radius: 999px; background: var(--accent); color: #000;
    display: flex; align-items: center; justify-content: center;
  }

  /* Footer */
  .foot {
    border-top: 1px solid #1a1a1a; padding: 60px 32px 30px;
    margin-top: 80px;
  }
  .foot-grid { max-width: 1180px; margin: 0 auto; display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 40px; }
  .foot-brand p { color: #9a9a9a; font-size: 13px; margin-top: 14px; max-width: 320px; }
  .foot h5 { font-size: 11px; letter-spacing: 0.16em; text-transform: uppercase; color: #cfcfcf; margin-bottom: 16px; }
  .foot ul { list-style: none; }
  .foot li { margin-bottom: 8px; }
  .foot a { color: #9a9a9a; text-decoration: none; font-size: 13.5px; transition: color .15s; }
  .foot a:hover { color: var(--text); }
  .foot-bottom { max-width: 1180px; margin: 50px auto 0; padding-top: 22px; border-top: 1px solid #1a1a1a; color: #6a6a6a; font-size: 12px; display: flex; justify-content: space-between; }

  @media (max-width: 860px) {
    .foot-grid { grid-template-columns: 1fr 1fr; }
    .case-grid { grid-template-columns: 1fr; gap: 28px; }
    .cs-slide { width: 82vw; }
    .video-band .vb-inner { grid-template-columns: 1fr; }
    .form-grid, .topic-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<nav class="nav">
  <a class="wordmark" href="index.html">Nifty<span class="dot">·</span></a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="nifty-launch.html">Nifty Launch</a></li>
    <li><a href="nifty-core.html">Nifty Core</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#openSchedule" id="navContact">Contact</a></li>
  </ul>
</nav>

<section class="container hero" data-screen-label="01 Hero">
  <h1>Marketing built to <span class="accent">scale</span> with your business.</h1>
  <p>Nifty Fifty Solutions partners with growth-stage companies to build and run marketing systems engineered for clarity, credibility, and conversion.</p>
</section>

<!-- ============ VIDEO BAND ============ -->
<section class="video-band" data-screen-label="02 Video Band">
  <div class="vb-inner">
    <div>
      <h2>Strategy you can see in motion.</h2>
      <p class="video-caption">A short look at how we partner with our clients — from brand foundation to ongoing growth.</p>
    </div>
    <div class="video-frame">Video Placeholder</div>
  </div>
</section>

<!-- ============ TRUSTED BY ============ -->
<section class="section-narrow" data-screen-label="03 Trusted By">
  <h2>Trusted by leaders cutting through the noise.</h2>
  <p class="trust-lead">A growing roster of brands choosing partnership over transactions.</p>
</section>

<div class="marquee">
  <div class="marquee-track" id="logoTrack"></div>
</div>

<div class="container">
  <div class="partners-copy">
    Nifty Fifty Solutions partners with growth-stage companies to build and run marketing systems designed to scale. We create brand foundations and operate as a fractional marketing department, overseeing strategy and multichannel execution.
    <span class="em">Results earned through partnership, not transactions.</span>
  </div>
</div>

<!-- ============ SERVICES ============ -->
<section class="container services-section" id="services" data-screen-label="04 Services">
  <div class="services-head">
    <h2>What we do</h2>
    <div class="services-arrows">
      <button class="circle-btn" id="svcPrev" aria-label="Previous services">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 18l-6-6 6-6"/></svg>
      </button>
      <button class="circle-btn" id="svcNext" aria-label="Next services">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg>
      </button>
    </div>
  </div>
  <div class="services-track-wrap">
    <div class="services-track" id="svcTrack"></div>
  </div>
</section>

<!-- ============ PROVEN PATH ============ -->
<section class="container proven" data-screen-label="05 Proven Path">
  <h2>A proven path from brand foundation to scalable growth</h2>

  <div class="prod-card">
    <div class="prod-head">
      <svg class="prod-glyph" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="square">
        <path d="M6 26 L16 6 L26 26"/>
      </svg>
      <div>
        <div class="prod-kicker">Launch</div>
        <h3 class="prod-title">Build Your Brand's Marketing Engine.</h3>
      </div>
    </div>
    <p class="prod-body">We align strategy, messaging, visual identity, video, and your website into a cohesive brand platform designed for credibility, clarity, and conversion.</p>
    <a class="prod-link" href="nifty-launch.html">
      Learn more about Nifty Launch
      <svg class="arrow" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
    </a>
  </div>

  <div class="prod-card">
    <div class="prod-head">
      <svg class="prod-glyph" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2.2">
        <path d="M25 10a10 10 0 1 0 0 12" fill="none" stroke-linecap="square"/>
      </svg>
      <div>
        <div class="prod-kicker">Core</div>
        <h3 class="prod-title">Run Your Brand's Marketing Engine.</h3>
      </div>
    </div>
    <p class="prod-body">We operate as your fractional marketing department. Our team partners with you for ongoing strategy and multichannel execution so your engine runs without constant oversight.</p>
    <a class="prod-link" href="nifty-core.html">
      Learn more about Nifty Core
      <svg class="arrow" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 5l7 7-7 7"/></svg>
    </a>
  </div>

  <div class="cta-row">
    <a class="btn btn-light" href="#openSchedule" data-topic="Nifty Launch">Talk Nifty Launch</a>
    <a class="btn btn-dark" href="#openSchedule" data-topic="Nifty Core">Talk Nifty Core</a>
  </div>
</section>

<!-- ============ CASE STUDY STATS ============ -->
<section class="container case-studies" data-screen-label="06 Case Study Stats">
  <div class="case-grid">
    <div>
      <div class="case-head">
        <div class="case-logo">
          <img src="Client Logos (White)/Aplin Custom Homes.png" alt="Aplin Custom Homes">
        </div>
        <div class="case-services" id="aplinServices"></div>
        <p class="case-sub">Social started from scratch on TikTok in Nov 2025</p>
      </div>
      <div class="stat"><div class="chan">TikTok</div><div class="big">1,000+</div><div class="note">followers from zero</div></div>
      <div class="stat"><div class="chan">TikTok</div><div class="big">230,000+</div><div class="note">total media views</div></div>
      <div class="stat"><div class="chan">Facebook</div><div class="big">124,000+</div><div class="note">organic media views</div></div>
      <div class="stat"><div class="chan">Instagram</div><div class="big">38,000+</div><div class="note">total content reach</div></div>
    </div>
    <div>
      <div class="case-head">
        <div class="case-logo">
          <img src="Client Logos (White)/Texas Outdoor Oasis.png" alt="Texas Outdoor Oasis">
        </div>
        <div class="case-services" id="texasServices"></div>
        <p class="case-sub">Texas Outdoor Oasis PPC + Organic Social</p>
      </div>
      <div class="stat"><div class="chan">Meta Ads</div><div class="big">31.6x ROAS <span class="placeholder-tag">Placeholder</span></div><div class="note">in Q1 2026 ($1.3M in revenue)</div></div>
      <div class="stat"><div class="chan">Facebook</div><div class="big">222,000+</div><div class="note">organic media views in first four months</div></div>
      <div class="stat"><div class="chan">Instagram</div><div class="big">334,000+</div><div class="note">total content reach in first four months</div></div>
      <div class="stat"><div class="chan">Facebook</div><div class="big">+23%</div><div class="note">follower growth in first four months</div></div>
    </div>
  </div>

  <div class="testimonial" data-screen-label="07 Testimonial">
    <div class="t-head">
      <div class="avatar"></div>
      <div>
        <div class="t-name">Trusted Partner</div>
        <div class="t-role">Client testimonial</div>
      </div>
    </div>
    <p class="t-body">"Nifty Fifty Solutions has been an exceptional partner. They take ownership, execute with precision, and deliver outcomes that move our business forward."</p>
  </div>
</section>

<!-- ============ CASE STUDY PEEK ============ -->
<section class="cs-peek" id="work" data-screen-label="08 Case Study Carousel">
  <h2>Selected Work</h2>
  <div class="cs-stage">
    <div class="cs-viewport" id="csViewport"></div>
    <div class="cs-arrows">
      <button class="circle-btn" id="csPrev" aria-label="Previous">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 18l-6-6 6-6"/></svg>
      </button>
      <button class="circle-btn" id="csNext" aria-label="Next">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18l6-6-6-6"/></svg>
      </button>
    </div>
  </div>
</section>

<!-- ============ FINAL CTA ============ -->
<section class="container final-cta" data-screen-label="09 Final CTA">
  <h2>Choose marketing that grows with you.</h2>
  <p>Gain clarity, consistency, and momentum.</p>
  <p>A short conversation is all it takes for your next phase of growth.</p>
  <button class="btn btn-light" id="openSchedule" style="margin-top: 22px;">Schedule a call</button>

  <div class="schedule-wrap" id="scheduleWrap" aria-hidden="true">
    <div id="scheduleCard">
      <button class="sc-close" id="closeSchedule">Close</button>
      <div id="scheduleForm">
        <h3 class="sc-h3">Let's talk.</h3>
        <p class="sc-sub">Pick what you'd like to discuss and we'll send a confirmation within a business day.</p>

        <div class="topic-grid">
          <label class="topic"><input type="radio" name="topic" value="Nifty Launch"><div class="topic-card">Nifty Launch</div></label>
          <label class="topic"><input type="radio" name="topic" value="Nifty Core"><div class="topic-card">Nifty Core</div></label>
          <label class="topic"><input type="radio" name="topic" value="Video"><div class="topic-card">Video</div></label>
          <label class="topic"><input type="radio" name="topic" value="Other"><div class="topic-card">Other / Open</div></label>
        </div>

        <form id="scForm">
          <div class="form-grid">
            <div class="field">
              <label>Name</label>
              <input type="text" name="name" required>
            </div>
            <div class="field">
              <label>Company</label>
              <input type="text" name="company">
            </div>
            <div class="field full">
              <label id="budgetLabel">Project budget</label>
              <select name="budget" id="budgetSelect" disabled>
                <option value="">Pick a project type first</option>
              </select>
              <div class="field-help" id="budgetHelp"></div>
            </div>
            <div class="field full">
              <label>Brief project description</label>
              <textarea name="description" placeholder="A few sentences about what you're working on…"></textarea>
            </div>
            <div class="field">
              <label>Preferred date / time</label>
              <input type="text" name="preferred" placeholder="e.g., Tue afternoons CT">
            </div>
            <div class="field">
              <label>How did you hear about us?</label>
              <select name="source">
                <option>Referral</option>
                <option>Search</option>
                <option>Social media</option>
                <option>Event or press</option>
                <option>Other</option>
              </select>
            </div>
          </div>
          <button type="submit" class="btn btn-light sc-submit">Send request</button>
        </form>
      </div>
      <div class="sc-success" id="scSuccess">
        <div class="check"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M5 13l4 4L19 7"/></svg></div>
        <div class="sc-h3">Request received.</div>
        <p class="sc-sub" id="successDetail"></p>
      </div>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer class="foot" data-screen-label="10 Footer">
  <div class="foot-grid">
    <div class="foot-brand">
      <div class="wordmark">Nifty<span class="dot" style="color:var(--accent);">·</span></div>
      <p>Nifty Fifty Solutions partners with growth-stage companies to build and run marketing systems engineered to scale.</p>
    </div>
    <div>
      <h5>Services</h5>
      <ul>
        <li><a href="nifty-launch.html">Nifty Launch</a></li>
        <li><a href="nifty-core.html">Nifty Core</a></li>
        <li><a href="#services">All services</a></li>
      </ul>
    </div>
    <div>
      <h5>Company</h5>
      <ul>
        <li><a href="#work">Work</a></li>
        <li><a href="#openSchedule">Contact</a></li>
      </ul>
    </div>
    <div>
      <h5>Connect</h5>
      <ul>
        <li><a href="#">LinkedIn</a></li>
        <li><a href="#">Instagram</a></li>
      </ul>
    </div>
  </div>
  <div class="foot-bottom">
    <span>© 2026 Nifty Fifty Solutions</span>
    <span>Built with care.</span>
  </div>
</footer>

<script>
/* Logo marquee */
const logos = [
  { name: 'Atlético Dallas', file: 'Atletico Dallas.png' },
  { name: 'Aplin Custom Homes', file: 'Aplin Custom Homes.png' },
  { name: 'Atmos Energy', file: 'Atmos Energy.png' },
  { name: 'Clear Technologies', file: 'Clear Technologies.png' },
  { name: 'Core Scientific', file: 'Core Scientific.png' },
  { name: 'Dallas Morning News', file: 'Dallas Morning News.png' },
  { name: 'Gleco Paint and Powder Coating', file: 'Gleco Paint and Powder Coating.png' },
  { name: 'Gleco Plating', file: 'Gleco Plating.png' },
  { name: 'NTXGen Advisors', file: 'NTXGen Advisors.png' },
  { name: 'Party Time Texas', file: 'Party Time Texas.png' },
  { name: 'Plastipak Packaging', file: 'Plastipak Packaging Inc.png' },
  { name: 'Riddle Brothers Roofing', file: 'Riddle Brothers Roofing and Construction.png' },
  { name: 'Texas Outdoor Oasis', file: 'Texas Outdoor Oasis.png' },
  { name: 'Visual One Intelligence', file: 'Visual One Intelligence.png' }
];
function logoHTML(l) {
  return `<div class="logo" title="${l.name}"><img src="Client Logos (White)/${l.file}" alt="${l.name}" loading="lazy"></div>`;
}
(function(){
  const t = document.getElementById('logoTrack');
  const g = () => logos.map(logoHTML).join('');
  t.innerHTML = g() + g();
})();

/* Services carousel */
const services = [
  { name: 'Strategy', symbol: 'tri' },
  { name: 'Graphic Design', symbol: 'circle' },
  { name: 'Social Media', symbol: 'squares' },
  { name: 'Photography', symbol: 'aperture' },
  { name: 'Video', symbol: 'chevron' },
  { name: 'Branding', symbol: 'diamond' },
  { name: 'SEO', symbol: 'grid' },
  { name: 'Web Design', symbol: 'arc' },
  { name: 'Paid Media', symbol: 'target' },
  { name: 'Content', symbol: 'stack' },
  { name: 'Email', symbol: 'envelope' },
  { name: 'Analytics', symbol: 'bars' }
];
function symbolSVG(kind) {
  const sw = 2.2, st = '#111';
  switch(kind){
    case 'tri':      return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><polygon points="24,8 40,38 8,38" stroke="${st}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'circle':   return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="16" stroke="${st}" stroke-width="${sw}"/><circle cx="24" cy="24" r="5" fill="${st}"/></svg>`;
    case 'squares':  return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><rect x="6" y="6" width="14" height="14" stroke="${st}" stroke-width="${sw}"/><rect x="28" y="6" width="14" height="14" stroke="${st}" stroke-width="${sw}"/><rect x="6" y="28" width="14" height="14" stroke="${st}" stroke-width="${sw}"/><rect x="28" y="28" width="14" height="14" stroke="${st}" stroke-width="${sw}"/></svg>`;
    case 'aperture': return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="16" stroke="${st}" stroke-width="${sw}"/><path d="M24 8 L32 24 M24 40 L16 24 M8 24 L24 16 M40 24 L24 32" stroke="${st}" stroke-width="${sw}"/></svg>`;
    case 'chevron':  return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><polygon points="14,10 38,24 14,38" stroke="${st}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'diamond':  return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><polygon points="24,6 42,24 24,42 6,24" stroke="${st}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'grid':     return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><path d="M8 8 H40 M8 24 H40 M8 40 H40 M8 8 V40 M24 8 V40 M40 8 V40" stroke="${st}" stroke-width="${sw}"/></svg>`;
    case 'arc':      return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><path d="M6 38 A 24 24 0 0 1 42 38" stroke="${st}" stroke-width="${sw}" fill="none"/><circle cx="24" cy="38" r="3" fill="${st}"/></svg>`;
    case 'target':   return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="18" stroke="${st}" stroke-width="${sw}"/><circle cx="24" cy="24" r="10" stroke="${st}" stroke-width="${sw}"/><circle cx="24" cy="24" r="3" fill="${st}"/></svg>`;
    case 'stack':    return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><rect x="10" y="10" width="28" height="6" stroke="${st}" stroke-width="${sw}"/><rect x="10" y="21" width="28" height="6" stroke="${st}" stroke-width="${sw}"/><rect x="10" y="32" width="28" height="6" stroke="${st}" stroke-width="${sw}"/></svg>`;
    case 'envelope': return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><rect x="6" y="12" width="36" height="24" stroke="${st}" stroke-width="${sw}"/><path d="M6 14 L24 28 L42 14" stroke="${st}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'bars':     return `<svg width="32" height="32" viewBox="0 0 48 48" fill="none"><rect x="8" y="28" width="6" height="14" stroke="${st}" stroke-width="${sw}"/><rect x="20" y="18" width="6" height="24" stroke="${st}" stroke-width="${sw}"/><rect x="32" y="8" width="6" height="34" stroke="${st}" stroke-width="${sw}"/></svg>`;
  }
  return '';
}
(function(){
  const track = document.getElementById('svcTrack');
  const make = () => services.map(s => `<a class="service" href="#"><div class="tile">${symbolSVG(s.symbol)}</div><div class="label">${s.name}</div></a>`).join('');
  track.innerHTML = make() + make();
  const wrap = track.parentElement;
  wrap.addEventListener('mouseenter', () => track.classList.add('paused'));
  wrap.addEventListener('mouseleave', () => track.classList.remove('paused'));
  document.getElementById('svcNext').addEventListener('click', () => { wrap.scrollBy({left: 220, behavior: 'smooth'}); });
  document.getElementById('svcPrev').addEventListener('click', () => { wrap.scrollBy({left: -220, behavior: 'smooth'}); });
})();

/* Case study peek carousel */
const caseStudies = [
  {
    title: 'Core Scientific x Cadillac Formula 1 Launch Video',
    sub: 'High Speed and High Powered Brand Partnership Reveal',
    tags: 'VIDEO PRODUCTION · B2B TECH · SPORTS',
    href: 'case-studies/core-scientific-cadillac-f1.html',
    media: `<div class="ph" style="background: #050a12;">
      <img src="Case Study Images/Core Scientific Cadillac F1/Core Scientific Cadillac F1 Case Study.jpg" alt="Core Scientific x Cadillac F1" style="position:absolute; inset:0; width:100%; height:100%; object-fit:cover;">
    </div>`
  },
  {
    title: "Aplin Homes Social Launch",
    sub: 'TikTok from zero to 230k views',
    tags: 'SOCIAL · CONTENT · STRATEGY',
    media: `<div class="ph" style="background: linear-gradient(135deg, #1c1c1c 0%, #2a2a2a 60%, #121212 100%);">
      <svg width="50%" height="50%" viewBox="0 0 100 100" style="position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);">
        <path d="M20 80 L50 20 L80 80 M32 64 H68" stroke="#e0e0e0" stroke-width="3" fill="none" stroke-linecap="square"/>
      </svg>
    </div>`
  },
  {
    title: 'Texas Outdoor Oasis',
    sub: 'PPC + Organic Social campaign',
    tags: 'PAID MEDIA · SOCIAL · STRATEGY',
    media: `<div class="ph" style="background: linear-gradient(180deg, #1a1410 0%, #261c15 50%, #0f0a07 100%);">
      <svg width="40%" height="60%" viewBox="0 0 100 100" style="position:absolute; left:50%; top:50%; transform:translate(-50%,-50%);">
        <path d="M50 10 L55 35 L80 35 L60 50 L70 78 L50 62 L30 78 L40 50 L20 35 L45 35 Z" fill="#e8c9a6"/>
      </svg>
    </div>`
  }
];
(function buildCS(){
  const vp = document.getElementById('csViewport');
  vp.innerHTML = caseStudies.map((c, i) => {
    const linkAttrs = c.href
      ? `href="${c.href}" aria-label="View ${c.title} case study"`
      : `href="#" aria-disabled="true" onclick="event.preventDefault();"`;
    return `
    <div class="cs-slide" data-i="${i}">
      <div class="cs-media">${c.media}</div>
      <div class="cs-meta">
        <a class="cs-view" ${linkAttrs}>
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="square">
            <path d="M7 17 L17 7"/><path d="M9 7 H17 V15"/>
          </svg>
        </a>
        <div class="cs-title">${c.title}</div>
        <div class="cs-sub">${c.sub}</div>
        <div class="cs-tags">${c.tags}</div>
      </div>
    </div>`;
  }).join('');
  let active = 0;
  const slides = [...vp.querySelectorAll('.cs-slide')];
  const SLIDE_W = 580 + 22;
  function render() {
    slides.forEach((s, i) => s.classList.toggle('active', i === active));
    const containerW = vp.parentElement.clientWidth;
    const shift = -active * SLIDE_W + (containerW / 2 - SLIDE_W / 2) - 11;
    vp.style.transform = `translateX(${shift}px)`;
    vp.style.transition = 'transform .55s cubic-bezier(.22,.61,.36,1)';
  }
  vp.style.width = 'max-content';
  document.getElementById('csNext').addEventListener('click', () => { active = (active + 1) % slides.length; render(); });
  document.getElementById('csPrev').addEventListener('click', () => { active = (active - 1 + slides.length) % slides.length; render(); });
  window.addEventListener('resize', render);
  render();
})();

/* Case study service chips */
(function(){
  function chip(k, l) { return `<span class="case-service"><span class="ic">${symbolSVG(k)}</span>${l}</span>`; }
  const a = document.getElementById('aplinServices');
  const t = document.getElementById('texasServices');
  if (a) a.innerHTML = chip('squares', 'Social Media');
  if (t) t.innerHTML = chip('target', 'Paid Media') + chip('squares', 'Social Media');
})();

/* Stat counters */
(function(){
  const stats = document.querySelectorAll('.case-studies .stat');
  if (!stats.length) return;
  function fmt(n, c, d) {
    let v = d > 0 ? n.toFixed(d) : Math.round(n).toString();
    if (c) { const p = v.split('.'); p[0] = p[0].replace(/\B(?=(\d{3})+(?!\d))/g, ','); v = p.join('.'); }
    return v;
  }
  stats.forEach(stat => {
    const big = stat.querySelector('.big');
    if (!big) return;
    const tagEl = big.querySelector('.placeholder-tag');
    const tagHTML = tagEl ? ' ' + tagEl.outerHTML : '';
    const text = big.childNodes[0] ? big.childNodes[0].textContent.trim() : big.textContent.trim();
    const m = text.match(/^(\D*?)([\d.,]+)(.*)$/);
    if (!m) return;
    const target = parseFloat(m[2].replace(/,/g, ''));
    const decimals = (m[2].split('.')[1] || '').length;
    const comma = m[2].includes(',');
    big.dataset.target = target;
    big.dataset.prefix = m[1] || '';
    big.dataset.suffix = m[3] || '';
    big.dataset.commas = comma ? '1' : '0';
    big.dataset.decimals = decimals;
    big.dataset.tagHtml = tagHTML;
    big.innerHTML = `<span class="count">${fmt(0, comma, decimals)}</span>${tagHTML ? '<span>'+tagHTML+'</span>' : ''}`;
  });
  function animate(big) {
    const target = parseFloat(big.dataset.target);
    const prefix = big.dataset.prefix || '';
    const suffix = big.dataset.suffix || '';
    const comma = big.dataset.commas === '1';
    const decimals = parseInt(big.dataset.decimals || '0', 10);
    const tagHTML = big.dataset.tagHtml || '';
    const duration = 2240;
    const start = performance.now();
    const easeOut = t => 1 - Math.pow(1 - t, 3);
    function tick(now) {
      const t = Math.min(1, (now - start) / duration);
      const v = target * easeOut(t);
      big.innerHTML = `<span class="count" style="transform:translateY(0); opacity:1;">${prefix}${fmt(v, comma, decimals)}${suffix}</span>${tagHTML ? '<span>'+tagHTML+'</span>' : ''}`;
      if (t < 1) requestAnimationFrame(tick);
    }
    requestAnimationFrame(tick);
  }
  const io = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const stat = entry.target;
        stat.classList.add('in-view');
        const big = stat.querySelector('.big');
        if (big && big.dataset.target) {
          const delay = parseInt(stat.dataset.delay || '0', 10);
          setTimeout(() => animate(big), delay);
        }
        io.unobserve(stat);
      }
    });
  }, { threshold: 0.4, rootMargin: '0px 0px -10% 0px' });
  document.querySelectorAll('.case-grid > div').forEach(col => {
    col.querySelectorAll('.stat').forEach((s, i) => {
      s.dataset.delay = (i * 168).toString();
      io.observe(s);
    });
  });
})();

/* Schedule a Call */
(function(){
  const wrap = document.getElementById('scheduleWrap');
  const openBtn = document.getElementById('openSchedule');
  const closeBtn = document.getElementById('closeSchedule');
  const form = document.getElementById('scForm');
  const card = document.getElementById('scheduleCard');
  const formInner = document.getElementById('scheduleForm');
  const success = document.getElementById('scSuccess');
  const successDetail = document.getElementById('successDetail');
  const budgetSel = document.getElementById('budgetSelect');
  const budgetLabel = document.getElementById('budgetLabel');
  const budgetHelp = document.getElementById('budgetHelp');

  const budgetCfg = {
    'Nifty Launch': {
      label: 'Project budget',
      help: 'One-time engagement for brand foundations.',
      options: ['Under $25k', '$25k–$50k', '$50k–$100k', '$100k+', 'Not sure yet']
    },
    'Nifty Core': {
      label: 'Monthly engagement',
      help: 'Ongoing fractional marketing partnership.',
      options: ['$3k–$6k/mo', '$6k–$10k/mo', '$10k–$15k/mo', '$15k+/mo', 'Not sure yet']
    },
    'Video': {
      label: 'Video budget',
      help: 'Per-project production budget.',
      options: ['Under $5k', '$5k–$15k', '$15k–$30k', '$30k+', 'Not sure yet']
    },
    'Other': {
      label: 'Project budget',
      help: 'Tell us a bit more about scope.',
      options: ['Under $5k', '$5k–$25k', '$25k–$100k', '$100k+', 'Not sure yet']
    }
  };

  function scrollToCard() {
    const rect = card.getBoundingClientRect();
    const y = window.pageYOffset + rect.top - (window.innerHeight - rect.height) / 2;
    window.scrollTo({ top: Math.max(0, y), behavior: 'smooth' });
  }

  function open(){
    wrap.classList.add('open');
    openBtn.style.display = 'none';
    setTimeout(scrollToCard, 350);
  }
  function close(){
    wrap.classList.remove('open');
    openBtn.style.display = '';
  }
  openBtn.addEventListener('click', open);
  closeBtn.addEventListener('click', close);

  document.querySelectorAll('a[href="#openSchedule"]').forEach(a => {
    a.addEventListener('click', (e) => {
      e.preventDefault();
      const t = a.getAttribute('data-topic');
      if (t) {
        const r = form.querySelector(`input[name="topic"][value="${t}"]`);
        if (r) { r.checked = true; r.dispatchEvent(new Event('change')); }
      }
      open();
    });
  });

  if (location.hash === '#openSchedule') setTimeout(open, 250);

  form.querySelectorAll('input[name="topic"]').forEach(r => {
    r.addEventListener('change', () => {
      const cfg = budgetCfg[r.value];
      if (!cfg) return;
      budgetLabel.textContent = cfg.label;
      budgetHelp.textContent = cfg.help;
      budgetSel.disabled = false;
      budgetSel.innerHTML = '<option value="">Select…</option>' + cfg.options.map(o => `<option>${o}</option>`).join('');
    });
  });

  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const fd = new FormData(form);
    const topic = (fd.get('topic')||'').toString().trim();
    if (!topic) {
      const grid = form.parentElement.querySelector('.topic-grid');
      grid.animate(
        [{transform:'translateX(0)'},{transform:'translateX(-6px)'},{transform:'translateX(6px)'},{transform:'translateX(0)'}],
        {duration: 280}
      );
      return;
    }
    const name = (fd.get('name')||'').toString().trim().split(' ')[0] || 'there';
    const pref = (fd.get('preferred')||'').toString().trim();
    successDetail.textContent = `Thanks, ${name}. We've got your ${topic} request${pref ? ' for ' + pref : ''}. We'll send a confirmation within a business day.`;
    formInner.style.display = 'none';
    success.style.display = 'block';
  });
})();
</script>
</body>
</html>

```

### `editorial.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Nifty Fifty Solutions — Editorial direction</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&display=swap">
<style>
  @font-face {
    font-family: 'Zalando Sans';
    src: url('fonts/ZalandoSans-VariableFont.ttf') format('truetype-variations');
    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
  }
  @font-face {
    font-family: 'Zalando Sans';
    src: url('fonts/ZalandoSans-Italic-VariableFont.ttf') format('truetype-variations');
    font-weight: 100 900;
    font-style: italic;
    font-display: swap;
  }
  :root {
    --bg: #0b0a09;          /* warm off-black */
    --bg-2: #131211;
    --bg-3: #1b1a18;
    --fg: #f2efea;          /* warm off-white */
    --muted: #8b8680;
    --muted-2: #5a5651;
    --line: #24221f;
    --accent: #3b63ff;      /* electric cobalt */
    --accent-soft: #3b63ff22;
    --paper: #f2efea;
    --paper-ink: #0b0a09;
    --container: 1240px;
  }

  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; background: var(--bg); color: var(--fg); }
  body {
    font-family: 'Zalando Sans', system-ui, -apple-system, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    text-rendering: optimizeLegibility;
    line-height: 1.5;
    overflow-x: hidden;
  }
  a { color: inherit; text-decoration: none; }
  .serif { font-family: 'Instrument Serif', 'Times New Roman', serif; font-weight: 400; letter-spacing: -0.005em; }
  .mono { font-family: ui-monospace, "SF Mono", Menlo, monospace; }

  .container { width: 100%; max-width: var(--container); margin: 0 auto; padding: 0 40px; }
  .container-wide { width: 100%; max-width: 1440px; margin: 0 auto; padding: 0 40px; }

  /* ---------- Nav ---------- */
  .nav {
    position: sticky; top: 0; z-index: 50;
    background: color-mix(in oklab, var(--bg) 88%, transparent);
    backdrop-filter: saturate(160%) blur(12px);
    -webkit-backdrop-filter: saturate(160%) blur(12px);
    border-bottom: 1px solid var(--line);
  }
  .nav-inner {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    padding: 18px 0;
    gap: 24px;
  }
  .wordmark {
    font-weight: 900; font-size: 18px; letter-spacing: 0.01em;
    display: inline-flex; align-items: center; gap: 10px;
  }
  .wordmark .dot {
    width: 9px; height: 9px; background: var(--accent); border-radius: 2px;
  }
  .nav-center {
    justify-self: center;
    display: flex; gap: 28px;
    font-size: 13px; color: #cac5bf;
  }
  .nav-center a { padding: 6px 2px; }
  .nav-right {
    justify-self: end;
    display: flex; align-items: center; gap: 18px;
    font-size: 12.5px; color: var(--muted);
  }
  .status {
    display: inline-flex; align-items: center; gap: 8px;
  }
  .status::before {
    content: ""; width: 7px; height: 7px; border-radius: 999px;
    background: #7bd47a; box-shadow: 0 0 0 3px rgba(123,212,122,0.16);
  }
  .pill {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 9px 16px; border-radius: 999px;
    background: var(--fg); color: var(--bg);
    font-size: 12px; font-weight: 600;
    letter-spacing: 0.02em;
    transition: transform .15s, background .15s;
  }
  .pill:hover { transform: translateY(-1px); }
  .pill .arrow { width: 14px; height: 14px; }
  .pill.outline { background: transparent; color: var(--fg); border: 1px solid var(--line); }
  .pill.accent { background: var(--accent); color: #fff; }

  /* ---------- Hero ---------- */
  .hero {
    padding: 80px 0 120px;
    position: relative;
  }
  .hero-grid {
    display: grid;
    grid-template-columns: 5fr 7fr;
    gap: 48px;
    align-items: end;
  }
  .hero-kicker {
    font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase;
    color: var(--muted); display: flex; align-items: center; gap: 14px;
    margin-bottom: 32px;
  }
  .hero-kicker::after {
    content: ""; flex: 1; height: 1px; background: var(--line);
  }
  .hero-big {
    font-size: clamp(56px, 10vw, 180px);
    line-height: 0.88;
    letter-spacing: -0.04em;
    font-weight: 500;
    font-family: 'Instrument Serif', serif;
  }
  .hero-big .stroke {
    color: transparent;
    -webkit-text-stroke: 1.2px var(--fg);
    font-style: italic;
  }
  .hero-big .accent { color: var(--accent); font-style: italic; }
  .hero-right h1 {
    font-size: clamp(28px, 3vw, 40px);
    font-weight: 600; line-height: 1.15; letter-spacing: -0.01em;
    margin: 0 0 22px;
    max-width: 540px;
  }
  .hero-right p {
    color: #b8b3ac; font-size: 15.5px; max-width: 460px; margin: 0 0 30px;
  }
  .hero-right .ctas { display: flex; gap: 12px; flex-wrap: wrap; }

  /* floor stats */
  .hero-floor {
    margin-top: 80px;
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 32px;
    padding-top: 28px;
    border-top: 1px solid var(--line);
  }
  .floor-cell .k {
    font-size: 10.5px; letter-spacing: 0.18em; text-transform: uppercase; color: var(--muted); margin-bottom: 10px;
  }
  .floor-cell .v {
    font-family: 'Instrument Serif', serif;
    font-size: 40px; font-weight: 400; letter-spacing: -0.02em; line-height: 1;
  }
  .floor-cell .s { color: var(--muted); font-size: 12.5px; margin-top: 6px; }

  /* ---------- Film ---------- */
  .film {
    padding: 40px 0 120px;
  }
  .film-head {
    display: flex; justify-content: space-between; align-items: baseline;
    margin-bottom: 24px;
  }
  .film-head .eyebrow { font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); }
  .film-head .meta { color: var(--muted); font-size: 12.5px; }
  .film-shell {
    width: 100%;
    aspect-ratio: 21/9;
    background:
      radial-gradient(1200px 500px at 20% 30%, rgba(59,99,255,0.22), transparent 60%),
      radial-gradient(900px 400px at 90% 80%, rgba(245,230,200,0.08), transparent 60%),
      linear-gradient(160deg, #0a0c18 0%, #111622 60%, #05070c 100%);
    border-radius: 4px;
    position: relative;
    overflow: hidden;
    border: 1px solid var(--line);
  }
  .film-shell::after {
    content: "";
    position: absolute; inset: 0;
    background-image: linear-gradient(90deg, rgba(255,255,255,0.04) 1px, transparent 1px);
    background-size: 12.5% 100%;
    opacity: 0.5;
    mix-blend-mode: overlay;
  }
  .film-play {
    position: absolute; left: 48px; bottom: 48px;
    display: flex; align-items: center; gap: 16px;
  }
  .play-circle {
    width: 62px; height: 62px; border-radius: 999px;
    background: var(--fg); color: var(--bg);
    display: flex; align-items: center; justify-content: center;
  }
  .film-play .label { font-size: 12px; letter-spacing: 0.18em; text-transform: uppercase; color: #cac5bf; }
  .film-play .label small { display: block; color: var(--muted); font-size: 11px; letter-spacing: 0.1em; margin-top: 4px; text-transform: none; }
  .film-tr {
    position: absolute; top: 24px; right: 28px;
    display: flex; gap: 14px;
    font-size: 11px; color: var(--muted); letter-spacing: 0.16em;
  }

  /* ---------- Thesis ---------- */
  .thesis {
    padding: 80px 0 60px;
    border-top: 1px solid var(--line);
  }
  .thesis-grid {
    display: grid; grid-template-columns: 3fr 9fr; gap: 48px; align-items: start;
  }
  .thesis-label {
    font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted);
  }
  .thesis-body {
    font-family: 'Instrument Serif', serif;
    font-size: clamp(28px, 3.4vw, 48px);
    line-height: 1.08;
    letter-spacing: -0.015em;
    font-weight: 400;
    max-width: 900px;
  }
  .thesis-body em { color: var(--accent); font-style: italic; }
  .thesis-body .faded { color: var(--muted); }

  /* ---------- Clients marquee ---------- */
  .clients {
    padding: 80px 0;
    border-top: 1px solid var(--line);
    border-bottom: 1px solid var(--line);
  }
  .clients-head {
    display: flex; justify-content: space-between; align-items: baseline;
    margin-bottom: 40px;
  }
  .clients-head .eyebrow { font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); }
  .clients-head .count { color: var(--muted); font-size: 12.5px; }
  .marquee { overflow: hidden; position: relative;
    mask-image: linear-gradient(90deg, transparent, #000 6%, #000 94%, transparent);
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 6%, #000 94%, transparent);
  }
  .marquee-track {
    display: flex; gap: 80px; align-items: center;
    width: max-content;
    animation: scroll-x 42s linear infinite;
    color: #cdc8c2;
  }
  .marquee:hover .marquee-track { animation-play-state: paused; }
  .logo {
    display: inline-flex; align-items: center; gap: 10px;
    height: 36px; white-space: nowrap;
    opacity: 0.85;
    font-weight: 600; font-size: 16px;
  }
  .logo.serif { font-family: 'Instrument Serif', serif; font-style: italic; font-weight: 400; font-size: 21px; }
  @keyframes scroll-x { from { transform: translateX(0); } to { transform: translateX(-50%); } }

  /* ---------- Services ---------- */
  .services {
    padding: 120px 0 40px;
  }
  .services-head {
    display: grid; grid-template-columns: 5fr 7fr; gap: 48px; align-items: end;
    margin-bottom: 60px;
  }
  .services-head h2 {
    margin: 0;
    font-family: 'Instrument Serif', serif;
    font-size: clamp(44px, 5.5vw, 84px);
    font-weight: 400; letter-spacing: -0.03em; line-height: 0.95;
  }
  .services-head h2 em { color: var(--accent); font-style: italic; }
  .services-head p {
    color: var(--muted); font-size: 15px; max-width: 420px; margin: 0;
  }

  .svc-ticker {
    position: relative;
    border-top: 1px solid var(--line);
    border-bottom: 1px solid var(--line);
    padding: 28px 0;
    overflow: hidden;
  }
  .svc-rail {
    overflow: hidden;
    mask-image: linear-gradient(90deg, transparent, #000 5%, #000 95%, transparent);
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 5%, #000 95%, transparent);
  }
  .svc-track {
    display: flex; gap: 0;
    will-change: transform;
  }
  .svc-item {
    flex: 0 0 auto;
    width: 220px;
    padding: 20px 24px;
    border-right: 1px solid var(--line);
    display: flex; align-items: center; gap: 20px;
    transition: background .2s;
    cursor: pointer;
  }
  .svc-item:hover { background: var(--bg-2); }
  .svc-sym {
    width: 52px; height: 52px; flex: 0 0 auto;
    display: flex; align-items: center; justify-content: center;
    border: 1px solid var(--line);
    border-radius: 4px;
    color: var(--fg);
  }
  .svc-item:hover .svc-sym { color: var(--accent); border-color: var(--accent-soft); }
  .svc-num {
    font-family: 'Instrument Serif', serif;
    font-size: 11px; color: var(--muted); letter-spacing: 0.1em;
    margin-bottom: 4px;
  }
  .svc-name { font-weight: 500; font-size: 15px; }

  .svc-ctrl {
    display: flex; justify-content: space-between; align-items: center;
    margin-top: 24px;
    color: var(--muted); font-size: 11px; letter-spacing: 0.16em; text-transform: uppercase;
  }
  .svc-ctrl .btns { display: flex; gap: 10px; }
  .ibtn {
    width: 38px; height: 38px; border-radius: 999px;
    border: 1px solid var(--line); background: transparent; color: var(--fg);
    display: inline-flex; align-items: center; justify-content: center;
  }
  .ibtn:hover { background: var(--bg-2); }

  /* ---------- Proven path ---------- */
  .path { padding: 140px 0 60px; }
  .path-grid { display: grid; grid-template-columns: 4fr 8fr; gap: 48px; align-items: start; }
  .path-title {
    font-family: 'Instrument Serif', serif;
    font-size: clamp(44px, 5.2vw, 76px);
    font-weight: 400; letter-spacing: -0.025em; line-height: 0.95;
    margin: 0;
  }
  .path-title em { color: var(--accent); font-style: italic; }

  .steps { display: flex; flex-direction: column; gap: 0; }
  .step {
    display: grid;
    grid-template-columns: 64px 90px 1fr auto;
    gap: 24px;
    align-items: start;
    padding: 40px 0;
    border-top: 1px solid var(--line);
  }
  .step:last-child { border-bottom: 1px solid var(--line); }
  .step-num {
    font-family: 'Instrument Serif', serif;
    font-size: 32px; color: var(--muted);
  }
  .step-glyph {
    width: 80px; height: 80px;
    display: flex; align-items: center; justify-content: center;
    border: 1px solid var(--line); border-radius: 4px;
  }
  .step-body h3 {
    font-size: 22px; font-weight: 600; margin: 0 0 6px; letter-spacing: -0.005em;
  }
  .step-body .tag {
    font-size: 11px; letter-spacing: 0.18em; text-transform: uppercase; color: var(--accent);
    margin-bottom: 12px;
  }
  .step-body p { color: #b8b3ac; font-size: 14.5px; margin: 0; max-width: 560px; }
  .step-link {
    align-self: center;
    display: inline-flex; align-items: center; gap: 8px;
    color: var(--fg); font-size: 12px; letter-spacing: 0.16em; text-transform: uppercase;
    padding-top: 6px;
  }
  .step-link:hover { color: var(--accent); }

  /* ---------- Case features ---------- */
  .cases { padding: 140px 0 80px; border-top: 1px solid var(--line); }
  .cases-head {
    display: flex; justify-content: space-between; align-items: baseline;
    margin-bottom: 56px;
  }
  .cases-head .eyebrow { font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); }
  .cases-head h2 {
    margin: 12px 0 0;
    font-family: 'Instrument Serif', serif;
    font-size: clamp(36px, 4.2vw, 60px);
    letter-spacing: -0.02em;
    font-weight: 400;
  }

  .case-feature {
    display: grid; grid-template-columns: 5fr 7fr; gap: 64px;
    padding: 60px 0;
    border-top: 1px solid var(--line);
    align-items: start;
  }
  .case-feature:last-of-type { border-bottom: 1px solid var(--line); }
  .case-side .brand {
    font-size: 11px; letter-spacing: 0.2em; text-transform: uppercase; color: var(--muted);
    margin-bottom: 12px;
  }
  .case-side h3 {
    margin: 0 0 16px;
    font-family: 'Instrument Serif', serif;
    font-size: 42px; letter-spacing: -0.02em; line-height: 1.02; font-weight: 400;
  }
  .case-side p { color: #b8b3ac; font-size: 14.5px; max-width: 380px; }
  .case-side .chips { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 18px; }
  .chip {
    font-size: 11px; letter-spacing: 0.04em;
    padding: 6px 10px; border: 1px solid var(--line); border-radius: 999px;
    color: #cdc8c2;
  }

  .case-stats {
    display: grid; grid-template-columns: 1fr 1fr; gap: 1px;
    background: var(--line);
    border: 1px solid var(--line);
  }
  .cs-cell {
    background: var(--bg);
    padding: 28px 24px;
    position: relative;
    min-height: 140px;
  }
  .cs-cell .k {
    font-size: 10.5px; letter-spacing: 0.2em; text-transform: uppercase; color: var(--muted);
    margin-bottom: 14px;
  }
  .cs-cell .v {
    font-family: 'Instrument Serif', serif;
    font-size: 52px; line-height: 0.95; letter-spacing: -0.02em; font-weight: 400;
  }
  .cs-cell .s { color: var(--muted); font-size: 12.5px; margin-top: 8px; }
  .cs-cell.hero .v { font-size: 68px; }
  .cs-cell.hero { background: var(--bg-2); }
  .cs-cell .ph-chip {
    position: absolute; top: 16px; right: 16px;
    font-size: 9.5px; letter-spacing: 0.12em; padding: 3px 8px;
    border: 1px dashed #444; border-radius: 999px; color: var(--muted); text-transform: uppercase;
  }

  /* ---------- Testimonial band ---------- */
  .quote {
    padding: 140px 0;
    border-top: 1px solid var(--line);
    border-bottom: 1px solid var(--line);
    background:
      radial-gradient(900px 400px at 20% 30%, rgba(59,99,255,0.06), transparent 70%);
  }
  .quote-grid { display: grid; grid-template-columns: 3fr 9fr; gap: 48px; align-items: start; }
  .quote-label { font-size: 11px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); }
  .quote-body {
    font-family: 'Instrument Serif', serif;
    font-size: clamp(28px, 3.2vw, 44px);
    line-height: 1.15; letter-spacing: -0.015em; font-weight: 400;
    margin: 0;
  }
  .quote-body .mark { color: var(--accent); }
  .quote-foot {
    margin-top: 32px; display: flex; gap: 14px; align-items: center;
  }
  .q-avatar {
    width: 40px; height: 40px; border-radius: 999px;
    background: radial-gradient(circle at 35% 30%, #7fb8dd, #1a4a66);
  }
  .q-meta .n { font-size: 14px; font-weight: 600; }
  .q-meta .r { color: var(--muted); font-size: 12.5px; }

  /* ---------- Case study films carousel ---------- */
  .films { padding: 120px 0 60px; }
  .films-head {
    display: flex; justify-content: space-between; align-items: end; margin-bottom: 40px;
  }
  .films-head h2 {
    margin: 0;
    font-family: 'Instrument Serif', serif;
    font-size: clamp(36px, 4vw, 58px); letter-spacing: -0.02em; font-weight: 400;
  }
  .films-head .btns { display: flex; gap: 10px; }
  .films-rail {
    display: flex; gap: 20px;
    overflow: hidden;
  }
  .film-card {
    flex: 0 0 auto; width: 520px;
    transition: transform .5s cubic-bezier(.22,.61,.36,1);
  }
  .film-card .media {
    width: 100%; aspect-ratio: 16/10; border-radius: 2px;
    background: #0a0a0a; position: relative; overflow: hidden;
  }
  .film-card .meta { padding: 18px 2px 0; }
  .film-card .tag { font-size: 10.5px; letter-spacing: 0.16em; text-transform: uppercase; color: var(--accent); }
  .film-card .ti { font-weight: 600; font-size: 18px; margin-top: 8px; }
  .film-card .su { color: var(--muted); font-size: 13.5px; margin-top: 4px; }

  /* ---------- Final CTA ---------- */
  .final { padding: 160px 0 140px; border-top: 1px solid var(--line); position: relative; overflow: hidden; }
  .final::before {
    content: ""; position: absolute; inset: 0;
    background:
      radial-gradient(900px 500px at 80% 30%, rgba(59,99,255,0.1), transparent 60%),
      radial-gradient(600px 400px at 10% 90%, rgba(59,99,255,0.06), transparent 60%);
    pointer-events: none;
  }
  .final h2 {
    font-family: 'Instrument Serif', serif;
    font-size: clamp(56px, 8vw, 140px);
    line-height: 0.92; letter-spacing: -0.035em; font-weight: 400;
    margin: 0 0 40px;
    max-width: 1100px;
  }
  .final h2 em { color: var(--accent); font-style: italic; }
  .final h2 .stroke { color: transparent; -webkit-text-stroke: 1.2px var(--fg); font-style: italic; }
  .final-row { display: flex; align-items: center; gap: 32px; flex-wrap: wrap; }
  .final-note { color: var(--muted); max-width: 460px; font-size: 14px; }

  /* ---------- Credentials ---------- */
  .creds {
    padding: 60px 0 100px;
    display: flex; gap: 56px; justify-content: center;
    color: #cdc8c2;
  }
  .cred { display: flex; align-items: center; gap: 12px; font-size: 12.5px; }
  .cred .mark { width: 42px; height: 42px; border: 1px solid var(--line); border-radius: 4px;
    display: flex; align-items: center; justify-content: center; color: #ddd;
    font-size: 9px; text-align: center; line-height: 1; padding: 4px; letter-spacing: 0.06em;
  }

  /* ---------- Footer ---------- */
  footer { border-top: 1px solid var(--line); padding: 80px 0 40px; }
  .foot-top {
    display: grid; grid-template-columns: 6fr 2fr 2fr 2fr; gap: 48px;
    padding-bottom: 60px; border-bottom: 1px solid var(--line);
  }
  .foot-lock {
    font-family: 'Instrument Serif', serif;
    font-size: clamp(64px, 10vw, 160px);
    line-height: 0.85; letter-spacing: -0.035em;
    font-weight: 400;
  }
  .foot-lock .stroke { color: transparent; -webkit-text-stroke: 1px var(--fg); font-style: italic; }
  .foot h5 { margin: 0 0 18px; font-size: 11px; letter-spacing: 0.18em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
  .foot ul { list-style: none; padding: 0; margin: 0; }
  .foot li { font-size: 13.5px; color: #cdc8c2; margin-bottom: 10px; }
  .foot-bottom {
    padding-top: 28px;
    display: flex; justify-content: space-between; align-items: center;
    color: var(--muted); font-size: 12px;
    flex-wrap: wrap; gap: 12px;
  }

  /* ---------- Responsive ---------- */
  @media (max-width: 980px) {
    .hero-grid, .thesis-grid, .services-head, .path-grid, .case-feature, .quote-grid { grid-template-columns: 1fr; gap: 24px; }
    .hero-floor { grid-template-columns: 1fr 1fr; gap: 22px; }
    .foot-top { grid-template-columns: 1fr 1fr; }
    .case-stats { grid-template-columns: 1fr; }
    .film-card { width: 78vw; }
    .step { grid-template-columns: 40px 60px 1fr; }
    .step-link { grid-column: 3 / 4; justify-self: start; }
  }
</style>
</head>
<body>

<!-- ============ NAV ============ -->
<header class="nav">
  <div class="container-wide nav-inner" data-screen-label="00 Nav">
    <div class="wordmark"><span class="dot"></span>NIFTYFIFTY</div>
    <nav class="nav-center">
      <a href="#">Approach</a>
      <a href="#">Disciplines</a>
      <a href="#">Work</a>
      <a href="#">Writing</a>
    </nav>
    <div class="nav-right">
      <span class="status">Taking Q3 engagements</span>
      <a href="#" class="pill">Start a project
        <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
      </a>
    </div>
  </div>
</header>

<!-- ============ HERO ============ -->
<section class="container-wide hero" data-screen-label="01 Hero">
  <div class="hero-kicker"><span>Marketing Systems · Dallas / NY</span><span class="mono">Est. 2017 — Nifty Fifty Solutions</span></div>

  <div class="hero-grid">
    <div class="hero-big">
      <div>We</div>
      <div><span class="accent">multiply</span></div>
      <div>your <span class="stroke">marketing.</span></div>
    </div>
    <div class="hero-right">
      <h1>A fractional marketing department for growth-stage brands that refuse to plateau.</h1>
      <p>We build the strategy, identity, and engine — then we run it alongside your team so you never have to choose between consistency and scale.</p>
      <div class="ctas">
        <a href="#" class="pill">Partner with us
          <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
        </a>
        <a href="#" class="pill outline">Watch brand film
          <svg class="arrow" viewBox="0 0 24 24" fill="none"><path d="M8 5l12 7-12 7V5z" fill="currentColor"/></svg>
        </a>
      </div>
    </div>
  </div>

  <div class="hero-floor">
    <div class="floor-cell">
      <div class="k">Since</div>
      <div class="v">2017</div>
      <div class="s">Nine years building growth engines.</div>
    </div>
    <div class="floor-cell">
      <div class="k">Disciplines</div>
      <div class="v">12</div>
      <div class="s">Strategy through execution, in-house.</div>
    </div>
    <div class="floor-cell">
      <div class="k">Markets</div>
      <div class="v">Dallas<span style="font-family:'Zalando Sans'; font-size:18px; color:var(--muted); letter-spacing:0; padding:0 10px;">to</span>NY</div>
      <div class="s">Regional presence, national reach.</div>
    </div>
    <div class="floor-cell">
      <div class="k">Model</div>
      <div class="v">Fractional</div>
      <div class="s">Department-level depth without the overhead.</div>
    </div>
  </div>
</section>

<!-- ============ BRAND FILM ============ -->
<section class="container-wide film" data-screen-label="02 Brand Film">
  <div class="film-head">
    <span class="eyebrow">Brand Film — 2026</span>
    <span class="meta">01:48 · directed in-house</span>
  </div>
  <div class="film-shell">
    <div class="film-tr mono"><span>◉ REC</span><span>01:48</span><span>NF-BF-26</span></div>
    <div class="film-play">
      <div class="play-circle">
        <svg width="22" height="22" viewBox="0 0 24 24"><path d="M8 5l12 7-12 7V5z" fill="currentColor"/></svg>
      </div>
      <div class="label">Play the film<br/><small>The story of what we build and why.</small></div>
    </div>
  </div>
</section>

<!-- ============ THESIS ============ -->
<section class="container-wide thesis" data-screen-label="03 Thesis">
  <div class="thesis-grid">
    <div class="thesis-label">— Thesis</div>
    <p class="thesis-body">Marketing shouldn't get <em>messy</em> as your business grows. <span class="faded">Growth-stage teams get trapped between stretching their in-house staff to the limit or outsourcing control — and end up buried in execution instead of scaling the business.</span></p>
  </div>
</section>

<!-- ============ CLIENTS ============ -->
<section class="clients" data-screen-label="04 Clients">
  <div class="container-wide clients-head">
    <span class="eyebrow">— In good company</span>
    <span class="count mono">28 active partners · growing</span>
  </div>
  <div class="marquee">
    <div class="marquee-track" id="logoTrack"></div>
  </div>
</section>

<!-- ============ SERVICES ============ -->
<section class="services" data-screen-label="05 Disciplines">
  <div class="container-wide services-head">
    <h2>Twelve disciplines,<br/>one <em>marketing engine.</em></h2>
    <p>Every discipline is staffed in-house and integrated into a single strategy. No vendor relay race — just one team, one plan, one P&L to answer to.</p>
  </div>
  <div class="svc-ticker">
    <div class="svc-rail" id="svcRail">
      <div class="svc-track" id="svcTrack"></div>
    </div>
  </div>
  <div class="container-wide svc-ctrl">
    <span>↺ Auto-scrolling · hover to pause</span>
    <div class="btns">
      <button class="ibtn" id="svcPrev" aria-label="Previous"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 6l-6 6 6 6"/></svg></button>
      <button class="ibtn" id="svcNext" aria-label="Next"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg></button>
    </div>
  </div>
</section>

<!-- ============ PATH ============ -->
<section class="container-wide path" data-screen-label="06 Path">
  <div class="path-grid">
    <div>
      <div class="thesis-label" style="margin-bottom:20px;">— A proven path</div>
      <h2 class="path-title">From brand foundation to <em>scalable growth.</em></h2>
    </div>
    <div class="steps">
      <div class="step">
        <div class="step-num">01</div>
        <div class="step-glyph">
          <svg width="38" height="38" viewBox="0 0 40 40" fill="none"><path d="M6 34 L20 8 L34 34" stroke="currentColor" stroke-width="2"/><path d="M12 24 L28 24" stroke="currentColor" stroke-width="2" opacity="0.55"/></svg>
        </div>
        <div class="step-body">
          <div class="tag">Nifty Launch</div>
          <h3>Build your brand's marketing engine.</h3>
          <p>We align strategy, messaging, visual identity, video, and website into a cohesive brand platform designed for credibility, clarity, and conversion.</p>
        </div>
        <a href="#" class="step-link">Talk Launch →</a>
      </div>
      <div class="step">
        <div class="step-num">02</div>
        <div class="step-glyph">
          <svg width="38" height="38" viewBox="0 0 40 40" fill="none"><path d="M32 12 A12 12 0 1 0 32 28" stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="square"/><circle cx="20" cy="20" r="3" fill="currentColor"/></svg>
        </div>
        <div class="step-body">
          <div class="tag">Nifty Core</div>
          <h3>Run your brand's marketing engine.</h3>
          <p>We operate as your fractional marketing department — ongoing strategy, multichannel execution, and reporting so your engine runs without constant oversight.</p>
        </div>
        <a href="#" class="step-link">Talk Core →</a>
      </div>
    </div>
  </div>
</section>

<!-- ============ CASE FEATURES ============ -->
<section class="container-wide cases" data-screen-label="07 Case Features">
  <div class="cases-head">
    <div>
      <div class="thesis-label" style="color:var(--muted);">— Selected outcomes</div>
      <h2>Numbers earned in partnership.</h2>
    </div>
    <a href="#" class="pill outline">All case studies
      <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </div>

  <!-- Aplin Homes -->
  <article class="case-feature">
    <div class="case-side">
      <div class="brand">Client · Aplin Homes</div>
      <h3>Zero to a scroll-stopping social presence in six weeks.</h3>
      <p>Social started from scratch on TikTok in November 2025 — we built the content system, channel mix, and creator pipeline that powered the first four months.</p>
      <div class="chips">
        <span class="chip">Social</span><span class="chip">Content</span><span class="chip">Strategy</span>
      </div>
    </div>
    <div class="case-stats">
      <div class="cs-cell hero">
        <div class="k">TikTok · Followers</div>
        <div class="v">1,000+</div>
        <div class="s">from zero in six weeks</div>
      </div>
      <div class="cs-cell">
        <div class="k">TikTok · Views</div>
        <div class="v">230K+</div>
        <div class="s">total media views</div>
      </div>
      <div class="cs-cell">
        <div class="k">Facebook · Organic</div>
        <div class="v">124K+</div>
        <div class="s">organic media views</div>
      </div>
      <div class="cs-cell">
        <div class="k">Instagram · Reach</div>
        <div class="v">38K+</div>
        <div class="s">total content reach</div>
      </div>
    </div>
  </article>

  <!-- Texas Outdoor Oasis -->
  <article class="case-feature">
    <div class="case-side">
      <div class="brand">Client · Texas Outdoor Oasis</div>
      <h3>PPC and organic social, compounding together.</h3>
      <p>Paid and organic running on one integrated calendar — the result is compounding reach while paid spend scales on the same creative foundation.</p>
      <div class="chips">
        <span class="chip">Paid Media</span><span class="chip">Social</span><span class="chip">Creative</span>
      </div>
    </div>
    <div class="case-stats">
      <div class="cs-cell hero">
        <div class="ph-chip">Placeholder</div>
        <div class="k">Meta · ROAS</div>
        <div class="v">31.6×</div>
        <div class="s">Q3 2026 · $1.3M in revenue</div>
      </div>
      <div class="cs-cell">
        <div class="k">Facebook · Organic</div>
        <div class="v">222K+</div>
        <div class="s">organic views, first four months</div>
      </div>
      <div class="cs-cell">
        <div class="k">Instagram · Reach</div>
        <div class="v">334K+</div>
        <div class="s">total reach, first four months</div>
      </div>
      <div class="cs-cell">
        <div class="k">Facebook · Growth</div>
        <div class="v">+23%</div>
        <div class="s">follower growth, first four months</div>
      </div>
    </div>
  </article>
</section>

<!-- ============ TESTIMONIAL ============ -->
<section class="quote" data-screen-label="08 Testimonial">
  <div class="container-wide quote-grid">
    <div class="quote-label">— In their words</div>
    <div>
      <p class="quote-body"><span class="mark">"</span>I was completely taken by the exceptional naming power and attention to detail from this service. I wanted to find a way to get attention for my creatures of great wonder and beauty in this world's great garden, and Namedly delivered.<span class="mark">"</span></p>
      <div class="quote-foot">
        <div class="q-avatar"></div>
        <div class="q-meta">
          <div class="n">Wanda Wingleton</div>
          <div class="r">Lepidopterist · Butterflai <span class="mono" style="color:var(--muted-2); font-size:11px; margin-left:8px;">placeholder</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ CASE STUDY FILMS ============ -->
<section class="container-wide films" data-screen-label="09 Case Films">
  <div class="films-head">
    <h2>Campaigns on film.</h2>
    <div class="btns">
      <button class="ibtn" id="csPrev" aria-label="Previous"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 6l-6 6 6 6"/></svg></button>
      <button class="ibtn" id="csNext" aria-label="Next"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg></button>
    </div>
  </div>
  <div class="films-rail" id="filmsRail"></div>
</section>

<!-- ============ FINAL CTA ============ -->
<section class="container-wide final" data-screen-label="10 Final CTA">
  <h2>Marketing that <span class="stroke">grows</span><br/>with your <em>business.</em></h2>
  <div class="final-row">
    <a href="#" class="pill accent">Start the conversation
      <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
    <p class="final-note">A short conversation is all it takes for your next phase of growth. We'll respond in a business day.</p>
  </div>
</section>

<!-- ============ CREDS ============ -->
<section class="container-wide creds" data-screen-label="11 Credentials">
  <div class="cred"><div class="mark">BRONZE<br/>TELLY</div><span>48th Annual Telly Award Winner</span></div>
  <div class="cred"><div class="mark" style="font-weight:700; font-size:18px;">G</div><span>Google Certified Partner</span></div>
  <div class="cred"><div class="mark">SEM<br/>RUSH</div><span>SEMrush Certified Agency</span></div>
</section>

<!-- ============ FOOTER ============ -->
<footer data-screen-label="12 Footer">
  <div class="container-wide foot-top foot">
    <div class="foot-lock">NIFTY<br/><span class="stroke">FIFTY.</span></div>
    <div>
      <h5>About</h5>
      <ul>
        <li><a href="#">Nifty Core</a></li>
        <li><a href="#">Nifty Launch</a></li>
        <li><a href="#">Disciplines</a></li>
        <li><a href="#">Team</a></li>
      </ul>
    </div>
    <div>
      <h5>Work</h5>
      <ul>
        <li><a href="#">Case Studies</a></li>
        <li><a href="#">Portfolio</a></li>
        <li><a href="#">Writing</a></li>
      </ul>
    </div>
    <div>
      <h5>Contact</h5>
      <ul>
        <li><a href="#">hello@niftyfifty.co</a></li>
        <li><a href="#">Dallas · NY</a></li>
        <li><a href="#">Support</a></li>
        <li><a href="#">Legal</a></li>
      </ul>
    </div>
  </div>
  <div class="container-wide foot-bottom">
    <span>© 2026 Nifty Fifty Solutions</span>
    <span class="mono">— taking Q3 engagements ↓</span>
  </div>
</footer>

<script>
/* ---------- Logo marquee ---------- */
const logos = [
  { kind: 'atletico' }, { kind: 'clear' }, { kind: 'dallas-news' }, { kind: 'core' },
  { kind: 'inspire' }, { kind: 'butterflai' }, { kind: 'aplin' }, { kind: 'texas' },
  { kind: 'atletico' }, { kind: 'clear' }, { kind: 'dallas-news' }, { kind: 'core' },
];

function logoHTML(kind) {
  switch(kind){
    case 'atletico':
      return `<div class="logo" style="font-family:'Instrument Serif',serif; font-style:italic; letter-spacing:0.02em; font-size:19px;">Atlético Dallas</div>`;
    case 'clear':
      return `<div class="logo"><svg width="26" height="20" viewBox="0 0 30 24" fill="none"><path d="M2 14 Q8 4 16 8 Q24 12 28 6" stroke="currentColor" stroke-width="1.6" fill="none"/><path d="M2 18 Q10 10 20 14 Q26 16 28 12" stroke="currentColor" stroke-width="1.6" fill="none"/></svg><span><span style="font-style:italic; font-weight:700;">Clear</span>Technologies</span></div>`;
    case 'dallas-news':
      return `<div class="logo serif">The Dallas Morning News</div>`;
    case 'core':
      return `<div class="logo"><svg width="22" height="22" viewBox="0 0 26 26" fill="none"><polygon points="13,1 24,7 24,19 13,25 2,19 2,7" stroke="currentColor" stroke-width="1.6" fill="none"/><path d="M13 7 V13 H18" stroke="currentColor" stroke-width="1.6"/></svg><span>CORE SCIENTIFIC</span></div>`;
    case 'inspire':
      return `<div class="logo" style="font-style:italic; letter-spacing:0.04em;">Inspire Children's</div>`;
    case 'butterflai':
      return `<div class="logo serif">Butterflai</div>`;
    case 'aplin':
      return `<div class="logo"><svg width="20" height="18" viewBox="0 0 24 22" fill="none"><path d="M3 20 L12 3 L21 20 M7 15 H17" stroke="currentColor" stroke-width="1.6"/></svg><span>APLIN HOMES</span></div>`;
    case 'texas':
      return `<div class="logo"><svg width="18" height="18" viewBox="0 0 22 22" fill="none"><path d="M11 2 L12.6 8 L19 8 L13.7 11.5 L15.5 17.5 L11 13.8 L6.5 17.5 L8.3 11.5 L3 8 L9.4 8 Z" fill="currentColor"/></svg><span>TEXAS OUTDOOR OASIS</span></div>`;
  }
  return '';
}
(function(){
  const track = document.getElementById('logoTrack');
  const group = logos.map(l => logoHTML(l.kind)).join('');
  track.innerHTML = group + group;
})();

/* ---------- Services ticker ---------- */
const services = [
  { n: 'Strategy', s: 'tri' },
  { n: 'Graphic Design', s: 'circle' },
  { n: 'Social Media', s: 'squares' },
  { n: 'Photography', s: 'aperture' },
  { n: 'Video Production', s: 'chevron' },
  { n: 'Branding', s: 'diamond' },
  { n: 'SEO', s: 'grid' },
  { n: 'Web Design', s: 'arc' },
  { n: 'Paid Media', s: 'target' },
  { n: 'Content', s: 'stack' },
  { n: 'Email', s: 'envelope' },
  { n: 'Analytics', s: 'bars' },
];
function sym(kind, stroke = 'currentColor') {
  const sw = 1.8, size = 26;
  switch(kind){
    case 'tri':       return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><polygon points="14,4 24,22 4,22" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
    case 'circle':    return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><circle cx="14" cy="14" r="9" stroke="${stroke}" stroke-width="${sw}"/><circle cx="14" cy="14" r="3" fill="${stroke}"/></svg>`;
    case 'squares':   return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><rect x="4" y="4" width="8" height="8" stroke="${stroke}" stroke-width="${sw}"/><rect x="16" y="4" width="8" height="8" stroke="${stroke}" stroke-width="${sw}"/><rect x="4" y="16" width="8" height="8" stroke="${stroke}" stroke-width="${sw}"/><rect x="16" y="16" width="8" height="8" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
    case 'aperture':  return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><circle cx="14" cy="14" r="9" stroke="${stroke}" stroke-width="${sw}"/><path d="M14 5 L19 14 M14 23 L9 14 M5 14 L14 9 M23 14 L14 19" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
    case 'chevron':   return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><polygon points="8,6 22,14 8,22" stroke="${stroke}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'diamond':   return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><polygon points="14,3 25,14 14,25 3,14" stroke="${stroke}" stroke-width="${sw}"/><polygon points="14,9 19,14 14,19 9,14" fill="${stroke}"/></svg>`;
    case 'grid':      return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><path d="M5 5H23M5 14H23M5 23H23M5 5V23M14 5V23M23 5V23" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
    case 'arc':       return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><path d="M4 22 A 14 14 0 0 1 24 22" stroke="${stroke}" stroke-width="${sw}" fill="none"/><circle cx="14" cy="22" r="2" fill="${stroke}"/></svg>`;
    case 'target':    return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><circle cx="14" cy="14" r="10" stroke="${stroke}" stroke-width="${sw}"/><circle cx="14" cy="14" r="5" stroke="${stroke}" stroke-width="${sw}"/><circle cx="14" cy="14" r="1.5" fill="${stroke}"/></svg>`;
    case 'stack':     return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><rect x="5" y="6" width="18" height="4" stroke="${stroke}" stroke-width="${sw}"/><rect x="5" y="13" width="18" height="4" stroke="${stroke}" stroke-width="${sw}"/><rect x="5" y="20" width="18" height="4" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
    case 'envelope':  return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><rect x="4" y="8" width="20" height="14" stroke="${stroke}" stroke-width="${sw}"/><path d="M4 8 L14 17 L24 8" stroke="${stroke}" stroke-width="${sw}" fill="none"/></svg>`;
    case 'bars':      return `<svg width="${size}" height="${size}" viewBox="0 0 28 28" fill="none"><rect x="5" y="16" width="4" height="8" stroke="${stroke}" stroke-width="${sw}"/><rect x="12" y="10" width="4" height="14" stroke="${stroke}" stroke-width="${sw}"/><rect x="19" y="5" width="4" height="19" stroke="${stroke}" stroke-width="${sw}"/></svg>`;
  }
  return '';
}
(function(){
  const track = document.getElementById('svcTrack');
  const rail = document.getElementById('svcRail');
  const all = [...services, ...services];
  track.innerHTML = all.map((s, i) => `
    <a class="svc-item" href="#">
      <div class="svc-sym">${sym(s.s)}</div>
      <div>
        <div class="svc-num serif">${String((i % services.length) + 1).padStart(2,'0')}</div>
        <div class="svc-name">${s.n}</div>
      </div>
    </a>`).join('');

  const TILE = 220;
  const singleWidth = services.length * TILE;
  let offset = 0;
  let auto = true;

  function step(){
    if (auto) {
      offset -= 0.4;
      if (offset <= -singleWidth) offset += singleWidth;
      track.style.transform = `translateX(${offset}px)`;
    }
    requestAnimationFrame(step);
  }
  step();

  rail.addEventListener('mouseenter', () => auto = false);
  rail.addEventListener('mouseleave', () => auto = true);
  function jump(dir){
    auto = false;
    offset -= TILE * 3 * dir;
    if (offset <= -singleWidth) offset += singleWidth;
    if (offset > 0) offset -= singleWidth;
    track.style.transition = 'transform .55s cubic-bezier(.22,.61,.36,1)';
    track.style.transform = `translateX(${offset}px)`;
    setTimeout(() => { track.style.transition = ''; auto = true; }, 580);
  }
  document.getElementById('svcNext').addEventListener('click', () => jump(1));
  document.getElementById('svcPrev').addEventListener('click', () => jump(-1));
})();

/* ---------- Case study films ---------- */
const films = [
  {
    tag: 'Video Production · B2B Tech · Sports',
    ti: 'Core Scientific × Cadillac F1 Team',
    su: 'High-speed and high-powered brand partnership reveal',
    media: `<div style="position:absolute;inset:0; background:
      radial-gradient(500px 220px at 20% 30%, rgba(120,180,220,0.4), transparent 60%),
      radial-gradient(500px 220px at 75% 25%, rgba(120,180,220,0.55), transparent 60%),
      linear-gradient(180deg, #070d14 0%, #0a1624 60%, #050a12 100%);">
      <div style="position:absolute; top:12%; left:0; right:0; display:flex; justify-content:space-around;">
        ${[0,1,2,3].map(()=>`<div style="width:9px;height:9px;border-radius:999px;background:#dceeff;box-shadow:0 0 28px 10px rgba(180,220,255,0.75), 0 40px 60px rgba(120,180,220,0.35);"></div>`).join('')}
      </div>
      <svg width="80%" height="42%" viewBox="0 0 400 120" style="position:absolute;bottom:18%;left:10%;">
        <ellipse cx="200" cy="95" rx="160" ry="7" fill="rgba(120,180,220,0.22)"/>
        <path d="M60 90 Q80 60 140 60 H260 Q320 60 340 90 Z" fill="#0a1524" stroke="rgba(120,180,220,0.5)" stroke-width="1"/>
        <circle cx="130" cy="90" r="9" fill="#0a0f18" stroke="rgba(160,200,230,0.5)"/>
        <circle cx="270" cy="90" r="9" fill="#0a0f18" stroke="rgba(160,200,230,0.5)"/>
      </svg>
    </div>`
  },
  {
    tag: 'Branding · Motion · Sports',
    ti: 'Atlético Dallas — 2026 campaign',
    su: 'Seasonal brand system and motion package',
    media: `<div style="position:absolute;inset:0; background:
      radial-gradient(500px 280px at 50% 40%, rgba(180,200,220,0.22), transparent 60%),
      linear-gradient(180deg, #0e1218 0%, #161c26 50%, #090c11 100%);">
      <svg width="30%" viewBox="0 0 100 120" style="position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);"><path d="M50 5 L92 20 V62 C92 86 72 110 50 116 C28 110 8 86 8 62 V20 Z" stroke="#d8d8d8" stroke-width="2" fill="none"/></svg>
    </div>`
  },
  {
    tag: 'Brand Film · Nonprofit',
    ti: 'Inspire Children\'s Museum',
    su: 'A season of wonder in 90 seconds',
    media: `<div style="position:absolute;inset:0; background:
      radial-gradient(400px 300px at 70% 40%, rgba(230,190,150,0.35), transparent 60%),
      linear-gradient(180deg, #1a1410 0%, #261c15 50%, #0f0a07 100%);">
      <svg width="55%" viewBox="0 0 200 200" style="position:absolute;right:5%;bottom:0;"><circle cx="100" cy="80" r="46" fill="#e8c9a6" opacity="0.7"/><ellipse cx="100" cy="160" rx="55" ry="40" fill="#2a1d13"/></svg>
    </div>`
  },
  {
    tag: 'Social · Content · Strategy',
    ti: 'Aplin Homes — social launch',
    su: 'From zero to 230K views on TikTok',
    media: `<div style="position:absolute;inset:0; background:linear-gradient(135deg,#1c1c1c 0%, #2a2a2a 60%, #121212 100%);">
      <svg width="40%" viewBox="0 0 100 100" style="position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);"><path d="M20 80 L50 20 L80 80 M32 64 H68" stroke="#e0e0e0" stroke-width="3" fill="none"/></svg>
    </div>`
  },
];
(function(){
  const rail = document.getElementById('filmsRail');
  rail.innerHTML = films.map(f => `
    <div class="film-card">
      <div class="media">${f.media}</div>
      <div class="meta">
        <div class="tag">${f.tag}</div>
        <div class="ti">${f.ti}</div>
        <div class="su">${f.su}</div>
      </div>
    </div>`).join('');

  let i = 0;
  const SLIDE = 520 + 20;
  function render(){
    rail.style.transform = `translateX(${-i * SLIDE}px)`;
    rail.style.transition = 'transform .5s cubic-bezier(.22,.61,.36,1)';
    Array.from(rail.children).forEach((c, idx) => c.style.opacity = Math.abs(idx - i) > 2 ? '0.4' : (idx === i ? '1' : '0.7'));
  }
  rail.style.display = 'flex';
  render();
  document.getElementById('csNext').addEventListener('click', () => { i = Math.min(i + 1, films.length - 1); render(); });
  document.getElementById('csPrev').addEventListener('click', () => { i = Math.max(i - 1, 0); render(); });
})();
</script>
</body>
</html>

```

### `nifty-launch.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nifty Launch — Coming Soon</title>
<link href="https://fonts.googleapis.com/css2?family=Zalando+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --card: #131313;
    --text: #f0f0f0;
    --muted: #9a9a9a;
    --accent: #E8D9C4;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { background: var(--bg); color: var(--text); font-family: "Zalando Sans", system-ui, sans-serif; min-height: 100vh; -webkit-font-smoothing: antialiased; }

  .nav {
    display: flex; align-items: center; justify-content: space-between;
    padding: 28px 48px;
    position: sticky; top: 0; background: rgba(10,10,10,0.85); backdrop-filter: blur(12px);
    z-index: 10; border-bottom: 1px solid #1a1a1a;
  }
  .brand {
    font-weight: 800; letter-spacing: -0.02em; font-size: 18px;
    color: var(--text); text-decoration: none;
  }
  .brand .dot { color: var(--accent); }
  .nav-back {
    display: inline-flex; align-items: center; gap: 8px;
    color: var(--muted); text-decoration: none;
    font-size: 13px; letter-spacing: 0.04em;
    transition: color .15s;
  }
  .nav-back:hover { color: var(--text); }

  .hero {
    max-width: 880px; margin: 0 auto;
    padding: 110px 48px 60px;
    text-align: center;
  }
  .kicker {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 11px; letter-spacing: 0.18em; text-transform: uppercase;
    color: var(--accent); font-weight: 600;
    padding: 7px 14px;
    border: 1px solid rgba(232, 217, 196, 0.3);
    border-radius: 999px;
    margin-bottom: 32px;
  }
  .kicker .pulse {
    width: 6px; height: 6px; border-radius: 999px; background: var(--accent);
    box-shadow: 0 0 0 0 rgba(232,217,196,0.6);
    animation: pulse 2.2s infinite;
  }
  @keyframes pulse {
    0% { box-shadow: 0 0 0 0 rgba(232,217,196,0.5); }
    70% { box-shadow: 0 0 0 8px rgba(232,217,196,0); }
    100% { box-shadow: 0 0 0 0 rgba(232,217,196,0); }
  }

  .hero .glyph {
    width: 64px; height: 64px;
    margin: 0 auto 32px;
    color: var(--text);
    opacity: 0.92;
  }
  .hero h1 {
    font-size: clamp(40px, 5.5vw, 68px);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.04;
    margin-bottom: 24px;
    text-wrap: balance;
  }
  .hero h1 .accent { color: var(--accent); font-style: italic; font-weight: 500; }
  .hero p.lede {
    color: var(--muted);
    font-size: clamp(15px, 1.4vw, 17px);
    line-height: 1.6;
    max-width: 600px; margin: 0 auto 40px;
    text-wrap: pretty;
  }

  .actions {
    display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;
  }
  .btn {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 26px;
    border-radius: 999px;
    font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase;
    font-weight: 600;
    text-decoration: none;
    border: 1px solid transparent;
    transition: transform .15s, background .15s, color .15s, border-color .15s;
    cursor: pointer;
  }
  .btn-light { background: var(--text); color: #000; }
  .btn-light:hover { transform: translateY(-1px); }
  .btn-ghost { background: transparent; color: var(--text); border-color: #2e2e2e; }
  .btn-ghost:hover { border-color: var(--text); background: #141414; }

  /* Sketch placeholder */
  .sketch {
    max-width: 1080px; margin: 60px auto 0;
    padding: 0 48px;
  }
  .sketch-frame {
    border: 1px dashed #2a2a2a;
    border-radius: 16px;
    padding: 28px;
    background:
      repeating-linear-gradient(45deg, transparent 0 8px, rgba(255,255,255,0.012) 8px 16px),
      #0d0d0d;
  }
  .sketch-tag {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 9.5px; letter-spacing: 0.16em; text-transform: uppercase;
    padding: 4px 10px;
    border: 1px dashed #3a3a3a;
    border-radius: 999px;
    color: #7a7a7a;
    margin-bottom: 22px;
  }
  .sketch-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }
  .sketch-block {
    background: #141414;
    border: 1px solid #1f1f1f;
    border-radius: 10px;
    padding: 22px;
    min-height: 140px;
    display: flex; flex-direction: column; justify-content: space-between;
  }
  .sketch-block .sb-label {
    font-size: 10px; letter-spacing: 0.16em; text-transform: uppercase;
    color: #6a6a6a;
  }
  .sketch-block .sb-title {
    font-size: 15px; color: #d8d8d8; font-weight: 600;
    line-height: 1.35;
  }
  .sketch-block .sb-bar {
    height: 6px; background: #1c1c1c; border-radius: 999px; overflow: hidden;
    position: relative;
  }
  .sketch-block .sb-bar::after {
    content: ""; position: absolute; left: 0; top: 0; height: 100%;
    width: var(--w, 60%);
    background: linear-gradient(90deg, var(--accent), #b09f86);
    border-radius: 999px;
  }

  .footer {
    text-align: center;
    padding: 80px 24px 60px;
    color: #5a5a5a;
    font-size: 12px;
    letter-spacing: 0.04em;
  }

  @media (max-width: 720px) {
    .nav { padding: 22px 24px; }
    .hero { padding: 70px 24px 40px; }
    .sketch { padding: 0 24px; }
    .sketch-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<nav class="nav">
  <a class="brand" href="index.html">Nifty<span class="dot">·</span></a>
  <a class="nav-back" href="index.html">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
    Back to home
  </a>
</nav>

<section class="hero" data-screen-label="01 Hero">
  <span class="kicker"><span class="pulse"></span>Page in progress</span>

  <svg class="glyph" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="square">
    <path d="M6 26 L16 6 L26 26"/>
  </svg>

  <h1>Nifty <span class="accent">Launch</span></h1>
  <p class="lede">Build your brand's marketing engine — strategy, messaging, visual identity, video, and your website, aligned into a cohesive platform designed for credibility, clarity, and conversion.</p>

  <p class="lede" style="margin-bottom: 28px; color: #6a6a6a; font-size: 13px;">
    A dedicated landing page is on the way. In the meantime, jump into a conversation and we'll walk you through the full Launch process.
  </p>

  <div class="actions">
    <a class="btn btn-light" href="index.html#openSchedule">Schedule a call</a>
    <a class="btn btn-ghost" href="index.html">Back to overview</a>
  </div>
</section>

<section class="sketch" aria-label="Page preview placeholder">
  <div class="sketch-frame">
    <span class="sketch-tag">Coming soon · page outline</span>
    <div class="sketch-grid">
      <div class="sketch-block">
        <div class="sb-label">01 · Discovery</div>
        <div class="sb-title">Strategy &amp; positioning workshops</div>
        <div class="sb-bar" style="--w: 90%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">02 · Identity</div>
        <div class="sb-title">Brand system, voice, and visual identity</div>
        <div class="sb-bar" style="--w: 75%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">03 · Story</div>
        <div class="sb-title">Brand video and core narrative assets</div>
        <div class="sb-bar" style="--w: 60%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">04 · Web</div>
        <div class="sb-title">Marketing site built for conversion</div>
        <div class="sb-bar" style="--w: 80%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">05 · Launch</div>
        <div class="sb-title">Go-to-market kit and channel readiness</div>
        <div class="sb-bar" style="--w: 55%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">06 · Handoff</div>
        <div class="sb-title">Playbook, training, and continuity plan</div>
        <div class="sb-bar" style="--w: 40%;"></div>
      </div>
    </div>
  </div>
</section>

<footer class="footer">
  © Nifty Fifty Solutions · Nifty Launch landing page placeholder
</footer>

</body>
</html>

```

### `nifty-core.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nifty Core — Coming Soon</title>
<link href="https://fonts.googleapis.com/css2?family=Zalando+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --card: #131313;
    --text: #f0f0f0;
    --muted: #9a9a9a;
    --accent: #E8D9C4;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { background: var(--bg); color: var(--text); font-family: "Zalando Sans", system-ui, sans-serif; min-height: 100vh; -webkit-font-smoothing: antialiased; }

  .nav {
    display: flex; align-items: center; justify-content: space-between;
    padding: 28px 48px;
    position: sticky; top: 0; background: rgba(10,10,10,0.85); backdrop-filter: blur(12px);
    z-index: 10; border-bottom: 1px solid #1a1a1a;
  }
  .brand {
    font-weight: 800; letter-spacing: -0.02em; font-size: 18px;
    color: var(--text); text-decoration: none;
  }
  .brand .dot { color: var(--accent); }
  .nav-back {
    display: inline-flex; align-items: center; gap: 8px;
    color: var(--muted); text-decoration: none;
    font-size: 13px; letter-spacing: 0.04em;
    transition: color .15s;
  }
  .nav-back:hover { color: var(--text); }

  .hero {
    max-width: 880px; margin: 0 auto;
    padding: 110px 48px 60px;
    text-align: center;
  }
  .kicker {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 11px; letter-spacing: 0.18em; text-transform: uppercase;
    color: var(--accent); font-weight: 600;
    padding: 7px 14px;
    border: 1px solid rgba(232, 217, 196, 0.3);
    border-radius: 999px;
    margin-bottom: 32px;
  }
  .kicker .pulse {
    width: 6px; height: 6px; border-radius: 999px; background: var(--accent);
    box-shadow: 0 0 0 0 rgba(232,217,196,0.6);
    animation: pulse 2.2s infinite;
  }
  @keyframes pulse {
    0% { box-shadow: 0 0 0 0 rgba(232,217,196,0.5); }
    70% { box-shadow: 0 0 0 8px rgba(232,217,196,0); }
    100% { box-shadow: 0 0 0 0 rgba(232,217,196,0); }
  }

  .hero .glyph {
    width: 64px; height: 64px;
    margin: 0 auto 32px;
    color: var(--text);
    opacity: 0.92;
  }
  .hero h1 {
    font-size: clamp(40px, 5.5vw, 68px);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.04;
    margin-bottom: 24px;
    text-wrap: balance;
  }
  .hero h1 .accent { color: var(--accent); font-style: italic; font-weight: 500; }
  .hero p.lede {
    color: var(--muted);
    font-size: clamp(15px, 1.4vw, 17px);
    line-height: 1.6;
    max-width: 620px; margin: 0 auto 40px;
    text-wrap: pretty;
  }

  .actions {
    display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;
  }
  .btn {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 26px;
    border-radius: 999px;
    font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase;
    font-weight: 600;
    text-decoration: none;
    border: 1px solid transparent;
    transition: transform .15s, background .15s, color .15s, border-color .15s;
    cursor: pointer;
  }
  .btn-light { background: var(--text); color: #000; }
  .btn-light:hover { transform: translateY(-1px); }
  .btn-ghost { background: transparent; color: var(--text); border-color: #2e2e2e; }
  .btn-ghost:hover { border-color: var(--text); background: #141414; }

  /* Sketch placeholder */
  .sketch {
    max-width: 1080px; margin: 60px auto 0;
    padding: 0 48px;
  }
  .sketch-frame {
    border: 1px dashed #2a2a2a;
    border-radius: 16px;
    padding: 28px;
    background:
      repeating-linear-gradient(45deg, transparent 0 8px, rgba(255,255,255,0.012) 8px 16px),
      #0d0d0d;
  }
  .sketch-tag {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 9.5px; letter-spacing: 0.16em; text-transform: uppercase;
    padding: 4px 10px;
    border: 1px dashed #3a3a3a;
    border-radius: 999px;
    color: #7a7a7a;
    margin-bottom: 22px;
  }
  .sketch-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }
  .sketch-block {
    background: #141414;
    border: 1px solid #1f1f1f;
    border-radius: 10px;
    padding: 22px;
    min-height: 140px;
    display: flex; flex-direction: column; justify-content: space-between;
  }
  .sketch-block .sb-label {
    font-size: 10px; letter-spacing: 0.16em; text-transform: uppercase;
    color: #6a6a6a;
  }
  .sketch-block .sb-title {
    font-size: 15px; color: #d8d8d8; font-weight: 600;
    line-height: 1.35;
  }
  .sketch-block .sb-bar {
    height: 6px; background: #1c1c1c; border-radius: 999px; overflow: hidden;
    position: relative;
  }
  .sketch-block .sb-bar::after {
    content: ""; position: absolute; left: 0; top: 0; height: 100%;
    width: var(--w, 60%);
    background: linear-gradient(90deg, var(--accent), #b09f86);
    border-radius: 999px;
  }

  .footer {
    text-align: center;
    padding: 80px 24px 60px;
    color: #5a5a5a;
    font-size: 12px;
    letter-spacing: 0.04em;
  }

  @media (max-width: 720px) {
    .nav { padding: 22px 24px; }
    .hero { padding: 70px 24px 40px; }
    .sketch { padding: 0 24px; }
    .sketch-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<nav class="nav">
  <a class="brand" href="index.html">Nifty<span class="dot">·</span></a>
  <a class="nav-back" href="index.html">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
    Back to home
  </a>
</nav>

<section class="hero" data-screen-label="01 Hero">
  <span class="kicker"><span class="pulse"></span>Page in progress</span>

  <svg class="glyph" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="square">
    <path d="M25 10a10 10 0 1 0 0 12"/>
  </svg>

  <h1>Nifty <span class="accent">Core</span></h1>
  <p class="lede">Run your brand's marketing engine — we operate as your fractional marketing department, partnering with you on ongoing strategy and multichannel execution so the engine runs without constant oversight.</p>

  <p class="lede" style="margin-bottom: 28px; color: #6a6a6a; font-size: 13px;">
    A dedicated landing page is on the way. In the meantime, jump into a conversation and we'll walk you through what a Core engagement looks like for your business.
  </p>

  <div class="actions">
    <a class="btn btn-light" href="index.html#openSchedule">Schedule a call</a>
    <a class="btn btn-ghost" href="index.html">Back to overview</a>
  </div>
</section>

<section class="sketch" aria-label="Page preview placeholder">
  <div class="sketch-frame">
    <span class="sketch-tag">Coming soon · page outline</span>
    <div class="sketch-grid">
      <div class="sketch-block">
        <div class="sb-label">01 · Strategy</div>
        <div class="sb-title">Quarterly planning &amp; channel roadmap</div>
        <div class="sb-bar" style="--w: 85%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">02 · Content</div>
        <div class="sb-title">Always-on social, video, and editorial</div>
        <div class="sb-bar" style="--w: 70%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">03 · Paid</div>
        <div class="sb-title">Performance media and lead generation</div>
        <div class="sb-bar" style="--w: 65%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">04 · Lifecycle</div>
        <div class="sb-title">Email, retention, and CRM nurture</div>
        <div class="sb-bar" style="--w: 55%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">05 · Analytics</div>
        <div class="sb-title">Dashboards, attribution, and reporting</div>
        <div class="sb-bar" style="--w: 75%;"></div>
      </div>
      <div class="sketch-block">
        <div class="sb-label">06 · Operating Cadence</div>
        <div class="sb-title">Weekly stand-ups and monthly reviews</div>
        <div class="sb-bar" style="--w: 50%;"></div>
      </div>
    </div>
  </div>
</section>

<footer class="footer">
  © Nifty Fifty Solutions · Nifty Core landing page placeholder
</footer>

</body>
</html>

```

### `case-studies/core-scientific-cadillac-f1.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Core Scientific x Cadillac Formula 1 Launch Video — Case Study</title>
<link href="https://fonts.googleapis.com/css2?family=Zalando+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --card: #131313;
    --text: #f0f0f0;
    --muted: #9a9a9a;
    --accent: #E8D9C4;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { background: var(--bg); color: var(--text); font-family: "Zalando Sans", system-ui, sans-serif; min-height: 100vh; -webkit-font-smoothing: antialiased; }

  .nav {
    display: flex; align-items: center; justify-content: space-between;
    padding: 28px 48px;
    position: sticky; top: 0; background: rgba(10,10,10,0.85); backdrop-filter: blur(12px);
    z-index: 10; border-bottom: 1px solid #1a1a1a;
  }
  .brand {
    font-weight: 800; letter-spacing: -0.02em; font-size: 18px;
    color: var(--text); text-decoration: none;
  }
  .brand .dot { color: var(--accent); }
  .nav-back {
    display: inline-flex; align-items: center; gap: 8px;
    color: var(--muted); text-decoration: none;
    font-size: 13px; letter-spacing: 0.04em;
    transition: color .15s;
  }
  .nav-back:hover { color: var(--text); }

  .hero {
    max-width: 1080px; margin: 0 auto;
    padding: 60px 48px 40px;
  }
  .kicker {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 11px; letter-spacing: 0.18em; text-transform: uppercase;
    color: var(--accent); font-weight: 600;
    padding: 7px 14px;
    border: 1px solid rgba(232, 217, 196, 0.3);
    border-radius: 999px;
    margin-bottom: 24px;
  }
  .hero h1 {
    font-size: clamp(36px, 5vw, 60px);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.04;
    margin-bottom: 18px;
    text-wrap: balance;
    max-width: 880px;
  }
  .hero h1 .accent { color: var(--accent); font-style: italic; font-weight: 500; }
  .hero p.lede {
    color: var(--muted);
    font-size: clamp(15px, 1.4vw, 17px);
    line-height: 1.6;
    max-width: 720px;
    text-wrap: pretty;
  }
  .hero .tags {
    margin-top: 24px;
    color: #7c7c7c;
    font-size: 11px;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }

  .hero-image {
    max-width: 1080px; margin: 0 auto;
    padding: 0 48px;
  }
  .hero-image img {
    width: 100%; height: auto;
    border-radius: 16px;
    display: block;
  }

  .body-wrap {
    max-width: 880px; margin: 0 auto;
    padding: 60px 48px;
  }
  .body-wrap p {
    color: #c4c4c4;
    font-size: 16px;
    line-height: 1.7;
    margin-bottom: 22px;
    text-wrap: pretty;
  }
  .body-wrap h2 {
    font-size: 24px;
    font-weight: 700;
    margin: 40px 0 16px;
    letter-spacing: -0.01em;
  }

  .video-embed {
    margin: 0 auto;
    max-width: 880px;
    border-radius: 14px;
    overflow: hidden;
    background: #000;
    box-shadow: 0 30px 80px rgba(0,0,0,0.5);
  }

  .placeholder-banner {
    border: 1px dashed #2a2a2a;
    border-radius: 12px;
    padding: 20px 24px;
    background:
      repeating-linear-gradient(45deg, transparent 0 8px, rgba(255,255,255,0.012) 8px 16px),
      #0d0d0d;
    color: #9a9a9a;
    font-size: 13px;
    line-height: 1.6;
    margin: 30px 0 40px;
    display: flex; gap: 14px; align-items: flex-start;
  }
  .placeholder-banner .pb-tag {
    flex-shrink: 0;
    font-size: 9.5px; letter-spacing: 0.16em; text-transform: uppercase;
    padding: 4px 10px;
    border: 1px dashed #3a3a3a;
    border-radius: 999px;
    color: #7a7a7a;
  }

  .stat-row {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 16px; margin: 30px 0;
  }
  .stat-row .s {
    background: #131313;
    border: 1px solid #1f1f1f;
    border-radius: 10px;
    padding: 22px;
  }
  .stat-row .s .b { font-size: 26px; font-weight: 800; letter-spacing: -0.02em; }
  .stat-row .s .l { color: #8a8a8a; font-size: 12.5px; margin-top: 4px; }

  .actions {
    display: flex; gap: 12px; flex-wrap: wrap;
    margin-top: 30px;
  }
  .btn {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 26px;
    border-radius: 999px;
    font-size: 12px; letter-spacing: 0.14em; text-transform: uppercase;
    font-weight: 600;
    text-decoration: none;
    border: 1px solid transparent;
    transition: transform .15s, background .15s, color .15s, border-color .15s;
    cursor: pointer;
  }
  .btn-light { background: var(--text); color: #000; }
  .btn-light:hover { transform: translateY(-1px); }
  .btn-ghost { background: transparent; color: var(--text); border-color: #2e2e2e; }
  .btn-ghost:hover { border-color: var(--text); background: #141414; }

  .footer {
    text-align: center;
    padding: 60px 24px;
    color: #5a5a5a;
    font-size: 12px;
    letter-spacing: 0.04em;
    border-top: 1px solid #1a1a1a;
  }

  @media (max-width: 720px) {
    .nav { padding: 22px 24px; }
    .hero { padding: 40px 24px 30px; }
    .hero-image { padding: 0 24px; }
    .body-wrap { padding: 40px 24px; }
    .stat-row { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<nav class="nav">
  <a class="brand" href="../index.html">Nifty<span class="dot">·</span></a>
  <a class="nav-back" href="../index.html">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
    Back to home
  </a>
</nav>

<section class="hero">
  <span class="kicker">Case Study · In Progress</span>
  <h1>Core Scientific × Cadillac <span class="accent">Formula 1</span> Launch Video</h1>
  <p class="lede">High Speed and High Powered Brand Partnership Reveal — a launch film produced for the Core Scientific × Cadillac F1 announcement.</p>
  <div class="tags">Video Production · B2B Tech · Sports</div>
</section>

<section class="hero-image">
  <img src="../Case Study Images/Core Scientific Cadillac F1/Core Scientific Cadillac F1 Case Study.jpg" alt="Core Scientific x Cadillac Formula 1 launch still">
</section>

<section class="body-wrap">
  <div class="video-embed">
    <div style="padding:56.25% 0 0 0;position:relative;">
      <iframe src="https://player.vimeo.com/video/1172177499?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;border-radius:14px;" title="Core Scientific x Cadillac F1 Launch"></iframe>
    </div>
  </div>
</section>

<section class="body-wrap">
  <div class="placeholder-banner">
    <span class="pb-tag">Page in progress</span>
    <div>
      The full case study — challenge, approach, production notes, and final results — is being written. The structure below is a placeholder so you can see how the page will read once the copy is finalized.
    </div>
  </div>

  <h2>The Brief</h2>
  <p>Core Scientific approached us to produce the launch film announcing their multi-year partnership with the Cadillac Formula 1 team. The piece needed to feel cinematic, performance-driven, and unmistakably premium — sitting comfortably alongside global motorsport branding.</p>

  <h2>Approach</h2>
  <p>We led concept development, production, and post for a hero film designed to live across broadcast, paid social, and partner channels. Storyboards and motion language were built around the visual codes of F1 — speed, precision, and engineered restraint — translated into the Core Scientific brand system.</p>

  <h2>Outcome</h2>
  <div class="stat-row">
    <div class="s"><div class="b">— views</div><div class="l">across launch channels (TBD)</div></div>
    <div class="s"><div class="b">— earned</div><div class="l">media impressions (TBD)</div></div>
    <div class="s"><div class="b">— assets</div><div class="l">produced and delivered (TBD)</div></div>
  </div>
  <p>Final metrics will be added once campaign reporting closes.</p>

  <div class="actions">
    <a class="btn btn-light" href="../index.html#openSchedule">Talk to us about your project</a>
    <a class="btn btn-ghost" href="../index.html">Back to overview</a>
  </div>
</section>

<footer class="footer">
  © Nifty Fifty Solutions · Case study placeholder
</footer>

</body>
</html>

```

---

## Recent state of work

The homepage `index.html` was accidentally overwritten with case-study page content during a prior edit and was rebuilt from scratch in the most recent turn. Verify it matches expectations before continuing.

## Suggested next steps for a fresh conversation
1. Verify `index.html` rebuild looks correct vs. the original screenshots
2. Wire remaining case-study slides to real landing pages
3. Replace remaining placeholder content (testimonial, video band)
4. Build out the Nifty Launch / Nifty Core / Core Scientific case study landing pages with real copy
