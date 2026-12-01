# Website changelog

Dated record of marketing-site work in this repo (`ptirupat/gabriella-systems`). Newest first. Commit hashes are from `git log` on `main` unless noted as an open PR.

Related: [website-updates.md](./website-updates.md) (claims policy), [homepage-hud-metrics.md](./homepage-hud-metrics.md) (HUD notes → Modal PRODUCT.md), [competitive-positioning.md](./competitive-positioning.md) (copy gate), [competitors.md](./competitors.md) (Marketing competitor tracker).

---

## 2026-11-30

### Product, Showcase, and legal copy (merged and live, PR #92, merge f63a790, December 1, 2026)

- Front knee angle on Product and Home is tagged Front-on and is estimated when the plant is clear. In the filming table, Bowler’s end is “When the plant is clear” rather than a sure Yes, and Side-on is No for that row.
- Ball speed no longer carries a plus or minus 20 percent band. The phrase “a rough estimate, not a radar reading” stays.
- The Showcase line now says the analysis works with the camera on a tripod.
- Where a card used to say a result was not estimated, it now says “Not enough to estimate.”
- Privacy section 4, Terms section 3, and the Youth data page say this pilot does not accept footage of anyone under 18. The Youth page remains a later-phase policy, with a note at the top that it does not apply to the current pilot.
- The Settings sentence on Privacy and Terms is: “You can opt in, or turn this off, anytime in Settings. Each upload can use a different choice.”
- “Gabriella Systems, Florida” is unchanged. Edited pages say last updated November 30, 2026.
- The duplicate Academies bullet about batting and bowling analysis from ordinary camera recordings is removed. The bullet that keeps a note when something cannot be estimated stays.
- Product ball tracking no longer says “A 3D path of the ball through the delivery, with no numbers on the path.” It now says “The tracked ball path drawn on the video, with no numbers on it.” No Home cards were added.
- No clips, images, DNS, or `metric-status.js` switch values were changed.

## 2026-11-24

### Branded 404, match and practice wording, terms estimates, social tags

- New `404.html` uses the current nav, footer, styles, and head pattern, with root-relative links so it still works when GitHub Pages serves it for a missing path. The heading is “Page not found”, with a short line and links to Home, Product, Showcase, and Connect. `robots` is noindex. It is not in `sitemap.xml`.
- The Product H1 (`capabilities.html`) and the same sentence in its meta, Open Graph, and Twitter descriptions now read “Batting and bowling analysis from real match and practice video, filmed from more than one viewpoint.” They said “from your nets video”.
- The home lead under “What you'll see” uses that same sentence, then still points to Product. Invites to film your own nets are unchanged: “Film the nets…”, “Bring this to your nets”, Showcase “See this in your nets”, and the upload step.
- The Connect H1 is now “Let's talk about your cricket video”. It was “Let's talk about cricket in your nets”.
- Terms now say “angle estimates”, “any estimate”, and “definitive estimates” where they said “angle measurements”, “any measurement”, and “definitive measurements”. “analysis pipeline” is now “the software that analyzes video”. The rest of the terms are unchanged.
- About, Connect, Privacy, and Terms now include a canonical URL (`https://gabriellasystems.com/<page>.html`), Open Graph title, description, url, type, and image, and Twitter card, title, description, and image. The image is `https://gabriellasystems.com/assets/cricket-vision-hero.png`, the same file the home and Product pages use. Each page’s existing meta description is the Open Graph and Twitter description. Tags that were already present stay; the missing ones are filled in.
- No clips, images, cookies, analytics, third-party scripts, DNS, CNAME, or `metric-status.js` switch values were changed.

### Showcase clips are match and practice video

- The Showcase heading on `demo.html` is now “Sample clips from real match and practice video.” It was “Sample clips from ordinary nets video.”
- One line on the Showcase hero: “The analysis works whether the camera is fixed or on the move.”
- The Product page closing heading that sends readers to those Showcase samples is now “See it on real match and practice video.” It was “See it on a nets clip.”
- Showcase meta, Open Graph, and Twitter descriptions already say “Sample cricket clips only” and do not call the clips nets video, so they are unchanged. Nav labels and “Explore the Showcase” links are unchanged. Other nets wording that is not about these clips is unchanged.
- No clips, images, or `metric-status.js` switch values were changed.

### Product hero

- The Product page hero (`capabilities.html`) no longer includes the sentence “Dedicated hardware comes later.” The hero still says the software works with the camera you have. About, Academies, and every other page keep their existing hardware wording.

### Home page lead

- The home page lead no longer includes the sentence “Dedicated hardware comes later.” The lead still says the software works with the camera you have. The home page meta, Open Graph, and Twitter descriptions did not include that sentence, so they are unchanged. Other pages are unchanged.

### Connect purpose choices

- The Connect purpose dropdown keeps two choices: **Pilot (evaluate Gabriella at my academy or club)** and **General inquiry**. Research and Advisory are removed. The hidden Research and Advisory pathway cards, and the script map that preselected those purposes, are removed. No Research-only or Advisory-only fields, validation, or thank-you copy were on the form.
- The About research section link that opened Connect with `?purpose=Research+Conversations` now opens Connect with General inquiry selected (`?purpose=General#interest-form`).
- The empty “Select a purpose” default and the contact endpoint are unchanged. No cookies or analytics were added.

