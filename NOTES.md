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

## Still pending (Phase 2 content — waiting on operator)
This is a **Lovable rebuild** (CLAUDE.md §0 case B). Service times (09:00 / 18:00 / 18:30),
the phone placeholder (`tel:+27000000000`), and the address are still template placeholders —
**do not treat as real**. Waiting on screenshots of the church's old Lovable site for: real
vision/about wording, real service times, physical address, contact number, and logo/exact
brand colours to confirm against.
