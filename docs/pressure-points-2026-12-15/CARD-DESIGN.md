# Pressure-Point Cards — Design Spec for Health Stories

Ben, 2026-12-15: acupuncture / acupressure / pressure points worldwide are different
from other modalities and need their own card design. This document defines the
card types, exact fields, visual spec, data schema, and how the cards plug into
the existing catalog without breaking it.

**Hard rules, same as the sweep:** no medical advice, no diagnosis, no needling
instructions (no depth, angle, retention, manipulation, or "how to needle"
content anywhere on a card). "Commonly tried for" and "traditional functions"
are descriptive/historical only. Personal experience is not clinical evidence.
Every card carries the disclaimer line.

## Why points need different cards

A herb or a drug is one thing with one name. A point is a *place* — its identity
is where it sits, which channel it belongs to, what tradition named it, and what
sits underneath it anatomically. A point card that doesn't show the body is
useless; a point card that only shows the body is a dot with no meaning. So the
card system is built around three things ordinary modality cards don't have:
**location on a body map, channel/system membership, and a safety geography**
(what's near the point, pregnancy cautions, self-pressure vs practitioner-only).

Reference points from existing practice (researched 2026-12-15):
- The WHO standard (2008) defines 361 classical points on 14 channels, each
  entry giving alphanumeric code, pinyin name, Han character, and location in
  proportional cun (B-cun) relative to anatomical landmarks — the naming and
  location grammar every serious atlas inherits.
  Source: WHO Standard Acupuncture Point Locations in the Western Pacific Region.
- Modern point apps (e.g. Meridian Flow 3D, AcuAtlas, TCM Acupuncture &
  Acupressure, Acupuncture Assistant) converge on: interactive body map with
  channel isolation, per-point sheet (location in cun, illustration, function,
  point category such as Source/Luo/Xi-Cleft/Command, indications), microsystem
  charts (ear, scalp, hand, face, abdomen), classic point combinations, and an
  explicit educational/not-medical-advice disclaimer. AcuAtlas splits a
  "Student" clinical mode from a simpler "Wellness" acupressure view — a split
  we should copy as *practitioner reference* vs *self-pressure* labelling.
- Open datasets (Acu361) show points can carry machine-readable body
  coordinates (side, channel, index, pinyin, Hanzi, position) — worth storing
  coordinates in our schema from day one even if v1 renders 2D maps, so a
  future 3D/atlas view doesn't require re-collecting data.

We deliberately do **not** copy the apps' needling depth/angle fields. Health
Stories is a reference and story library, not a clinical manual.

---

## 1. Card types

Six card types. Every pressure-point record in the catalog is exactly one type.

### 1.1 Individual point card (`point`)
One named point in one tradition: LI4 Hegu (TCM), a named marma, a named
shiatsu tsubo, a named auricular point, a trigger-point location, etc.
The workhorse card — hundreds of these.

### 1.2 Meridian / channel card (`channel`)
One channel/pathway: Large Intestine meridian, a nadi, a sen line (Thai), a
shiatsu meridian extension. Shows the full pathway on the body, its point
sequence, organ/system association, element, yin/yang, peak-time (organ clock)
where the tradition has one, and links to every point card on it.

### 1.3 System card (`system`)
One whole tradition/system: TCM channel acupuncture, auricular acupuncture,
Korean hand therapy (Koryo), scalp acupuncture, Japanese shiatsu, Thai
massage sen lines, Ayurvedic marma, reflexology zones, myofascial trigger
points, dry needling (as a described practice), etc. Explains the system's
own logic in its own terms, its history/geography, how many points it maps,
and how it relates to / differs from neighbouring systems. This is where
"all across the world" becomes visible instead of a pile of dots.

### 1.4 Body-map / atlas card (`atlas`)
One body view with many points plotted: front torso, back, head/face, ear,
hand (palmar/dorsal), foot (plantar/dorsal), scalp. Atlas cards are the
navigation layer — tap a marker, land on the point card. An atlas card can be
filtered by system, channel, body region, or "commonly tried for" tag.

### 1.5 Point-combination / formula card (`combination`)
A named, traditionally taught set of points used together: Four Gates
(LI4 + LR3), Sishencong, a NADA ear protocol set, a shiatsu sequence.
Descriptive only — what the combination is called, which points, what tradition
teaches it for, never instructions to perform it.

### 1.6 Comparison card (`comparison`)
Side-by-side of near-duplicates across traditions or within one: LI4 vs the
hand marma near it; TCM ear Shenmen vs NADA Shen Men; a trigger point vs the
classical point at the same site. Comparison cards prevent the catalog's
biggest dedupe trap: same place, different name, different system — they are
*related*, not duplicates, and the card says so explicitly.

---

## 2. Exact fields per card type

### 2.1 Point card fields

Identity
- `id` — catalog id, e.g. `point-li4-hegu`
- `card_type: "point"`
- `code` — tradition's code if any (`LI4`, `ST36`, `EX-HN3`); null for
  uncoded traditions (most marma, shiatsu, trigger points)
- `name_original_script` — 合谷 (Hanzi), Sanskrit Devanagari, Thai script, etc.
- `name_transliteration` — Hégǔ (pinyin with tone marks), Kṣipra, etc.
- `name_english` — "Joining Valley"; literal meaning of the name where known
- `name_meaning_note` — one line on why it's called that (WHO nomenclature
  tradition); optional but high-value, it's what people remember