## 2026-11-11

### Capabilities-led site restructure (open draft PR, unmerged)

- The marketing site is restructured around capabilities, not camera view or a batting/bowling split. Primary nav is now Capabilities, For Academies, Showcase, About, and Request a Pilot. Sports is footer only. Research content is merged into About; `research.html` redirects to `about.html#research`.
- New page `capabilities.html`: one section per Available now capability (Ball tracking, Pitch map, Shot direction, Body pose, Front knee angle, Ball speed last), a How to film table, one accuracy section, and an In development list. Home is rebuilt from the same six cards, with record / upload / review steps, one accuracy line linking to Capabilities, and the pilot CTA. The headline “Analysis that fits the view” is retired, as are the Batting intelligence and Bowling intelligence lists and the Ball / Bat / Body / Outcome grid.
- Status labels are only **Available now** and **In development**. Pitch map, shot direction, and body pose are Available now in this draft, each behind a switch in `metric-status.js` (`pitch-map`, `shot-direction`, `body-pose`). Flipping one value updates every hooked label, the Home hero count, and the Home card grid.
- `batting.html`, `bowling.html`, and `services.html` are small redirect stubs to `capabilities.html` (canonical, noindex, meta refresh, `location.replace`, and a visible link). Showcase examples are labelled by capability; the live demo embed stays and the old “live demo is being updated” line is not used. Cards use Data’s checked KAN-379 clips as-is (`ball_tracking`, `pitch_map`, `body_pose`, `front_knee_angle`). Shot direction reuses `ball_tracking`; ball speed reuses `pitch_map`. Bat–ball contact is listed under In development only (no clip, no Available now card). The In development list names Length label (for example full, good, or short) and Bounce line (off / middle / leg) in plain coach words, with no numbers. Pitch map stays behind the `pitch-map` switch, set to Available now in this draft, until ML confirms pitch length (KAN-403). The estimate sentence appears once, in the Capabilities accuracy section: *Estimated values from our pipeline, not real measurements. For demonstration only.*
- Draft PR only. This work supersedes the pill changes in PR #62. Rebase if PR #61 merges first. No merge or production deploy without the claims-review gate and Praveen’s go.

## 2026-11-10

### New batting examples, Showcase gallery, live demo hidden (open PR #48)

- Homepage and `batting.html` **Selected examples**: `assets/cricket_batting_front_on.gif` (front-on) and `assets/cricket_batting_side_on.gif` (side-on) replace `assets/cricket_batting_pitchmap_6s.gif` and `assets/cricket_batting_batspeed_4s.gif`, which are removed. The new GIFs were added unmodified. The front-on clip shows ball track, estimated shot direction, estimated pitch map, body pose, and a rough ball speed estimate with a ±20% band. The side-on clip shows batter pose only, estimated, with no numbers. It keeps its own size inside the same 16:9 card (`.clip__media--fit` in `styles.css`), centered, not cropped or stretched. The bowling example is unchanged.
- Batting metric lists: **Ball track**, **Shot direction (estimated)**, **Ball speed (rough estimate, ±20%)**, **Body pose**, **Pitch map (estimated)**. Bat speed is off the selected-example lists (the front-on example does not claim bat speed; the side-on example carries no numbers). Bat speed remains on the batting feature card as a coaching-view result. Shot direction and Pitch map drop "(coming soon)" on the homepage, `batting.html`, `academies.html`, and `sports.html`; both stay marked estimated. No pitch length in metres is published, and no numeric value is copied into HTML.
- `demo.html`: the live demo embed is hidden while it is updated. No frame and no link render. A note reads *The live demo is being updated. Check back soon.* The original embed block sits in one HTML comment for a one-change restore. A **Showcase gallery** (**More examples**) below it shows two further front-on clips, `assets/cricket_batting_showcase_1.gif` and `assets/cricket_batting_showcase_2.gif`. Public filenames do not use clip ids.
- Every sample carries: *Estimated values from our pipeline, not real measurements. For demonstration only.*
- `script.js` ball-speed tooltip now says rough estimate with a ±20% band (replaces the earlier wording).
- The 2026-11-09 copy changes below are kept.

## 2026-11-09

### Results first; do not pitch Ready / Can't measure

- Website copy only. The refreshed homepage still said “Metrics show Ready or Can’t measure with a plain reason.” That pitch, and the same pitch on `batting.html`, `bowling.html`, `services.html`, `sports.html`, `research.html`, `academies.html`, and the ball-speed tooltip in `script.js`, now describes a missing or untrusted metric as a short reason beside that result. Do not pitch Ready / Can’t measure as a feature or headline. In the product UI, Can’t measure may remain a rare inline note with a plain reason.
- No new metrics, sample numbers, or accuracy claims. Coming-soon labels and the estimated-value line on the selected-example clips are unchanged. Showcase, demo, and GIF files are unchanged. The Showcase per-metric table in [homepage-hud-metrics.md](./homepage-hud-metrics.md) is unchanged.
- `docs/PRODUCT.md` and `docs/METRICS_CATALOG.md` are not in this repo. Dated entries below stay as the record of earlier locks and are not a live website pitch.

## 2026-11-02

