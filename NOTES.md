# Tlhotlhomiso Community Church — build notes

## Phase 1 (v1, generator)
Built via `generate.py` — palette `crimson`, hero "WELCOME"/"HOME", scripture Mark 16:15,
moments heading "Preaching the gospel of Christ". Base template shipped a dark fire/ember
motif (canvas embers, "ignite" intro) which didn't suit this church's character.

## Phase 2 (refine — 2026-07-16)
Auto-picked **Super Travel** direction from `design-library/DIRECTIONS.md`: this is a formal,
established community church ("Community Church", full pastor name, dignified tagline), which
fits "elegant / established / stately" better than a youthful revival-fire treatment.

Adapted Super Travel's default dusty-rose palette to the church's real brand (deep maroon +
gold on cream) so their own identity leads, per CLAUDE.md §6.

- **Palette:** paper `#FBF6ED` / parchment `#F1E4CF` (light bg), ink `#221012` (text), maroon
  `#6E1423` / maroon-deep `#430D16` (primary accent + dark signature panels), gold `#C9A227` /
  gold-soft `#E7CE8C` (secondary accent).
- **Type:** League Spartan everywhere, weight carries hierarchy (900 headings, 400–600 body).
- **Layout:** glass pill nav; staggered 3-up gallery (middle image offset down on desktop);
  grayscale→colour image hover; two dark maroon "signature panels" (scripture + visit CTA) to
  punctuate the light editorial base.
- **Signature element:** floating circular badge in the hero — rotating "Preaching the gospel
  of Christ" text ring around a cross mark, gentle bob animation.
- **Motion:** reveal-up (translateY 40px, 1s, power3/cubic-bezier(.16,1,.3,1)); removed the v1
  ember canvas + ignite intro (didn't fit); kept the pinned-scripture scroll moment.

Removed nothing from the church's copy, service times, ministries, or images — this pass was
visual direction only.

## Phase 2b — real content from the old Lovable site (2026-07-16)
Operator sent screenshots of `tlhotlhomisocommunitychurch.lovable.app`. Carried across into the
already-built site, keeping the Super Travel design direction:

- **Hero:** real headline "Tlhotlhomiso *Community* Church", eyebrow "Welcome home", tagline
  divider "Preaching the gospel of Christ", real subtext ("A place to encounter the love of
  God…"), button labels "Plan your visit" / "Our vision" — all lifted from their site.
- **New "Word of welcome" section** (`#scripture`, moved to directly after the hero, light bg
  now not dark): their real welcome quote, Matthew 11:28, plus the real supporting line about
  seats being open for newcomers and returners.
- **New "Vision & Mission" dark panel** (`#vision`): their real vision ("To reach, to serve, to
  save.") and mission ("Truth. Knowledge. Salvation.") statements, verbatim, in a maroon-deep
  two-card panel — this is the site's sole dark interior panel now (matches the rhythm of their
  real site: dark hero → light quote → dark vision/mission → light rest → dark footer).
- **Weekly Services** (`#times`, renamed from "Times & place"): replaced the invented 3 services
  with their real ones — Sunday Main Worship Service 09:00–11:30, Wednesday Bible Study
  18:30–20:00, Friday Prayer & Fellowship 18:30–20:00, with their real one-line descriptions.
- **Connect** (`#visit`, renamed from "Visit CTA", now a light panel not dark): real email
  `hello@tlhotlhomiso.church`, real phone `081 882 3208` (`tel:+27818823208`, operator-confirmed
  2026-07-16), and "Gather: Every Sunday at 09:00". CTAs now call/email the church instead of the
  old fake `tel:+27000000000` link.
- **Footer:** now a dark maroon-deep panel (matches their real footer), added their real motto
  "Preaching · Serving · Saving".
- **Logo:** operator sent the real logo file (`WhatsApp Image 2026-07-07 at 13.44.01 (1).jpeg`
  — cupped hands holding a glowing orb with a cross, maroon on white, "Tlhotlhomiso Community
  Church" wordmark). Superseded the earlier hand-drawn anchor-cross SVG guess. Saved as
  `assets/img/logo.jpeg` (full lockup) and `assets/img/logo-mark.png` (icon-only, cropped and
  squared with ImageMagick for small circular use — nav, hero eyebrow, the floating hero badge,
  and footer, each in a small rounded chip so it reads on both light and dark sections) and
  `assets/img/favicon.png` (64×64, browser tab icon). No more logo placeholder anywhere on the
  site.
- Left unchanged (not contradicted by the screenshots, kept as WDF-site richness beyond their
  single-page original): "What to expect" cards, the Moments gallery, Ministries grid, Give
  section.

### Still open — do not invent, waiting on the operator
- **Physical address.** Not visible in any of the screenshots provided. The map still just
  searches "Kuruman, Northern Cape" generically; the services section says "full address coming
  soon" rather than guessing a street address.