- `aliases[]` — other codes/names (LI-4, Hoku in Japanese reading, etc.)

Classification
- `system` — `tcm-channels`, `auricular`, `korean-hand`, `scalp`, `shiatsu`,
  `thai-sen`, `marma`, `reflexology`, `trigger-point`, …
- `channel` — channel id or null (extraordinary/non-channel points)
- `channel_position` — sequence number on the channel (4th point of LI)
- `point_categories[]` — Source/Yuan, Luo, Xi-Cleft, He-Sea, Shu-Stream,
  Ying-Spring, Jing-Well, Command, Influential, Mu, Shu-back, confluence,
  etc., in the tradition's own vocabulary
- `element` — Wood/Fire/Earth/Metal/Water where applicable, else null
- `yin_yang` — yin / yang / neutral / n-a
- `laterality` — bilateral / midline / unilateral

Location (the heart of the card)
- `body_region` — hand, forearm, face, ear, scalp, back, leg, foot, abdomen…
- `location_text` — landmark description in plain language, WHO-style:
  "On the back of the hand, in the web between thumb and index finger, at the
  highest point of the muscle when thumb and index are pressed together."
  Plain language first; technical version second if needed.
- `location_cun` — proportional measurement where the tradition uses it
  (B-cun/F-cun), stated as reference, not instruction
- `anatomical_landmarks[]` — named bones/muscles/tendons/creases it relates to
- `underlying_structures[]` — what's beneath (muscle, nerve, vessel, organ,
  pleura) — this field drives the safety geography
- `body_map` — `{view, x, y, side}` normalized coordinates per view
  (front/back/left/right/ear/hand/foot/scalp), plus optional 3D coordinate
  slot for future atlas use
- `diagram_spec` — which views to render, zoom inset region, neighbouring
  points to show faintly for orientation

Meaning (descriptive only)
- `traditional_functions[]` — in the tradition's own terms ("regulates the
  face and mouth", "expels wind" — glossed, not endorsed)
- `commonly_tried_for[]` — descriptive tags people seek it for (headache,
  face pain, labour support…) — never phrased as efficacy claims
- `story_links[]` — Health Stories stories mentioning this point/system

Evidence & safety
- `evidence_tier` — Strong / Moderate / Emerging / Caution-Low Evidence /
  Unscored (same tiers as catalog)
- `strength_score` + `strength_breakdown {sources, evidence, completeness}`
- `evidence_note` — one honest line: point-specific trials vs whole-system
  trials vs traditional use only. Most individual points will score low on
  evidence; that honesty is the brand.
- `cautions[]` — pregnancy caution points (LI4, SP6, GB21, BL60, BL67 class),
  near-eye, near-pleura (supraclavicular/thoracic), near major vessels/nerves,
  broken skin, anticoagulant context for needling generally, etc.
- `safety_flag` — Low Risk / Interaction Watch / Rx-Supervised equivalent
  here: `Practitioner Only` / `FDA-Safety Alert` equivalent: `Safety Alert`
  (see §5 mapping)