- Site-wide refresh: one palette, type scale, spacing scale, button set, card, clip frame, nav, and footer. Showcase page and embed are unchanged. Closing call-to-action animation no longer hides the heading or buttons. Academies no longer scrolls sideways on a phone. Clip metric strips go full width on small screens. Legal TODO boxes are hidden, legal pages sit below the nav and stay out of the nav, footer, and sitemap, with noindex. Sports is in the footer. Sports and Research are in the sitemap. Buttons say Request a Pilot or Explore the Showcase.

## 2026-11-02

- Pitch map and shot direction are marked (coming soon) where they are presented as a current product feature. The names under the example GIFs stay plain.

### Selected-example batting and bowling GIFs

- `assets/cricket_batting_pitchmap_6s.gif`, `assets/cricket_batting_batspeed_4s.gif`, and `assets/cricket_bowling_knee_5s.gif` are on the homepage, `batting.html`, and `bowling.html`. The pitch-map file was replaced with an updated GIF and added unmodified. The other two were added unmodified.
- Clip HUDs and metric lists name only what those GIFs show. Batting: **Pitch map**, **Shot direction**, **Bat speed**. Bowling: **Front knee angle**.
- **Ball speed**, **Head stability**, **Contact time**, **Run-up speed**, and **Arm angular speed** are off those lists.
- Section header **Selected examples**. The line beside the examples is: *Estimated values from our pipeline, not real measurements. For demonstration only.* The bowling page also says **More bowling analysis is coming soon.**
- The HTML name list sits under each GIF. No numeric value was added in HTML.
- Example GIFs now show a light body-pose outline.

## 2026-10-25

### Clip HUD sits below the video on phones

- At 640px and below, the Gabriella Vision panel on the homepage, `batting.html`, and `bowling.html` is a normal block under the clip: static position, the full width of the card, and a small gap. Wider layouts keep the overlay.
- Metric names, copy, and the GIF files are unchanged. No numeric values were added.

### Batting and bowling GIFs restored

- `assets/cricket_batting_15s.gif` and `assets/cricket_bowling_15s.gif` are back on the homepage dual-video section, `batting.html`, and `bowling.html`. Both were recut from cleared, face-blurred footage and added unmodified.
- Clip HUD overlays are unchanged and still show metric names only. The batting layout is unchanged. The bowling image is portrait, so it is height-capped and centered.

## 2026-10-23

### Run-up, Ball, Contact, Arm, and Front knee samples withdrawn

- None of the remaining public samples were verified. Run-up, Ball speed, Contact time, Arm angular speed, and Front knee angle now follow the Bat and Head treatment: the metric name only, with no value, no unit line, and no dash.
- Homepage cards use the name as the headline (`Run-up speed` joins `Bat speed at impact` and `Head stability`). Clip HUDs, homepage session rows, and the batting and bowling sample rows show the name with the value removed. Non-numeric labels such as **Coach-led** stay.
- Surfaces: `index.html`, `batting.html`, `bowling.html`. No new numeric claim and no coverage claim.
- GIF binaries in `assets/` were not edited. `docs/marketing/linkedin/2026-09-21/04-mon-0928-bowling-proof.mp4` still has a run-up figure burned in and was not re-encoded. The matching caption lists the name only.
- Sections below that quote the withdrawn samples describe the lock before this withdrawal. The figures themselves are removed from this log.

## 2026-10-22

### Bat and Head sample numbers withdrawn

- Public samples **Bat speed at impact 10.6 km/h** and **Head stability 45.9 cm** are withdrawn pending verified numbers. They came from a stale run that took the bat tip from the wrong mask piece. Do not republish them, including labelled "Sample".
- `index.html` and `batting.html` keep the Bat and Head cards, HUD rows, and session rows. Homepage cards use the metric name as the headline and drop the unit line. HUD and session rows show the name only, with no value. No new numeric claim.
- `assets/cricket-vision-hero.png` had no readable Bat or Head figure (OCR). One detected face region was blurred. GIF binaries in `assets/` were not edited.
- Sections below that quote 10.6 / 45.9 describe the lock before this withdrawal. The 2026-10-23 entry above also withdraws the Run-up, Ball, Contact, Arm, and Front knee samples.

## 2026-10-05

### Placement-first positioning (copy gate + About)

- [competitive-positioning.md](./competitive-positioning.md) **Our wedge** now leads with a movable camera (side-on for Bat and Head; front-on batting for planned pitch map, wagon wheel, and ball-path charts). Ready / Can't measure stays a later trust rule. Rival wedge lines and the one-line positioning match. Homepage hero locks unchanged.
- [about.html](../about.html) values and Why we exist no longer headline “Can't measure is a valid and honest result.” Placement and view-aware evidence lead; invent-nothing stays the shorter trust line.
- [competitors.md](./competitors.md) reminder, implication #1, and Gabriella-wedge lines that led with fail-loud now match. Last updated 2026-10-05.

### Greenlit homepage lead (view-aware; public scrub)

