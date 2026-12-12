# DEPLOY — Coucou Bakehouse (t_5bdf57e8)

**Built 2026-12-12 · template v2 · build-only bank card (pitch seat owns the send)**

## Live
- Demo: https://coucou-bakehouse-demo.up.railway.app (9 pages, all 200)
- Railway: project `onsmalltalk-fleet-3` (c4a606c9-6c73-406b-b09c-f7b8f1bb16bd) · service `coucou-bakehouse` (4c99c6cd-c2d6-4279-9424-67551db504f8) · domain aeb58dd2-aeb9-4678-acba-6ebc5d04312b
- Final container: deployment 17458c34-f679-425d-872d-80b45749bd41 (SUCCESS)
- Git: github.com/gnaritas/coucou-bakehouse (public) · head includes gallery + sweep fixes
- Subdomain `<slug>.onsmalltalk.com`: NOT attached yet — queued for the subdom rollout (t_7ddc7b7a, LE window opens 12-18); deploys row registered for subdom_convert.py pickup. Pitch link must be the subdomain per 12-12 white-label rule — attach before any send.

## Stack
- Node http server.js (template-v2 relay clone): /healthz, /open pixel, /pixel.gif, utm CLICK log, POST /contact → Brevo HTTP API (BREVO_API_KEY set on service 2026-12-12 08:30 UTC, auto-redeploy), 303→/thanks, X-Robots-Tag noindex,nofollow on every response.
- railpack.json node provider pin (staticfile trap avoided).
- Brevo relay proven end-to-end twice: MAILSENT <202612120832.61888871907@smtp-relay.mailin.fr> and <202612120853.22461101312@smtp-relay.mailin.fr>.
- Funnel lines canonical (OPEN/CLICK/CONTACT bare console.log + JSON): probed on final container, all present.

## Pages (9)
/ · /menu · /cinnamon-rolls · /cheesecakes · /about · /contact · /privacy · /thanks · /404 — all noindex,nofollow (demo rule), identical NAP footer, skip link, 1 stylesheet, 0 external scripts, JSON-LD per page.

## Photos-first gate: SATISFIED
- shop_photos.py harvest: OK 6/10 photos, matched "coucou bakehouse", 1163 Fulton St E (receipt photos/photos_receipt.json).
- Vision-checked 4: product rack w/ handwritten placards (no business-name conflict), cinnamon rolls, STOREFRONT (blue door + 1163 + birdhouse sign), interior. All clean.
- Injected 4 (shop_photos_inject.py, deploy 3f6eb33f), re-encoded ≤115KB each (384KB total; page-weight gate <500KB PASS).
- Assets live: /assets/shop/coucou-bakehouse-{1..4}.jpg all 200.

## Acceptance
- _verify.py: PASS, 0 fail, 0 warn (re-run after every change).
- Render sweep: DOM gates PASS ×2 rounds (18 shots, 0 overflow, 0 console errors); vision sheets desktop+mobile; fixes applied (2×2 photo grid orphan, menu mobile stack, nav tightening) and re-verified clean.
- Registry: no prior pitch/no/optout/has_site rows for this slug (bank lineage 18431 no_contact → 18816 reconfirm → 22743 FLIP email 12-11).
- lane.db: deploys + services rows booked via sites_agency_state.py; export+verify 5× IDENTICAL.
- shop_tz seeded: America/Detroit (source: shop address).

## Facts base (all sourced — see card body t_5bdf57e8)
Joy Shin (self-taught, MapQuest/revuewm) · Chef Shack GR pop-up (heymichigan) · $86,229 / 833 backers Kickstarter (hoodline) · opening Nov 2026 (woodtv/hoodline/IG — card's "week of 12-07" superseded by press+IG evidence, Nov chosen) · Wed–Sat 10am–3pm or sell out (IG bio) · 1163 Fulton St E, Grand Rapids MI 49503 · case: scones/cookies/muffins/cinnamon rolls/donuts/cheesecake + coffee/matcha (revuewm) · owner email joyousshin@gmail.com (hotplate JSON-LD) · IG @coucoubakehouse 44,017 followers 12-12.

## No-site re-verify at dispatch (2026-12-12)
coucou-bakehouse.com/.net 404 RDAP; coucoubakehouse.com 200 = Namecheap parking lander (empty title, lander.parity.domains script, nc market link) — not an owner site; coucoubakehouse.net 404. Brand SERP: directories only. GBP embed hosts instagram+google only. No-site claim MAINTAINED.