- `self_pressure` — `suitable` / `caution` / `not-suitable` / `unknown`:
  whether acupressure self-care is commonly taught for this point
- `practitioner_only_needling: true` — always true; needling is never
  presented as self-care. Field exists so the UI can badge it uniformly.

Links
- `related_points[]` — same channel neighbours, paired points (Yuan-Luo
  pairs), same-site points in other systems (→ comparison card)
- `combinations[]` — combination cards including this point
- `sources[]` — `{title, url}` primary sources (WHO standard, NCCIH,
  PubMed/PMC, regulator/guideline pages)
- `provenance` — `open-web-reference`
- `disclaimer` — standard line, rendered on every card

### 2.2 Channel card fields
`id, card_type:"channel", code (LI), name_original_script (手阳明大肠经),
name_transliteration, name_english (Large Intestine channel), system,
yin_yang, element, organ_association (tradition's terms), peak_time
(organ clock, where applicable), pathway_text (course of the channel in plain
language), point_ids[] in sequence, point_count, body_map views with full
pathway polyline coordinates, branch/collateral notes, paired_channel
(interior-exterior pair), traditional_functions[], commonly_tried_for[],
evidence_tier/score/breakdown, cautions[] (channel-level, e.g. thoracic
course), sources[], related systems/comparisons, disclaimer.`

### 2.3 System card fields
`id, card_type:"system", name_original_script, name_transliteration,
name_english, origin_region, origin_era, tradition_family
(chinese / japanese / korean / thai / indian / western-manual / microsystem),
core_idea (2-3 sentences in its own logic), point_count_mapped,
channel_count, body_areas_mapped[], key_texts_or_founders[],
how_practised (descriptive: needling by practitioners / finger pressure /
massage sequence — no instructions), training/regulation note by country
where known, evidence_tier/score/breakdown (system-level evidence, e.g.
acupuncture for chronic pain), cautions[], safety_flag,
child_channel_ids[], child_point_count, atlas_card_ids[],
related_systems[] (with one-line difference each), sources[], disclaimer.`

### 2.4 Atlas card fields
`id, card_type:"atlas", view (front/back/left/right/head-face/ear-left/
ear-right/hand-palmar/hand-dorsal/foot-plantar/foot-dorsal/scalp),
system_filter, channel_filter (nullable), region_label,
markers[] {point_id, x, y, side, label_priority}, pathway_polylines[]
{channel_id, points[[x,y]…]}, legend (colour key), zoom_regions[],
accessibility_text (full text alternative listing every plotted point),
sources[] (body template provenance), disclaimer.`

### 2.5 Combination card fields
`id, card_type:"combination", name_original_script, name_transliteration,
name_english, system, point_ids[] (with side notes), traditional_rationale
(descriptive), commonly_tried_for[], evidence_tier/score/breakdown,
cautions[] (inherited worst-case from member points, e.g. contains a
pregnancy-caution point), self_pressure (only if every member is suitable),
sources[], disclaimer. No sequence/timing/technique instructions.`

### 2.6 Comparison card fields
`id, card_type:"comparison", title, compared_ids[] (2-4 point/system cards),
same_site: bool, shared_location_note, differences[] {aspect, values per card}
(name, system, theory, categories, cautions, evidence), verdict_line
("same place, different traditions — related, not duplicates" /
"genuinely different points, often confused"), sources[], disclaimer.`

---

## 3. Visual design spec

### Body maps
- Views: front, back, left side, right side (full body); head/face front +
  side; ear left + right (large); hand palmar + dorsal; foot plantar +
  dorsal; scalp top + side. Microsystems (ear/hand/foot/scalp) get their own
  large-format views — cramming ear points onto a full-body figure is how
  atlases become unreadable.
- One consistent body template family across all views (same figure, same
  proportions, neutral adult figure; offer female/male template variants where
  anatomy differs, e.g. chest/abdomen points).
- Point marker: filled circle with thin ring; selected point larger with
  halo + label; neighbouring points on same channel shown small/faint for
  orientation; other channels hidden by default (channel isolation, as the
  apps do — all 361 at once is a starfield, not a map).
- Meridian line: smooth polyline through point sequence, drawn under markers,
  slightly translucent; direction of flow indicated by a subtle arrowhead or
  gradient only on channel cards (descriptive of tradition, labelled as such).