- Squash merge of website **[PR #41](https://github.com/ptirupat/gabriella-systems/pull/41)** as `8dd5eba`. Only `index.html` changed (homepage → https://gabriellasystems.com/). No other public pages needed edits.
- Greenlit home lead. Headline stays *Analysis that fits the view.* Phone apps lock to one setup behind the stumps. The camera can sit where the coach needs it, including side-on, so Bat and Head come from a view that can see them. A coaching side or front view can give real Bat and Head numbers. Ready / Can't measure stays, with a plain reason. We never invent a number the camera cannot see.
- Explicit scrub: the public site must **not** name body-worn, umpire, or empire capture. That capture is internal-only. Public copy may say a coaching side or front view gives real Bat and Head without naming the internal capture. The homepage dropped the sentence that named body-worn and umpire cameras. Other public pages already did not name those terms.
- Dashboard / hero metric lock unchanged: **Bat + Head** for batting, **Run-up** for bowling. Arm angular speed and Release stay off heroes. No competitor names. [competitive-positioning.md](./competitive-positioning.md) unchanged.

## 2026-09-28

### Competitor tracker refresh (CricVision, 3rd-Eye.TV)

- **CricVision refresh Sep 28 2026.** [competitors.md](./competitors.md) now has a named CricVision section from a public check of cricvision.ai (pricing + FAQ) and the BOSC Tech Labs case study: academy OS + AI video coaching, phone/smartphone capture, Basic **$199/mo** (3 coaches / 30 players), Pro **$399/mo** (5 coaches / 75 players). Medium academy-sales threat; low threat on the fail-loud nets wedge unless they lead with calibrated gated metrics. Gabriella line: don’t race white-label ops; own honest numbers from ordinary nets video.
- **3rd-Eye.TV** (3rd-eye.tv) added as adjacent match-day DRS / association tech. Certified-DRS framing, Sports DeepMind called out as vendor-claimed, course list prices only (Video Analyst ₹9,999 / was ₹14,999; Performance & Data Analyst ₹35,000). No academy SaaS price invented. Blog scale figures labeled as vendor claims.
- [competitive-positioning.md](./competitive-positioning.md) names both with class + wedge. Impact / homepage hero gates **unchanged**.
- Ludimos, Kabuni, and the other-peer rows kept. Docs only; no HTML/JS.

## 2026-09-21

### Competitor tracker update (Level Up, watchlist, adjacent, academy lead)

- Extend [competitors.md](./competitors.md): **Level Up Sportslytics** as a hardware+CV venue peer (multi-cam, ball track, pitch maps, wagon wheels, biomechanics; SG → India; partner-venue model); **WellPlayed** as watchlist / low threat; **Ball2Data** as adjacent match/broadcast analytics (not nets CV); **Adani Sportsline Academies** as a customer/pilot lead (not a competitor).
- [competitive-positioning.md](./competitive-positioning.md) names Level Up as a hardware+CV peer (installed multi-cam vs a camera the coach can place). Ready / Can't measure stays the trust rule, not the headline. Impact / homepage hero gates **unchanged**.
- Existing Ludimos, Kabuni, CricVision, 3rd-Eye, CrickRoo, and other-peer rows kept. No invented pricing or accuracy. Docs only; no HTML/JS.

### Public bowling label is Arm angular speed

- User-facing bowling copy that still said **Arm speed** now says **Arm angular speed**. Units stay **°/s** (sample later withdrawn). The tip key stays `arm-speed`; the field stays `peak_arm_angular_speed_deg_s`.
- Surfaces: homepage bowling clip HUD and session progress, `bowling.html` clip HUD and session stack, academy and cricket sports lists. The ⓘ string was already “Peak arm angular speed in this take (°/s).”
- Bowling homepage hero stays **Run-up speed (run-up sample later withdrawn)** only. Arm angular speed stays detail. Release height stays off hero rows.
- GIF binaries were not regenerated.

### Bowling page matches batting; pilot form docs say Connect

- `bowling.html` follows the batting section rhythm: hero, phase cards in the four-dimension product grid, Live / Conditional / Research table (fail-loud line), GIF HUD plus validation disclaimer, three coaching questions, session intelligence, and Showcase + **Request a Pilot** (`connect.html`).
- Bowling gates: Run-up **Live** when pose is trusted; arm angular speed and front-knee flexion **Live** when pose is ok; ball speed **Conditional** (quality-gated); release height **Research** and omitted — no public metre, no can't-measure slot, no “Measured when calibration supports it”.
- Session card keeps Run-up (run-up sample later withdrawn), Arm (arm sample later withdrawn), Front knee (front-knee sample later withdrawn), same-view review **Coach-led**, plus the illustrative caption. Tips stay `data-metric-tip`. Homepage heroes unchanged.
- Docs, README, and `sitemap.xml` that still named `contact.html` as the pilot form now point at `connect.html` (Connect nav).

### Restore dashboard HUD lock after rebrand overwrite

- Commit `55448f4` copied older `preview/rebrand-navy-magenta` HTML over the locked heroes and samples. This restore puts the Showcase lock back on live marketing HTML. Navy/magenta rebrand polish (Logo 8, Connect form, legal drafts, credibility copy, sport badges) stays. The rebrand overwrite is not a new product lock.
- Homepage `.hero-metric-card` tiles are only **Bat speed at impact 10.6 km/h**, **Head stability 45.9 cm**, and **Run-up speed (run-up sample later withdrawn)**. Ball (sample later withdrawn) and Arm (sample later withdrawn) are off the hero row again (they stay clip HUD / session-progress detail).
- Public samples: Bat **10.6**, Head **45.9**, Contact detail (sample later withdrawn), Run-up (run-up sample later withdrawn). Do not publish **16 / 41.4 / 817**. Δ **−11.1** stays Showcase Results detail (**Ball speed change through contact**, gallery **`batting-defense`**) — not a homepage hero.
- Batting clip HUD and session progress: Bat **10.6** + Head **45.9** + Ball (sample later withdrawn) + Contact (sample later withdrawn). Bowling public hero is Run-up only; clip/progress keep Arm (sample later withdrawn) + Front knee (sample later withdrawn) as detail. The Release height “Measured when calibration supports it” slot is omitted from `bowling.html`.
- Marketing tips are wired again with `data-metric-tip` / `.metric-info` (hover + tap sticky + keyboard). Copy is the Marketing tips table in [homepage-hud-metrics.md](./homepage-hud-metrics.md). Heroes are not left on CSS-only `i.info-btn`.
- GIF binaries were **not** regenerated. Burned overlays may still lag these HTML samples; HTML is the public numbers.

## 2026-09-17

### Per-metric trust / fail-loud (docs lock)

- Website docs no longer say overall `quality.gated === false` blanks every metric. Fail loud is **per field**. Showcase already shipped this in demo #20 (`c03cdbb` — external ML/demo tree).
- Missing `quality` or missing number → **Can't measure**. Ball-dependent fields need `quality.gated === true`. Pose-derived fields (especially bowling **Run-up** / `peak_runup_speed_kmh`) may **show** when non-null even if overall gated is false due to ball fail, when pose is trusted (`quality.stages` absent **OR** `pose.player.ok === true`). Pose stage present and not ok → **Can't measure**.
- Canonical example: Bowling — Slow Motion, Run-up (run-up sample later withdrawn) with ball `no_detection`.
- Hero *set* unchanged: batting **Bat speed at impact** + **Head stability**; **Contact time in this clip** stays detail only; Δ ball speed is Showcase Results detail **Ball speed change through contact** (not a hero). Bowling **Run-up only**; **Release omitted** until calibrated — not a Can't measure placeholder.
- Public samples lock to live tip: Bat **~10.6**, Head **~45.9**, Contact detail (sample later withdrawn), Δ **−11.1**; gallery id **`batting-defense`**. Δ **−11.1** is **not** Head Δ (the earlier “Head Δ −11.1 / pre 27.5 / post 16.4” line was a mis-attribution). This pass is docs-only — homepage HTML/GIF numbers were already on the live-tip lock and were not changed.
- **KAN-272** is mode detection (bowling Showcase as batting), not a bowling fail-loud / run-up gap.
- Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md), [website-updates.md](./website-updates.md), [competitive-positioning.md](./competitive-positioning.md), [competitors.md](./competitors.md), README / [docs/README.md](./README.md).

