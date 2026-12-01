# Website updates (Gabriella Systems)

Narrative of what the marketing site claims, what changed in September–October 2026, and why.

| Doc | Role |
| --- | --- |
| [CHANGELOG.md](./CHANGELOG.md) | Dates and commit hashes from this repo |
| [homepage-hud-metrics.md](./homepage-hud-metrics.md) | Site HUD implementation notes (pointer to Modal PRODUCT.md) |
| [competitive-positioning.md](./competitive-positioning.md) | Copy gate (rivals / placement-first wedge; Impact / hero locks) |
| [competitors.md](./competitors.md) | Living Marketing competitor tracker (Ludimos, Kabuni, CricVision, 3rd-Eye, Level Up, peers, watchlist, leads) |

This is a static HTML site. Live analysis runs on Modal and is embedded from `demo.html` (Showcase) and `admin.html`.

**2026-11-30:** Merged and live (PR #92, merge f63a790, December 1, 2026). Front knee angle is Front-on and is estimated when the plant is clear. The filming table no longer marks Bowler’s end as a sure Yes for it. Ball speed drops the plus or minus 20 percent band and stays “a rough estimate, not a radar reading.” Showcase says the analysis works with the camera on a tripod. “Not estimated” on Product is now “Not enough to estimate.” Privacy section 4, Terms section 3, and the Youth data page say this pilot does not accept footage of anyone under 18. The Youth page is a later-phase policy and says it does not apply to the current pilot. Privacy and Terms use: “You can opt in, or turn this off, anytime in Settings. Each upload can use a different choice.” “Gabriella Systems, Florida” is unchanged. Edited pages say last updated November 30, 2026. One duplicate Academies bullet is removed. The Product ball-tracking sentence now says “The tracked ball path drawn on the video, with no numbers on it.” It no longer calls that overlay a 3D path. No Home cards were added.

**2026-11-24:** Branded 404, match and practice wording, terms estimates, and social tags. Draft only, not live. `404.html` uses the current nav, footer, and head pattern, with root-relative links, a “Page not found” heading, and links to Home, Product, Showcase, and Connect. It is noindex and not in the sitemap. The Product H1 and its meta, Open Graph, and Twitter descriptions, and the home lead under “What you'll see”, now say “real match and practice video” where they said “from your nets video”. The Connect heading is now “Let's talk about your cricket video” (was “Let's talk about cricket in your nets”). Invites to film your own nets stay: “Film the nets…”, “Bring this to your nets”, Showcase “See this in your nets”, and the upload step. Terms now say “estimate” and “estimates” where they said “measurement” and “measurements”, and “analysis pipeline” is now “the software that analyzes video”. About, Connect, Privacy, and Terms carry a canonical URL, Open Graph title, description, url, type, and image, and Twitter card, title, description, and image, using `https://gabriellasystems.com/assets/cricket-vision-hero.png`. Each page’s existing meta description is the Open Graph and Twitter description. No clips, images, cookies, analytics, or `metric-status.js` switch values were changed.

**2026-11-24:** Showcase copy only. This change is live. The Showcase heading on `demo.html` is now “Sample clips from real match and practice video” (was “Sample clips from ordinary nets video”). One line on the Showcase hero: “The analysis works whether the camera is fixed or on the move.” The Product page closing heading that points at those Showcase samples is now “See it on real match and practice video” (was “See it on a nets clip”). Showcase meta, Open Graph, and Twitter descriptions already say “Sample cricket clips only” and do not call the clips nets video, so they are unchanged. Nav labels and “Explore the Showcase” links are unchanged. Other nets wording that is not about these clips is unchanged. No clips, images, or `metric-status.js` switch values were changed.

**2026-11-24:** Product page hero (`capabilities.html`) drops the sentence “Dedicated hardware comes later.” The hero still says the software works with the camera you have. About, Academies, and every other page keep their existing hardware wording.

**2026-11-24:** Home page lead (`index.html`) drops the sentence “Dedicated hardware comes later.” The lead still says the software works with the camera you have. The home page meta, Open Graph, and Twitter descriptions did not include that sentence. Other pages are unchanged.

**2026-11-24:** Connect purpose choices are Pilot (evaluate Gabriella at my academy or club) and General inquiry. Research and Advisory are off the dropdown. The hidden pathway cards and script map that preselected those purposes are removed. The About link that used `?purpose=Research+Conversations` now selects General inquiry. The empty “Select a purpose” default and the contact endpoint are unchanged. No cookies or analytics.

**2026-11-11:** Capabilities-led restructure in an open draft PR (unmerged, not live). Nav is Capabilities, For Academies, Showcase, About, Request a Pilot. Sports is footer only. Research merges into About. Home leads with “Six things Gabriella measures from your nets video.” Status labels are only Available now and In development. Pitch map, shot direction, and body pose are Available now in the draft, each behind a `metric-status.js` switch. Pitch map stays on that switch until ML confirms pitch length (KAN-403). Cards use Data’s checked KAN-379 clips as-is; shot direction reuses the ball-tracking file and ball speed reuses the pitch-map file. Bat–ball contact is In development only, with no clip. The estimate sentence appears once on the Capabilities accuracy section. No production deploy in this change. The 2026-11-10 entry below is the previous live-site record.

**2026-11-10:** New batting examples and a Showcase gallery. The homepage and `batting.html` **Selected examples** now show two batting GIFs, added unmodified: `assets/cricket_batting_front_on.gif` (front-on: ball track, estimated shot direction, estimated pitch map, body pose, and a rough ball speed estimate with a ±20% band) and `assets/cricket_batting_side_on.gif` (side-on: batter pose only, estimated, no numbers). The smaller second GIF sits centered in the same 16:9 card, not cropped or stretched. The bowling example is unchanged. The old `cricket_batting_pitchmap_6s.gif` and `cricket_batting_batspeed_4s.gif` files are removed, and bat speed is off the selected-example lists. Batting metric lists now read: Ball track, Shot direction (estimated), Ball speed (rough estimate, ±20%), Body pose, Pitch map (estimated). Shot direction and Pitch map are no longer marked coming soon; both stay estimated. Ball speed is always worded as a rough estimate with its ±20% band, and no number is copied into HTML. No pitch length in metres is published. On `demo.html` the live demo embed is hidden while it is updated: no frame and no link render, a short note says *The live demo is being updated. Check back soon.*, and the original embed block is kept in one HTML comment so it can be restored in one change. A Showcase gallery (**More examples**) below it shows two further front-on clips, `assets/cricket_batting_showcase_1.gif` and `assets/cricket_batting_showcase_2.gif`. Public filenames do not use clip ids. Every sample carries: *Estimated values from our pipeline, not real measurements. For demonstration only.* The ball-speed tooltip in `script.js` now reads as a rough estimate with a ±20% band. The 2026-11-09 entry below still applies.

**2026-11-09:** Website copy only. Do not pitch Ready / Can’t measure as a feature or headline. Public pages describe a missing or untrusted metric with a short reason beside that result. The homepage lead no longer says “Metrics show Ready or Can’t measure with a plain reason.” The same pitch is off the batting and bowling notes, services, sports, research, academies, and the ball-speed tooltip. In the product UI, Can’t measure may remain a rare inline note with a plain reason. Showcase behavior is unchanged, including the per-metric table in [homepage-hud-metrics.md](./homepage-hud-metrics.md). Coming-soon labels stay. Clips that show numbers still say: Estimated values from our pipeline, not real measurements. For demonstration only. No new metric names, sample numbers, or accuracy claims. Example GIFs are unchanged. `docs/PRODUCT.md` and `docs/METRICS_CATALOG.md` are not in this repository. Entries below are the historical record. Older contract text that names Can’t measure is not a live website pitch.

**2026-11-02:** Shared style across marketing and legal pages. The Showcase page and its embed are unchanged. One palette, type scale, spacing scale, button set, card, and clip frame. The same nav and footer appear on every updated page. Sports is linked from the footer. Sports and Research are in the sitemap. Legal pages are noindex, sit below the fixed nav, hide founder TODO boxes, and are not in the nav, footer, or sitemap. Closing call-to-action text stays visible. Pitch map and Shot direction stay marked (coming soon) where they are presented as features. Clips that show numbers carry one line: Estimated values from our pipeline, not real measurements. For demonstration only.

Example GIFs now show a light body-pose outline.

**2026-11-02:** Selected-example GIFs on the homepage, `batting.html`, and `bowling.html`. `assets/cricket_batting_pitchmap_6s.gif` was replaced with an updated file and added unmodified. `assets/cricket_batting_batspeed_4s.gif` and `assets/cricket_bowling_knee_5s.gif` were added unmodified. Clip HUDs and metric lists name only what those GIFs show. Batting: **Pitch map**, **Shot direction**, **Bat speed**. Bowling: **Front knee angle**. **Ball speed**, **Head stability**, **Contact time**, **Run-up speed**, and **Arm angular speed** are off those lists. Section header **Selected examples**. The label is *Estimated values from our pipeline, not real measurements. For demonstration only.* Bowling page copy also says **More bowling analysis is coming soon.** The name list sits under each GIF. No numeric value was added in HTML.

**2026-10-25:** On phones (640px and below), the Gabriella Vision clip HUD on the homepage, `batting.html`, and `bowling.html` sits under the clip as a full-width block with a small gap. The overlay on wider screens is unchanged. Metric names, copy, and the GIFs are unchanged. No numeric values were added.

**2026-10-25:** The batting and bowling GIFs are back on the homepage and on `batting.html` and `bowling.html`. They were recut from cleared, face-blurred footage and added unmodified. Clip HUD overlays stay metric names only. The batting layout is unchanged. The bowling image is portrait, so it is height-capped and centered.

**2026-10-23:** The remaining public samples were not verified, so Run-up, Ball speed, Contact time, Arm angular speed, and Front knee angle are withdrawn the same way as Bat and Head. Homepage cards use the metric name as the headline and drop the unit line. Clip HUDs, homepage session rows, and batting and bowling sample rows show the name only, with no value and no dash. **Coach-led** stays. No replacement figure and no coverage claim. Entries below that used to quote those samples now omit the figures. Do not republish them.

**2026-10-22:** Public Bat speed at impact **10.6 km/h** and Head stability **45.9 cm** samples were withdrawn pending verified numbers. They came from a stale run that took the bat tip from the wrong mask piece. Homepage hero cards show the metric name in the value slot and no unit line. Clip HUDs and session rows show the name only, with no value. No replacement figure. Entries below that quote those two samples describe the lock before this withdrawal. Do not republish them.

**2026-10-05:** Placement-first copy gate and About ([PR #43](https://github.com/ptirupat/gabriella-systems/pull/43)). [competitive-positioning.md](./competitive-positioning.md) **Our wedge** now leads with a camera the coach can place: side-on so Bat and Head come from a view that can see them; front-on batting for planned pitch map, wagon wheel, and ball-path charts. Ready / Can't measure stays a later trust rule. [about.html](../about.html) values and Why we exist lead with placement and what the view can show. [competitors.md](./competitors.md) reminder and wedge lines match. Homepage HTML and hero locks are unchanged (Bat 10.6, Head 45.9, Run-up (run-up sample later withdrawn); Contact detail-only; Release off). Public pages still do not name body-worn, umpire, or empire capture, or competitor names.

**2026-10-05:** Greenlit homepage lead shipped in the squash merge of website [PR #41](https://github.com/ptirupat/gabriella-systems/pull/41) as `8dd5eba`. Only `index.html` changed (https://gabriellasystems.com/). Headline stays *Analysis that fits the view.* The hero contrasts phone apps locked to one setup behind the stumps with a camera that can sit where the coach needs it, including side-on, so Bat and Head come from a view that can see them. A coaching side or front view can give real Bat and Head numbers. Ready / Can't measure stays. Public copy must not name body-worn, umpire, or empire capture — that capture is internal-only. The homepage dropped the sentence that named body-worn and umpire cameras; other public pages already omitted those terms. Hero metric lock unchanged: Bat + Head for batting, Run-up for bowling; Arm angular speed and Release stay off heroes. No competitor names, and [competitive-positioning.md](./competitive-positioning.md) is unchanged.

**2026-09-28:** **CricVision refresh Sep 28 2026** plus **3rd-Eye.TV** in [competitors.md](./competitors.md). CricVision: academy OS + AI coaching, public Basic $199/mo and Pro $399/mo. 3rd-Eye: adjacent match-day DRS / association platform; no academy SaaS price invented. Copy gate stays in [competitive-positioning.md](./competitive-positioning.md). Does not change live HTML claims or homepage hero locks.

**2026-09-21:** Extended [competitors.md](./competitors.md) with **Level Up Sportslytics** (hardware+CV venue peer), **WellPlayed** (watchlist), **Ball2Data** (adjacent match/broadcast), and **Adani Sportsline Academies** (customer/pilot lead, not a rival). Copy gate stays placement-first in [competitive-positioning.md](./competitive-positioning.md); Level Up named there as a hardware+CV peer. Ready / Can't measure stays the trust rule, not the headline. Does not change live HTML claims or homepage hero locks.

**2026-09-17:** Added [competitors.md](./competitors.md) as a living Marketing competitor tracker (Ludimos, Kabuni, peer table). Copy gate stays in [competitive-positioning.md](./competitive-positioning.md). Does not change live HTML claims or homepage hero locks.

---

## Claims policy

**Live = Showcase / API-real only.** If the Showcase pipeline does not return it (or the quality gate does not pass it), the site must not present it as a current capability or a measured number.

| Status | Allowed |
| --- | --- |
| **Live** | Metrics and overlays the Showcase API actually returns for a clip, **when that field is trusted** (per-metric fail-loud). Pose / bat / ball overlays where those objects are visible. View-aware batting and bowling analysis. |
| **Roadmap** | Portable / purpose-built capture **hardware**. **Calibration** as a shipping guarantee. **Multi-camera**. Machine-mounted / nets-fixed capture as a current product. |

### View-aware (required)

Do **not** claim batting is front-on-only or bowling is side-on-only. Analysis and visualizations depend on **mode** (batting vs bowling) **and** camera view.

`8cd48a2` removed language such as “Batting from the bowling end. Bowling side-on,” “Side-on Bowling Analysis,” and “Device repositioned side-on facing the bowler.” Headline: *Analysis that fits the view.*

**2026-10-05** (`8dd5eba`, [PR #41](https://github.com/ptirupat/gabriella-systems/pull/41)): the homepage lead is greenlit. Phone apps lock to one setup behind the stumps. The camera can sit where the coach needs it, including side-on, so Bat and Head come from a view that can see them. Ready / Can't measure stays. Public copy may say a coaching side or front view gives real Bat and Head. Do **not** name body-worn, umpire, or empire capture on the public site — that capture is internal-only. The homepage dropped the sentence that named body-worn and umpire cameras. Other public pages already omitted those terms, so they were not edited. Hero metric lock is unchanged (Bat + Head for batting, Run-up for bowling; Arm angular speed and Release stay off heroes).

**2026-10-05** ([PR #43](https://github.com/ptirupat/gabriella-systems/pull/43)): the copy gate and About lead with where the coach places the camera. Side-on is the view for Bat and Head. Front-on batting charts (pitch map, wagon wheel, ball path) stay planned adds. Ready / Can't measure is the trust rule, not the headline. Homepage HTML and hero locks are unchanged.

### Software-first today; hardware planned

Homepage status chips (`index.html`):

- **Live:** Batting & bowling video analysis
- **Live:** Pose, bat & ball overlays
- **Planned:** Portable capture hardware

The same split appears on Platform (`services.html`) and About (`about.html`).

### Capability vs Showcase output

Copy on `main` (`8cd48a2`, `7b2538b`, `b9903ae`, `5fa7f4b`) was tightened to this policy:

- `7b2538b` dropped multi-camera and live-software calibration language.
- `b9903ae` / `5fa7f4b` dropped centimetre head-displacement figures Showcase summaries do not return; sample progress cards are **illustrative** and need comparable views.

Session comparison is coach-led and strongest when takes share a similar view and quality. Automatic longitudinal comparison is the product thesis, not a claim that every phone clip is comparable.

Quality-gate behaviour the **website must respect** (implemented on Modal / Showcase): detect → track → pose → metric; **fail loud per metric**. Missing quality or missing number → **Can't measure**. Ball-dependent fields need `quality.gated === true`. Pose-derived fields (especially bowling Run-up) may still show when pose is trusted even if overall gated is false because the ball failed. Do **not** document “overall gated=false blanks everything.” Details: [homepage-hud-metrics.md](./homepage-hud-metrics.md).

---

## What the site is for

Gabriella Vision is computer vision for cricket nets: coaches upload (or review) batting and bowling clips and get metrics plus overlays. The site speaks to academies, coaches, and performance programs. Primary CTA: **Request a Pilot** (`connect.html`, Connect nav). Secondary: **Explore the Showcase**.

## Pages touched by the September copy pass

| Page | Role after the update |
| --- | --- |
| `index.html` | View-aware hero, pilot CTA, live/planned status chips, selected-example GIFs, batting lists (Pitch map, Shot direction, Bat speed), bowling list (Front knee angle). |
| `services.html` | Platform pipeline; software-first capture; view-aware batting vs bowling readouts; hardware on the roadmap. |
| `batting.html` | Batting metrics suited to the camera view; selected-example GIFs labelled as pipeline estimates; lists are Pitch map, Shot direction, and Bat speed. |
| `bowling.html` | Same section rhythm as batting, with one selected-example GIF. The metric list is Front knee angle. Copy includes “More bowling analysis is coming soon.” Release height omitted. |
| `about.html` | Roadmap: live clip analysis → session workflows → portable capture hardware. |

Related pages: `demo.html` (Showcase iframe), `connect.html` (Connect — pilot form), `academies.html`, `admin.html`.

## Homepage GIFs and HUD

Homepage and mode-page examples: `assets/cricket_batting_front_on.gif`, `assets/cricket_batting_side_on.gif`, `assets/cricket_bowling_knee_5s.gif`. Additional batting examples in the Showcase gallery on `demo.html`: `assets/cricket_batting_showcase_1.gif`, `assets/cricket_batting_showcase_2.gif`.

Earlier homepage loops, still in `assets/` and not embedded on the pages: `assets/cricket_batting_15s.gif`, `assets/cricket_bowling_15s.gif`.

| Commit | What landed |
| --- | --- |
| `a8fe927` (2026-09-13) | Real Showcase gallery clips (net cover drive + bowling take) as homepage loops. |
| `38dfb2e` (2026-09-14) | Pose / bat / ball overlays burned onto those clips so the homepage reads as product output. |
| `389ab41` (2026-09-14) | Readable Gabriella Vision HUD: larger type, two session peaks, labelled as session metrics from this take. |
| `6afc4e7` (2026-09-15) | GIF HUD refresh for the then-locked pair (batting: impact + bat; bowling: knee + arm). |
| `ab1bd9c` (2026-09-16) | Batting GIF: then Bat speed at impact ~22 + Contact 400 ms. Bowling GIF then still had Release height Can't measure. |
| bowling Run-up-only PR (2026-09-16) | Bowling GIF HUD: Run-up only — no Release height, no Can't measure, no 1.09 m. |
| this PR (2026-09-16) | HTML live samples + conflict-marker fix. Hero *set* then Bat + Contact + Run-up. GIF binaries not regenerated. |
| this PR (2026-09-17) | HTML batting hero re-lock: Bat 16 + Head 41.4 + Run-up (run-up sample later withdrawn). Contact 817 stays on clip HUD / session-progress only. GIF binaries not regenerated. |
| this PR (2026-09-17) | HTML live-tip sample re-lock: Bat 10.6 + Head 45.9 + Run-up (run-up sample later withdrawn). Contact (sample later withdrawn) stays on clip HUD / session-progress only. GIF binaries not regenerated. |
| this PR (2026-09-17) | Docs: per-metric trust / fail-loud (Showcase demo #20). Hero *set* unchanged. Live-tip samples Bat ~10.6 / Head ~45.9 / Contact (sample later withdrawn) / Δ −11.1 (`batting-defense`). HTML/GIF numbers not changed. |
| this PR (2026-09-21) | Restore HUD lock after rebrand overwrite (`55448f4`). Heroes again Bat 10.6 + Head 45.9 + Run-up (run-up sample later withdrawn). Contact (sample later withdrawn) / Ball (sample later withdrawn) / Arm (sample later withdrawn) / Front knee (sample later withdrawn) stay detail. Release height slot omitted. Tips via `data-metric-tip`. GIF binaries not regenerated (burned overlays may lag). |
| this PR (2026-09-21) | Public bowling label **Arm speed** → **Arm angular speed** (°/s). Heroes unchanged: bowling hero is Run-up (run-up sample later withdrawn) only. GIF binaries not regenerated. |

**2026-09-21 label (Arm angular speed):** public bowling labels that still said **Arm speed** now say **Arm angular speed**. Units stay **°/s** (detail sample later withdrawn). The `data-metric-tip` key stays `arm-speed`. Homepage heroes stay **Bat speed at impact 10.6** + **Head stability 45.9** + **Run-up speed (run-up sample later withdrawn)** only. Arm angular speed remains clip-HUD / session-progress detail. Release height stays off hero rows. GIF binaries were not regenerated.

**2026-09-21 HTML restore (after rebrand overwrite):** `55448f4` copied older preview HTML over the locked heroes, so live pages briefly showed Bat **16** / Head **41.4** / Contact **817**, Ball and Arm as homepage heroes, and a bowling Release height “Measured when calibration supports it” slot, with CSS-only `i.info-btn` tips. Those are not a new product lock. Live HTML is back to the Showcase lock: homepage heroes **Bat speed at impact 10.6** + **Head stability 45.9** + **Run-up speed (run-up sample later withdrawn)** only. Batting clip HUD / session progress include Bat **10.6**, Head **45.9**, Ball (sample later withdrawn), Contact (sample later withdrawn). Bowling clip/progress keep Arm (sample later withdrawn) and Front knee (sample later withdrawn) as detail. Δ **−11.1** remains Showcase Results **Ball speed change through contact** (gallery **`batting-defense`**) — docs only, not a homepage hero. Marketing tips use `data-metric-tip` / `.metric-info` (hover + tap sticky + keyboard). Navy/magenta polish stays. GIF binaries were not regenerated in this pass; HTML samples are the public numbers.

**2026-09-17 docs lock (per-metric trust; hero set and HTML samples unchanged):** fail loud is **per field**, not “overall `quality.gated === false` blanks everything.” Missing quality or missing number → **Can't measure**. Ball-dependent fields need `quality.gated === true`. Pose-derived Run-up / Head may show when pose is trusted (`quality.stages` absent **OR** `pose.player.ok === true`) even if the ball failed. Example: Bowling — Slow Motion Run-up (run-up sample later withdrawn) with ball `no_detection`. Showcase shipped this in demo #20 (`c03cdbb`). Heroes stay **Bat speed at impact** + **Head stability** + **Run-up speed**; Contact is detail only; Δ ball speed is Showcase Results detail **Ball speed change through contact** (sample **−11.1**, gallery **`batting-defense`**) — not Head Δ, not a homepage hero. **Release omitted** until calibrated — not a Can't measure placeholder. Live-tip public samples: Bat **~10.6**, Head **~45.9**, Contact (sample later withdrawn), Δ **−11.1**. HTML/GIF numbers were not changed in this pass.

**2026-09-17 HTML lock (live-tip samples; hero set unchanged):** homepage `.hero-metric-card` tiles are **Bat speed at impact 10.6 km/h** + **Head stability 45.9 cm** + **Run-up speed (run-up sample later withdrawn)** only. Contact (contact sample later withdrawn), Ball (ball sample later withdrawn), Arm angular speed (arm sample later withdrawn), and Front knee (front-knee sample later withdrawn) are clip-HUD / session-progress **detail** only — not homepage heroes. Fail loud: untrusted Head → **Can't measure** on that hero slot; do **not** put Contact back on the hero row. Tip strings unchanged. Live-tip Δ −11.1 is Showcase **Ball speed change through contact** (not Head Δ) and is not shown on marketing HUD. Contract: Modal PRODUCT.md. GIF binaries were not regenerated in this pass.

**2026-09-17 HTML lock (batting Bat + Head; superseded for sample numbers):** homepage `.hero-metric-card` tiles were then **Bat speed at impact 16 km/h** + **Head stability 41.4 cm** + **Run-up speed (run-up sample later withdrawn)** only. Contact **817 ms**, Ball (ball sample later withdrawn), Arm angular speed (arm sample later withdrawn), and Front knee (front-knee sample later withdrawn) are clip-HUD / session-progress **detail** only — not homepage heroes. Fail loud: ungated Head → **Can't measure** on that hero slot; do **not** put Contact back on the hero row. Marketing tips (ⓘ on live labels; hover + tap/focus): Bat = how fast the bat was moving at contact in this take (km/h); Head = how much the head moved from downswing to contact (cm), lower usually means steadier — not a technique grade; Run-up = peak approach speed into the delivery in this take (km/h); Contact (detail) = time from the start of this take to contact (ms), same-view sessions — not early vs late; Ball (detail) = measured ball speed in this take (km/h), only when the take is gated. Front knee / Arm use the locked strings in [homepage-hud-metrics.md](./homepage-hud-metrics.md). **Release height is omitted** until a calibrated gated overarm value exists. Contract: Modal PRODUCT.md. GIF binaries were not regenerated in this pass.

**2026-09-16 HTML lock (live samples; hero set superseded 2026-09-17):** homepage `.hero-metric-card` tiles were then **Bat speed at impact 16 km/h** + **Contact time in this clip 817 ms** + **Run-up speed (run-up sample later withdrawn)**. Head **41.4 cm** was clip-HUD / session-progress detail only. Superseded by the Bat + Head lock above.

**2026-09-16 HTML + GIF lock (bowling Run-up only; superseded for sample numbers):** bowling homepage *hero* remains **Run-up speed** (`peak_runup_speed_kmh`) only. That pass still published 21.6 HTML / 22.4 GIF; public run-up sample is now (run-up sample later withdrawn). Front-knee flexion at plant and arm angular speed stay on bowling/Showcase detail callouts and session-progress (live (arm sample later withdrawn) / (front-knee sample later withdrawn)).

**2026-09-16 HTML lock (batting impact speed; superseded for sample numbers and hero pair):** batting homepage *heroes* were then **Bat speed at impact** (`bat_speed_at_impact_kmh`) + **Contact time in this clip** (`impact_offset_ms`). That pass still published ~22 / 400 ms; public samples later became **16 km/h** + **817 ms**, then Contact left the hero row on 2026-09-17. Label is **Bat speed at impact** — never bare “bat speed,” never “pipeline peak.” Do **not** publish peak ~90 or the old pipeline-peak **36–39 km/h** sample. Front stride is not shown on homepage or batting progress/hero rows.

**2026-09-15 HTML lock (historical):** bowling homepage hero + session-progress cards used **Run-up speed** + **Release height** (no public metre / later Can't measure). Superseded for bowling by the 2026-09-16 Run-up-only lock above. Batting pair was then **Bat speed (pipeline peak)** (`peak_bat_speed_kmh`, 36→39) + **Contact time in this clip** (illustrated as Can't measure). Superseded for batting by the 2026-09-16 impact-speed lock above.

## Logo and navbar

Current nav: sports-green / gold illustration mark (`assets/logo.png`) plus **Gabriella** wordmark (`.nav-logo-wordmark`) on every page. Page heroes, Showcase, and dark bands share the `--banner-deep` / `--banner-green` family so the logo and banners match.

Evolution on 2026-09-13–14:

1. `f234d9c` — Logo 2 as navbar `<img>` (G lettermark, originally in a dark pill).
2. `a11da9d` — Transparent lettermark; dark pill removed for the light header.
3. `0409838` — Athlete-G (batter silhouette) tried as the brand mark.
4. `d90868e` / `a36de2d` — Equipment-inspired G + reticle; no batter illustration, cleaner at nav size.
5. `b84119f` — Continuous G: spur welded to the bowl (no break); opening only at top-right, plus reticle.

## Hero / CTA

`5c6c2f7` (2026-09-13) made **Request a Pilot** the primary homepage CTA and **Explore the Showcase** secondary. `f4668f8` / `405d8f0` introduced the split hero and GSAP motion, then fixed the blank-hero bug (`.gsap-ready` opacity).

## Open blockers

1. **After the bowling Run-up-only GIF lands on `main`:** Modal **redeploy** + **demo rerun** so the live Showcase matches the overlay. This website repo does not redeploy Modal by itself.
2. **KAN-272** is mode detection (bowling Showcase misfired as batting), **not** a bowling fail-loud / run-up gap. Per-metric trust is shipped in Showcase demo #20. Do not invent bowling numbers. Public bowling *hero* is Run-up only.
3. Modal quality gate / `impact_offset_ms` live in the ML repo (not this tree). Product notes mention Modal PR #1 on `master` as `8fcab5d` — **not referenced here**; re-verify in Modal.

## What not to reintroduce

- Shipping claims for capture hardware, calibrated FOV as a live software guarantee, or multi-camera as a current capability.
- “Batting is front-on only” / “bowling is side-on only.”
- Naming body-worn, umpire, or empire capture on any public page. That capture is internal-only. Public copy may say a coaching side or front view gives real Bat and Head without naming it (`8dd5eba`, 2026-10-05).
- Hero HUD: ball speed as a batting skill metric; **Ball speed** / **Can't measure** / **—** as a bowling homepage peak; `runup_speed_at_delivery_kmh` as a homepage run-up fallback; front-knee flexion or arm angular speed as homepage bowling hero peaks (those are detail metrics).
- Contact time as a homepage batting hero peak (detail/clip HUD / session-progress only). Contact time on those surfaces must use **Contact time in this clip** — never early vs late, timing the ball, or played early/late. If Head is untrusted, show **Can't measure** — do not restore Contact on the hero row.
- Treating overall `quality.gated === false` as a reason to blank pose-derived metrics (especially bowling Run-up) when pose is trusted. Fail loud is per metric.
- Calling live-tip Δ **−11.1** “Head Δ.” It is Showcase Results **Ball speed change through contact** (gallery **`batting-defense`**), not a homepage hero.
- Public **1.09 m** (or any invented substitute such as 2.1 m) as release height on homepage heroes, progress cards, bowling GIF HUD, or bowling.html until calibration supports a credible overarm measurement. Do not keep Release height on those surfaces as **Can't measure** / **can't be determined** / **Measured when calibration supports it** — omit the slot.
- Conflicting bat-speed units (homepage km/h vs batting.html mph) or unlabelled mph cards. Bat speed at impact stays **km/h** when a verified sample exists. **Withdrawn 2026-10-22:** do not publish **10.6** or Head **45.9**. Never pipeline-peak 36–39 or peak ~90. Do not republish 16 / 41.4 / 817 / ~22 / 400 ms / 21.6 / 22.4 / ~1840°/s as public samples.
- Front stride on homepage or batting hero/progress rows (not a gated API field; do not replace with fake cm).
- Coercing null or untrusted metrics to `0`, inventing numbers, or showing a fake Head stability centimetre.