- Zoom inset: every point card shows (a) full-body view with region box,
  (b) zoomed region inset with landmarks labelled (bone, crease, tendon),
  (c) for microsystems, the dedicated large view. This three-level zoom is
  the single most important visual feature — location is the identity.
- Labels: code first (LI4), transliteration second (Hegu), original script
  third (合谷) — code is the universal handle across languages.

### Colour
House palette: PDFs blue-and-gold (deep blue `#0B1533` ground, antique gold
`#B8A05E` headings/rules, periwinkle `#8FA3C8` secondary); app/website/marketing
surfaces tan-based. Cards must work on both:
- App/site card: tan ground, deep-blue text, gold rule under title, selected
  point marker in gold with deep-blue ring.
- PDF/print card: `#0B1533` ground, gold headings, periwinkle secondary text,
  body figure in periwinkle line-work, selected point in gold.
- Channel/element colour coding: a restrained 14-channel palette derived from
  the house colours (blues/golds/periwinkle family + muted element hues:
  Wood muted green, Fire muted rust, Earth ochre, Metal pale grey-gold,
  Water deep blue) — never neon, never rainbow. Colour is redundant encoding:
  every channel also labelled by code/name, so colour-blind readers lose
  nothing.
- Safety colour: cautions in a single consistent muted rust/amber badge;
  pregnancy-caution and practitioner-only badges always icon + text, never
  colour alone.

### Card layout (point card, app)
1. Header band: code + transliteration + original script + English name;
   system + channel chips; safety badges right-aligned.
2. Body-map panel (three-level zoom as above), left/top.
3. "Where it is" — plain-language location, landmarks, cun reference.
4. "In its tradition" — categories, element, yin/yang, traditional functions.
5. "Commonly tried for" — descriptive tags + linked stories.
6. Evidence strip — tier, strength score with breakdown on tap/expand,
   one-line evidence note.
7. Cautions panel — always visible, never collapsed, if any caution exists.
8. Self-pressure vs practitioner badge row.
9. Related points / combinations / comparisons rail.
10. Sources + disclaimer footer.

Channel/system/atlas/combination/comparison cards reuse the same bands in the
same order (header → map → where/what → tradition → commonly tried for →
evidence → cautions → links → sources) so readers learn one grammar.

---

## 4. Data schema examples

### 4.1 Point card — LI4 Hegu

```json
{
  "id": "point-li4-hegu",
  "card_type": "point",
  "code": "LI4",
  "name_original_script": "合谷",
  "name_transliteration": "Hégǔ",
  "name_english": "Joining Valley",
  "name_meaning_note": "Named for the valley-like hollow between thumb and index finger where it sits.",
  "aliases": ["LI-4", "Hoku"],
  "system": "tcm-channels",
  "channel": "channel-large-intestine",
  "channel_position": 4,
  "point_categories": ["Yuan-Source", "Command point for the face and mouth"],
  "element": null,
  "yin_yang": "yang",
  "laterality": "bilateral",
  "body_region": "hand",
  "location_text": "On the back of the hand, in the web between the thumb and index finger, at the highest point of the muscle that bulges when the thumb and index finger are pressed together.",
  "location_cun": "Midpoint of the second metacarpal bone, on its radial side (WHO standard location).",
  "anatomical_landmarks": ["first dorsal interosseous muscle", "second metacarpal", "thumb-index web space"],
  "underlying_structures": ["first dorsal interosseous muscle", "branches of the radial nerve and artery nearby"],
  "body_map": {"view": "hand-dorsal", "x": 0.42, "y": 0.55, "side": "both"},
  "diagram_spec": {"views": ["front", "hand-dorsal"], "zoom_region": "hand", "show_neighbours": ["LI3", "LI5"]},
  "traditional_functions": ["regulates the face, mouth and head in classical texts", "described as expelling exterior wind"],
  "commonly_tried_for": ["headache", "face and dental pain", "neck tension", "labour support (traditional use)"],
  "story_links": [],
  "evidence_tier": "Emerging",
  "strength_score": 58,
  "strength_breakdown": {"sources": 26, "evidence": 14, "completeness": 18},
  "evidence_note": "Point-specific evidence is limited; most trials study acupuncture as a whole system or point combinations, not LI4 alone.",
  "cautions": ["Traditional pregnancy caution: classically avoided during pregnancy except in labour contexts — flagged here descriptively; anyone pregnant should consult their clinician."],
  "safety_flag": "Interaction Watch",
  "self_pressure": "caution",
  "practitioner_only_needling": true,
  "related_points": ["point-li3-sanjian", "point-li5-yangxi", "point-lr3-taichong"],
  "combinations": ["combination-four-gates"],
  "sources": [
    {"title": "WHO Standard Acupuncture Point Locations in the Western Pacific Region (2008)", "url": "https://www.who.int/publications/i/item/9789290612487"},
    {"title": "NCCIH: Acupuncture — effectiveness and safety", "url": "https://www.nccih.nih.gov/health/acupuncture-effectiveness-and-safety"}
  ],
  "provenance": "open-web-reference",
  "disclaimer": "Not medical advice. Traditional functions and commonly-tried-for tags are descriptive. Personal experience is not clinical evidence."
}
```