### Live sample re-lock to tip (Bat 10.6 / Head 45.9 / Contact (sample later withdrawn))

- Public HTML samples re-lock to live tip: **Bat speed at impact** **10.6 km/h** (was 16) + **Head stability** **45.9 cm** (was 41.4). Run-up stays (run-up sample later withdrawn).
- **Contact time in this clip** detail sample is (contact sample later withdrawn) (was 817 / earlier 400). Hero *set* unchanged: **Bat + Head + Run-up**. Contact stays clip HUD / session-progress only — never a homepage hero.
- Tip strings unchanged. GIF binaries not regenerated. Live-tip Δ **−11.1** is Showcase Results **Ball speed change through contact** (gallery **`batting-defense`**) — not shown on marketing HUD; later the same day docs corrected the Head Δ mis-attribution (see per-metric trust entry above).
- HTML: `index.html` hero tiles + batting clip HUD / session-progress; `batting.html` clip HUD and session stack. Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md), [competitive-positioning.md](./competitive-positioning.md), [website-updates.md](./website-updates.md), README.

### Coach-facing metric ⓘ tips

- Small ⓘ beside every coach-facing metric label on homepage heroes, clip HUD rows, session progress, and batting/bowling pages.
- Hover, keyboard focus, and tap toggle the same locked string (`aria-describedby` tooltip — not `title` only). Copy lock: [homepage-hud-metrics.md](./homepage-hud-metrics.md) Marketing tips.
- Open tip panels stack above neighboring HUD / session-progress rows (`z-index` + `overflow: visible` on tip hosts). Click/tap stays sticky so GSAP float cannot dismiss the panel; outside click and Escape still close. Keyboard focus opens in keyboard mode and closes on blur (Enter/Space does not reclassify the tip as pointer-sticky). Abandoned pointerdowns (release outside the ⓘ, including touch/pen implicit capture) clear the primed flag so a later Tab still closes on blur.
- Hero *set* unchanged at the time: **Bat 16** / **Head 41.4** / **Run-up (run-up sample later withdrawn)** (superseded later the same day by live-tip **10.6** / **45.9** / (run-up sample later withdrawn)). No Modal/pipeline changes.

### Showcase samples-ready status (#15 Copilot follow-up)

- After the Showcase iframe `load`s, the status card heading updates from “Samples loading” to “Sample clips available” (`aria-live`). Supporting copy notes the gallery is ready; **More samples coming soon** stays.
- Overlay lookup is optional (`?.classList` / `?.remove`) so a later iframe load cannot throw if the overlay was already removed.
- HUD lock unchanged at the time: **Bat 16** / **Head 41.4** / **Run-up (run-up sample later withdrawn)** (superseded later the same day by live-tip **10.6** / **45.9** / (run-up sample later withdrawn)).

### Competitor tracker (Marketing)

- Add [competitors.md](./competitors.md): living Marketing tracker for **Ludimos**, **Kabuni**, and a short peer table (Matcha, CricVision, Fulltrack AI, PitchVision, BatSense/SmartCricket, NV Play, Hawk-Eye). Pricing/accuracy marked uncertain where public sources disagree or are thin.
- [competitive-positioning.md](./competitive-positioning.md) links to the tracker and names Ludimos + Kabuni with one-line class + Gabriella wedge. Impact / homepage hero gates **unchanged** (batting **Bat speed at impact** + **Head stability**; Contact time detail-only; bowling Run-up only).
- Not a product contract — Modal PRODUCT.md remains source of truth. Docs only; no HTML/JS.

### Batting homepage heroes: Bat speed at impact + Head stability

- Product re-lock: batting homepage heroes are **Bat speed at impact** (`bat_speed_at_impact_kmh`, **16 km/h**) + **Head stability** (`head_stability_cm`, **41.4 cm**). Bowling hero unchanged: **Run-up speed** (`peak_runup_speed_kmh`, (run-up sample later withdrawn)).
- **Contact time in this clip** (`impact_offset_ms`, **817 ms**) moves off the homepage hero row. It stays on clip HUDs / session-progress as a same-view marker only — never early vs late.
- Fail loud: if Head is ungated or null, show **Can't measure** / **—** in that hero slot. Do **not** put Contact back on the hero row. Never invent `0` or a fake centimetre.
- No Ball / Arm as homepage heroes. GIF binaries not regenerated (HTML HUD overlays carry the Head row).
- Marketing tips: Bat = how fast the bat was moving at contact in this take (km/h). Head = how much the head moved from downswing to contact (cm); lower usually means steadier — not a technique grade. Contact (detail) = same-view marker, not early/late.
- HTML: `index.html` hero tiles + batting clip HUD / session-progress; `batting.html` clip HUD, coaching tips, and session stack. Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md), [competitive-positioning.md](./competitive-positioning.md), [website-updates.md](./website-updates.md), README.

## 2026-09-16

### Homepage status-strip contrast

- Hero `.status-item` / `.status-live` / `.status-planned` used `--muted` (`#5b6a66`) and `--green` / `--teal` icons on the dark green hero — ~1.0–1.7:1, unreadable.
- New on-dark tokens: `--text-on-dark`, `--text-on-dark-muted`, `--live-on-dark`, `--planned-on-dark`. Applied to the status strip, hero copy, and hero metric labels.
- HUD lock at the time of this pass: **Bat 16** / **Contact 817** / **Run-up (run-up sample later withdrawn)** (superseded 2026-09-17 by Bat + Head).

### Marketing-site polish (items 2–7)

- Showcase banner uses the same dark-green page-hero as other pages (navy override removed).
- Showcase empty space: explicit “samples loading” / “more samples coming soon” copy; iframe height reduced so the page does not read as a broken white void.
- About restores **Mission**, **Vision**, and **Leadership** headings, plus a short “What is Gabriella?” block.
- Logo recolored to the sports-green / gold palette; banners use a shared `--banner-*` green family.
- Copy lock: one expansion line — started with cricket; baseball and softball are next (same session-metric / fail-loud approach), labeled **roadmap**. Titles/H1s stay cricket-primary (nets, coaches, academies, session metrics). GEO blurbs state what we measure now, fail-loud, then upcoming sports.
- SEO/GEO: canonical + OG/Twitter completeness, Organization JSON-LD, `robots.txt`, `sitemap.xml`.
- Homepage HUD lock from `main` (#13): **Bat 16** / **Contact 817** / **Run-up (run-up sample later withdrawn)** (superseded 2026-09-17 by Bat + Head).

### Live samples + homepage conflict markers (hero set unchanged)

- Removed leftover Git conflict markers from `index.html` Bowling — Session Progress (`<<<<<<< HEAD` / `=======` / `>>>>>>> da73aab`).
- Resolved that card to match `bowling.html` detail/progress: **Run-up (run-up sample later withdrawn)**, **Arm speed (arm sample later withdrawn)**, **Front knee angle (front-knee sample later withdrawn)** (not Delivery stride 1.82 m).
- Restored the locked homepage *hero set* on `.hero-metric-card` tiles: batting **Bat speed at impact 16 km/h** + **Contact time in this clip 817 ms**; bowling **Run-up speed (run-up sample later withdrawn)** only. Ball (sample later withdrawn) / Arm (sample later withdrawn) are no longer homepage heroes (they stay on clip HUDs / session-progress).
- Dropped the **Release height** “Measured when calibration supports it” placeholder from the `bowling.html` metrics grid — omit Release from the public HUD until calibrated.
- Docs treat live HTML numbers as the public samples: Bat **16**, Contact **817 ms**, Run-up (run-up sample later withdrawn), plus detail-only Ball (sample later withdrawn), Arm (arm sample later withdrawn), Head **41.4 cm**, Front knee (front-knee sample later withdrawn). Do not republish ~22 / 400 ms / 21.6 / 22.4 / ~1840°/s as public samples. Hero *set* is unchanged.
- No JS logic, GIF binary, or Modal/demo changes.

### Bowling homepage HUD: Run-up only (drop Release height)

- Public bowling HUD no longer shows **Release height** — not as **Can't measure**, **can't be determined**, or **Measured when calibration supports it**, and not as a fake metre (**no 1.09 m**, **no 2.1 m**).
- Homepage bowling hero is **Run-up speed** (`peak_runup_speed_kmh`) only. Prefer an empty second slot rather than an unmeasured Release height row. Batting pair is unchanged (later the same day the public samples became **Bat 16 km/h** + **Contact 817 ms** — see the live-sample entry above; this pass still used the then-current ~22 / 400 ms figures).
- HTML: `index.html` hero tiles + bowling session-progress card; `bowling.html` metrics grid and session-progress card. Run-up sample later locked to live (run-up sample later withdrawn) (this pass still used 21.6 HTML / 22.4 GIF).
- Regenerated `assets/cricket_bowling_15s.gif` so the burned Gabriella Vision panel is Run-up only. Batting GIF unchanged.
- Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md).