(Strength score above is illustrative of format, to be set honestly per point
at collection time — traditional-use-only points score low on evidence.)

### 4.2 Channel card — Large Intestine

```json
{
  "id": "channel-large-intestine",
  "card_type": "channel",
  "code": "LI",
  "name_original_script": "手阳明大肠经",
  "name_transliteration": "Shǒu Yángmíng Dàcháng Jīng",
  "name_english": "Large Intestine channel (Hand Yangming)",
  "system": "tcm-channels",
  "yin_yang": "yang",
  "element": "Metal",
  "organ_association": "Large intestine (in TCM organ-network terms, not anatomy alone)",
  "peak_time": "05:00-07:00 (traditional organ clock)",
  "pathway_text": "Starts at the tip of the index finger, runs up the thumb side of the arm to the shoulder, crosses to the neck and face, and ends beside the nose.",
  "point_ids": ["point-li1-shangyang", "point-li2-erjian", "point-li3-sanjian", "point-li4-hegu"],
  "point_count": 20,
  "body_map": {"views": ["front", "left", "hand-dorsal", "head-face"],
               "pathway_polylines": [{"view": "front", "points": [[0.08,0.52],[0.14,0.44],[0.30,0.24],[0.46,0.14],[0.50,0.10]]}]},
  "paired_channel": "channel-lung",
  "traditional_functions": ["classical channel for the face, nose, mouth and throat region"],
  "commonly_tried_for": ["face and dental pain", "sinus congestion", "neck and shoulder tension"],
  "evidence_tier": "Emerging",
  "strength_score": 55,
  "strength_breakdown": {"sources": 24, "evidence": 13, "completeness": 18},
  "cautions": ["Several points on this channel carry individual cautions (e.g. LI4 pregnancy caution); see point cards."],
  "safety_flag": "Interaction Watch",
  "sources": [
    {"title": "WHO Standard Acupuncture Point Locations in the Western Pacific Region (2008)", "url": "https://www.who.int/publications/i/item/9789290612487"}
  ],
  "provenance": "open-web-reference",
  "disclaimer": "Not medical advice. Channel theory is presented in its tradition's own terms."
}
```

---

## 5. Linking into the existing catalog without breaking it

Existing modality record: `id, name, aliases[], category, summary,
commonly_tried_for[], caveats[], provenance, sources[{title,url}],
strength_score, strength_tier, strength_breakdown, safety_flag, page_url`.

Mapping — every card also emits a catalog-compatible projection:
- `id` → same id (`point-li4-hegu`)
- `name` → `"LI4 Hegu (合谷) — Joining Valley"` (code + transliteration +
  script + English; searchable in every form)
- `aliases[]` → code variants, transliteration, script, English name, Japanese/
  Korean readings