### Batting homepage HUD pair (bat speed at impact)

- Homepage two-peak batting HUD is **Bat speed at impact** (`bat_speed_at_impact_kmh`) + **Contact time in this clip** (`impact_offset_ms`) from the gated net-cover-drive Showcase reseed (demo#9 / Product lock). Public samples later the same day: **16 km/h** + **817 ms** (this pass still used ~22 / 400 ms).
- Label is **Bat speed at impact** only. Never bare “bat speed.” Never “pipeline peak.” Never publish peak ~90 or the old **36 → 39 km/h** pipeline-peak sample.
- In this earlier batting-only pass, bowling HTML was still **Run-up speed** + **Release height** (no public metre). That bowling lock is **superseded later the same day** by the Run-up-only entry above — do not treat this bullet as current.
- HTML: `index.html` hero tiles + session-progress card; `batting.html` session intelligence. Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md).
- GIF binaries were unchanged in the batting-only pass (batting GIF then still burned Impact + Bat speed 39 km/h; bowling GIF may still have burned 1.09 m). Both GIFs were refreshed later the same day (batting ~22 + 400 ms on `main`; bowling Run-up-only in the lock above).

## 2026-09-15

### Credibility: release height off public heroes until calibrated

- Public **1.09 m** release height removed from homepage heroes, session-progress cards, and `bowling.html`. That figure is waist-height and not credible for overarm release. Do **not** invent a substitute (including 2.1 m). Placeholder: **Measured when calibration supports it**.
- **Front-knee flexion at plant** (was “Front knee” / “Front knee at plant”); where the angle is shown, gloss **0° ≈ fully extended**.
- Bat speed labelled **bat speed (pipeline peak)**; one Showcase-like range **36 → 39 km/h** (no conflicting mph cards).
- Keep illustrative **Run-up 21.6 km/h**, arm angular **~1840°/s**, delivery stride **1.82 m**.
- HTML: `index.html`, `bowling.html`, `batting.html`, `academies.html`. GIF binaries unchanged (may still burn an older overlay).

### Batting homepage HUD pair (contact time)

- Homepage two-peak batting HUD is **Bat speed** (`peak_bat_speed_kmh`) + **Contact time in this clip** (`impact_offset_ms`).
- Null / ungated contact time is **Can't measure** / **—**. Never early vs late / timing-the-ball language.
- **Head stability** (`head_stability_cm`) moves to batting detail/capability lists only — not a homepage hero (no Head-stability Can't measure on the homepage HUD).
- Site HUD notes point at Modal [PRODUCT.md](https://github.com/Gabriella-Systems/modal/blob/main/docs/PRODUCT.md) as the contract; this repo does not fork a second lock.
- **[PR #8](https://github.com/ptirupat/gabriella-systems/pull/8)** merged (`11c70a7`) with the contact-time pair. This credibility pass keeps that lock and removes public 1.09 m.

### Batting homepage HUD pair (superseded same day)

- Earlier same-day HTML lock was **Head stability** (`head_stability_cm`) + **Bat speed** (`peak_bat_speed_kmh`), with contact time on detail lists only. Superseded by the contact-time pair above.

### Bowling homepage HUD pair

- Homepage two-peak bowling HUD is **Run-up speed** (`peak_runup_speed_kmh` only) + **Release height** (`release_height_m`). No homepage fallback to `runup_speed_at_delivery_kmh`.
- **Ball speed** is omitted from that HUD until a gated, non-null sample — not shown as **Can't measure** / **—**.
- Locked bowling peaks that are ungated/null show **Can't measure** / **—** for that peak.
- Front knee at plant and arm angular speed move to bowling/Showcase detail callouts, not homepage hero peaks.
- Batting pair later locked to Head stability + Bat speed (same day; see above). Earlier HTML used honest Impact label **Contact time in this clip** + Bat speed.
- HTML: `index.html` hero cards and bowling session-progress card; `bowling.html` leads with run-up + release height; `batting.html` contact-time labels.
- Docs: [homepage-hud-metrics.md](./homepage-hud-metrics.md), [competitive-positioning.md](./competitive-positioning.md) Impact copy gate. GIF binaries are unchanged in this pass.

### On `main` (same day)

| Commit | Summary |
| --- | --- |
| `6afc4e7` | Update homepage GIFs with the previous locked HUD pair (batting impact/bat; bowling knee/arm). This bowling pair supersedes that HTML lock; GIFs lag until a separate asset PR. |

### Earlier HUD lock (merged)

- **[PR #2](https://github.com/ptirupat/gabriella-systems/pull/2)** merged (`509a1fc`) — HTML labels for Impact timing + Bat speed / Front knee + Arm angular. Superseded for bowling by the run-up + release-height pair above.

## 2026-09-14

### Open (historical, 2026-09-14)

- HTML HUD label lock from [PR #2](https://github.com/ptirupat/gabriella-systems/pull/2) merged; bowling homepage pair later swapped to run-up + release height (2026-09-15).
- **GIF binary updates are separate PRs.** Intended HUD overlays cannot land with HTML-only passes.
- **After GIFs land on `main`:** Modal redeploy + demo rerun (ops on the ML/Modal side; not this repo).

### On `main`

| Commit | Summary |
| --- | --- |
| `5fa7f4b` | Fix illustrative batting compare samples and disclaimer. Showcase-like sample ranges (e.g. bat speed 36→39 km/h); trends need comparable views. Touches `batting.html`, `index.html`. |
| `b9903ae` | Soften batting head-displacement claims to pose-overlay language. Drop centimetre metrics Showcase summaries do not return (`batting.html`). |
| `7b2538b` | Tighten capability claims to match Showcase API output. Drop multi-camera and live-software calibration language (`index.html`, `services.html`, `bowling.html`). |
| `8cd48a2` | Reframe copy around **view-aware** batting and bowling analysis. Remove fixed front-on/side-on-only claims; keep portable hardware as **planned**. Touches `index.html`, `services.html`, `batting.html`, `bowling.html`, `about.html`. |
| `b84119f` | Fix navbar G monogram so the spur welds to the bowl — continuous stroke G (opening only at top-right) plus reticle (`assets/logo.png`). |
| `a36de2d` | Replace navbar logo with a simple G + reticle monogram; pair with Gabriella wordmark. |
| `d90868e` | Simplify navbar logo to equipment-G monogram (no batter illustration). |
| `389ab41` | Make homepage GIF HUDs readable with two session peaks. Larger type; batting HUD used ball/bat pair; bowling HUD used knee/run-up pair. |
| `0409838` | Swap navbar lettermark to the athlete-G brand mark (batter silhouette). Later superseded by the simpler equipment-G. |
| `a11da9d` | Use a transparent G lettermark in the navbar; drop the dark nav pill so the mark sits on the light header. |
| `38dfb2e` | Add pose overlays to homepage Showcase GIFs (skeleton, bat/ball cues, key metrics). |

## 2026-09-13

| Commit | Summary |
| --- | --- |
| `a8fe927` | Replace homepage GIFs with Showcase batting and bowling depth clips (`assets/cricket_batting_15s.gif`, `assets/cricket_bowling_15s.gif`). |
| `49b8441` | Homepage messaging around calibrated-capture / comparable nets metrics, plus dual-GIF / section / CTA scroll reveals. Later copy on `main` walks calibration-as-shipping claims back (`8cd48a2`, `7b2538b`). |
| `5c6c2f7` | Improve homepage hero copy and CTA priority for coaches. Lead with **Request a Pilot**. |
| `f234d9c` | Add Logo 2 to navbar across pages (`assets/logo.png` as G lettermark). |
| `669b768` | Fix `academies.html`: add For Academies to nav (active); remove pipeline section. |
| `405d8f0` | Fix blank hero: remove `.gsap-ready { opacity: 0 }` and `min-height: 88vh`. |
| `f4668f8` | Website revamp: GSAP animations, Space Grotesk/Inter, animated split hero. |

## 2026-09-12

| Commit | Summary |
| --- | --- |
| `a79b0b3` | Add `admin.html` — full-page iframe to the Gabriella admin panel on Modal. |

## 2026-09-04 – 2026-09-06

| Commit | Summary |
| --- | --- |
| `8c94a42`, `549b2d7` | Homepage content clarity and detail. |
| `3a2feab` | Replace dual-video placeholders on the home page with GIF demos. |
| `341ca22` | Replace batting/bowling placeholder sections with GIF demos. |
| `796d16d` | Rename Demo to Showcase; remove tabs and dead code. |

## Earlier context (2026-08)

Not the focus of this file, but useful background:

- `a8abfb1` (2026-08-25) — include bowling analysis on the site.
- `327a98d` (2026-08-25) — enable bowling demo uploads.
- `9c0a8b7` (2026-08-25) — hide Academics page for now (Academies page later restored).
- `bcb598e` (2026-08-20) — Jira ticket refs in HTML; `start-local.sh` helper.
- README previously recorded an 2026-08-17 positioning pass (academy pilot CTA, upload vs future hardware). That inline README changelog is superseded by this file.

## External (not in this repo)

The Showcase embed and contact API point at Modal (`gabriellasystems--coach-portal.modal.run`). Quality-gate fields such as `impact_offset_ms` live in the ML/Modal repo. Product notes mention Modal PR #1 merged to `master` as `8fcab5d`; **this website repo does not reference that SHA** — treat it as external and re-verify in the Modal repo.