- `category` → existing `"Chinese / TCM & Kampo"` for TCM-channel points, so
  nothing breaks today; **proposed new category** `"Pressure Points & Body
  Maps"` for the full worldwide set (shiatsu, marma, sen, auricular, trigger
  points don't belong under TCM). Until Ben approves the new category, use
  `proposed_category: "Pressure Points & Body Maps"` exactly as the sweep
  plan already allows, with `category` set to the nearest existing one.
- `summary` → generated one-liner: location + tradition + commonly tried for.
- `commonly_tried_for[]` → same field, same descriptive rule.
- `caveats[]` → `cautions[]` verbatim.
- `strength_score / strength_tier / strength_breakdown` → identical fields,
  identical rubric (sources + evidence + completeness). Point-level evidence
  is usually weak, so most point cards will honestly land Emerging or
  Caution/Low Evidence; system cards (acupuncture overall) can score higher.
- `safety_flag` → existing vocabulary, mapped: self-pressure-suitable points
  → `Low Risk`; pregnancy-caution / near-vessel points → `Interaction Watch`;
  practitioner-only needling contexts → `Rx / Supervised` equivalent label
  shown as "Practitioner Only"; genuinely hazardous locations →
  `FDA / Safety Alert` equivalent shown as "Safety Alert". Store the display
  label in `safety_flag_display` so the underlying enum never breaks.
- `provenance` → `open-web-reference`, same as catalog.
- `page_url` → `/points/li4-hegu/` style; channel `/channels/large-intestine/`,
  system `/systems/tcm-channels/`, atlas `/atlas/ear/`, etc.
- Extra card fields live in a nested `card: {…}` object on the record, so
  existing consumers (site, MCP tools) ignore them safely, and card-aware
  consumers read them. MCP lookup/search/compare keep working unchanged;
  a future `health_point_lookup` tool can read the nested object.
- Cross-links are by id only (`related_points`, `combinations`,
  `story_links`), so stories ↔ points ↔ modalities form one graph: a story
  mentioning acupuncture links to the system card; a point card lists stories
  that mention it. That graph is the long-term asset.

Dedupe rule specific to points: same site + different system = two point
cards + one comparison card, never merged. Same point + different name
variant = one card, variants in `aliases[]`.

---

## 6. Accessibility & readability

- Body maps are never the only carrier of location: every marker has the
  plain-language `location_text` and an atlas `accessibility_text` listing all
  plotted points in reading order (screen-reader and text-only friendly).
- Minimum contrast: body text ≥ 4.5:1 on both tan app ground and `#0B1533`
  PDF ground; periwinkle `#8FA3C8` is secondary text only, never body copy at
  small sizes; gold `#B8A05E` for headings/rules/markers, not paragraphs.
- Type: code and name large (the handle people search by); original script at
  same size as transliteration, never shrunk as decoration; location text in
  short sentences, plain language before technical terms, technical terms
  glossed inline ("cun — a proportional body measurement, roughly a
  thumb-width").
- Touch targets: markers ≥ 44px tap area on atlas views, with label-priority
  decluttering at small sizes (show code labels only for major points until
  zoomed).
- Colour never alone: channel = colour + code + name; safety = colour +
  icon + text badge; element = colour + word.
- Motion: pathway flow animation optional, off by default, respects
  reduced-motion settings; no autoplaying video on cards.
- Language: transliteration with tone/diacritic marks preserved, plus an
  unmarked search alias (Hegu finds Hégǔ); original script always present so
  heritage readers and practitioners can verify identity at a glance.
- Print/PDF: one point per page in blue-and-gold, map panel + fields in the
  same band order as app, cautions panel never split across pages.
- Reading level: location and caution text at plain-English level; tradition
  vocabulary kept but always glossed on first use per card.

---

## Sources consulted for this design

- WHO, *Standard Acupuncture Point Locations in the Western Pacific Region*
  (2008) — 361 points, 14 channels, code/pinyin/Hanzi naming, B-cun
  proportional location. https://www.who.int/publications/i/item/9789290612487
- WHO, *Standard Acupuncture Nomenclature* (2nd ed.) — three-element point
  naming and name-meaning notes.
- Acu361 open dataset — machine-readable point coordinates precedent
  (id/code/side/channel/pinyin/Hanzi/position). https://elwyn921.github.io/Acu361/
- Meridian Flow 3D, AcuAtlas, TCM: Acupuncture & Acupressure, Acupuncture
  Assistant (app listings, accessed 2026-12-15) — convergent app patterns:
  channel isolation, per-point sheets, microsystem charts, combinations,
  student-vs-wellness mode split, educational disclaimers.
- NCCIH acupuncture pages — evidence/safety framing.
  https://www.nccih.nih.gov/health/acupuncture-effectiveness-and-safety
