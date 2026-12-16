# Pressure Points on Video Cards — Concept Development

**For:** Health Stories · **Requested by Ben, 2026-12-15** · **Status:** ideas to develop later, nothing produced yet
**Companion data:** `pressure-points.jsonl` (point cards) + `CARD-SCHEMA.md` in this folder

Ben's spark: acupuncture/acupressure/pressure points are visual in a way a pill
or a powder is not — a point has a *place* on the body, a line it sits on, a
name with a story. Video cards can show that place lighting up. He floated an
Asian-themed presentation with an Asian man's voice for the acupuncture content.
Developed below respectfully: the goal is an authentic, knowledgeable guide —
the way a master practitioner actually teaches — never an accent performance or
a costume. Think "respected teacher in his clinic," not "movie stereotype."
Vitruvian brand rules hold throughout: fierce healer, first person, strong and
steady, never soft/gentle in voice, never cheesy, never sad/suffering-centred.

---

## 1. Five video-card formats

### A. Point of the Day (30 seconds) — the workhorse
One point, one card, daily. Body map fades in, meridian line draws itself,
point ignites gold, name + characters land, one-line traditional use, one-line
evidence note, safety line. Built for feed/shorts; each card is also the
catalog entry's header video.
- *Why it works:* infinite series (361 channel points alone), habit-forming,
  every card drives to the full Health Stories page.
- *Cost:* lowest — fully templated animation + TTS.

### B. Find the Point (45–60 seconds) — the hands-on card
"Put your thumb here." A real hand/body (or clean 3D body) demonstrates
locating the point by anatomical landmarks and finger-widths (cun), then
acupressure technique descriptively: angle, pressure, duration as traditionally
taught. Ends with the caution line (e.g. LI4/SP6 in pregnancy).
- *Why it works:* this is the thing text can't do; it's why points need video.
  Highest save/share potential.
- *Cost:* medium — needs a hand model / body footage or good 3D rig per region.

### C. Meridian Journey (60–90 seconds) — the map card
Camera travels one meridian end to end over the body map, points lighting in
sequence, narration tells the channel's story (organ clock hour, element,
classic indications). One per meridian = a 14-part flagship series, then
extraordinary vessels.
- *Why it works:* beautiful, ownable visual signature; teaches the system,
  not just trivia.
- *Cost:* highest animation effort, but only ~20 cards ever.

### D. East Meets West: The Evidence Check (60 seconds)
Same point, two lenses. Left half ink-brush/temple aesthetic: what the
tradition says, classical text quote. Right half clean lab aesthetic: what
trials/reviews actually found, strength tier from our catalog, honest verdict.
Vitruvian hosts this one — it's his bridge role.
- *Why it works:* nobody else in this space is both respectful and rigorous;
  matches our strength-score honesty. Builds trust with doctors too.
- *Cost:* medium — script research per point (already in the catalog data).

### E. Pressure Points of the World (45–60 seconds) — the global series
One tradition per card: Japanese shiatsu, Korean hand acupuncture (Su Jok),
Thai sen lines, Ayurvedic marma, Tibetan, reflexology, trigger-point therapy,
German neural therapy points… Same body-map language, different line-work and
palette accent per culture, always with a named source tradition and respect.
- *Why it works:* Ben asked for "all across the world"; this series is the
  proof. Also feeds modality discovery back into the catalog.
- *Cost:* medium — research care needed so each tradition is represented by
  its own logic, not flattened into "acupuncture but elsewhere."

**Recommended order:** A first (volume + habit), B second (utility), D as the
trust flagship, C as the prestige series, E woven in weekly.

---

## 2. Presenter / voice options

### Option 1 — Vitruvian narrates everything
First person, his established voice: "I am Vitruvian. This is Hegu…" He is the
host who brings people in and walks them step by step — points are another
room in his house.
- **Pros:** one brand, one voice, no new character to build; consistent with
  the locked persona; simplest production.
- **Cons:** loses the authentic-teacher flavour Ben is imagining for this
  content; Vitruvian pronouncing pinyin must be coached carefully or it
  sounds like a tourist.

### Option 2 — A named guide character (recommended for A/B/C/E)
A master acupuncturist persona — e.g. **Master Wei** or **Dr. Shen** — an
older, calm, precise teacher. English narration in a warm, authoritative
man's voice with *correct* pinyin pronunciation, Chinese characters + pinyin
always on screen so viewers learn the real names. He teaches; Vitruvian
introduces him once ("I brought a master to teach you this") and hosts the
Evidence Check cards himself. Two voices, clear roles: the host and the master.
- **Pros:** authentic expertise feel without caricature; the character can
  carry a whole sub-brand; correct pronunciation becomes a quality signal.
- **Cons:** new character design + voice casting; must be developed with care
  (name, look, backstory) so he reads as a person, not a prop. Consider
  consulting a real practitioner on scripts — credit them.
- **Guardrails:** no fake accent, no broken English, no robes-and-incense
  clichés. Modern clinic, modern clothes, maybe one ink-brush motif in the
  graphics. Competence is the aesthetic.

### Option 3 — No presenter, pure motion graphics + voiceover
Body map, lines, text, calm expert VO (could be either voice above).
- **Pros:** fastest to produce at scale; ages well; no character risk.
- **Cons:** less memorable, less "someone to come back for."

**Recommendation:** Option 2 for point/meridian/world cards, Vitruvian for
Evidence Check, Option 3's graphics language underneath both.

---

## 3. Visual language

- **House palette, extended:** deep blue `#0B1533` ground (our PDF/brand blue),
  antique gold `#B8A05E` for the point ignition and meridian line, periwinkle
  `#8FA3C8` for secondary labels. One accent colour per meridian/element
  (wood green, fire red, earth ochre, metal pale silver, water deep teal) —
  used sparingly, only the line and point.
- **The body map:** clean front/back/side silhouette, faint anatomical
  landmarks. Meridian draws itself as a single ink-brush stroke that becomes
  a gold line; the point pulses once, then holds steady — strong, not twinkly.
- **Typography:** point code big (LI4), pinyin + characters beside it
  (Hégǔ 合谷), English name small ("Joining Valley"). Characters are never
  decoration — always the real name, always correct.
- **Motion grammar (same every card, so it becomes a signature):**
  1. Blue field, body fades in (0–3s) → 2. meridian stroke draws (3–8s) →
  3. point ignites + name lands (8–12s) → 4. locate/zoom (12–30s) →
  5. use + evidence lines (30–40s) → 6. safety line + Health Stories mark (40–45s).
- **No needles in skin on camera** for acupressure cards (thumb pressure only);
  needling shown, if ever, as diagram/practitioner context, never DIY.

---

## 4. Script template (45s Point of the Day)

```
[0–5s HOOK]      "One point. Four thousand years of hands on it." / point ignites
[5–12s NAME]     Code, pinyin, characters, meaning of the name
[12–22s FIND IT] Landmarks + finger-widths, zoom on body map / hand demo
[22–33s USE]     Traditional use in one line; what people press it for
[33–40s EVIDENCE]Honest tier in one line ("trials: moderate for X, thin for Y")
[40–45s SAFETY]  Caution line + "Educational only — not medical advice."
```

### Sample script — LI4 Hegu (45 seconds, Master-guide voice)

> **[Body map, large-intestine line drawing down the arm, point ignites on the hand]**
> "This is Hégǔ. 合谷. Joining Valley. Large Intestine Four — the most
> famous point on the body.
>
> **[Zoom to hand]** Find it here: in the muscle between your thumb and
> index finger, at the highest point when you press them together.
>
> **[Thumb pressing the point]** For two thousand years, practitioners have
> used Hegu for pain in the head and face — headache, toothache, a stiff
> neck. It is the command point of the face.
>
> **[Evidence line on screen]** Modern trials back it best for pain relief;
> the evidence is real, and it is moderate — not magic.
>
> **[Safety line]** One warning, and it matters: Hegu is traditionally
> avoided in pregnancy. This is education, not medical advice. Needling is
> for trained practitioners. Your thumb, used with knowledge — that is yours."

(~110 words ≈ 45s at a measured teaching pace.)

---

## 5. Series naming options

- **The Point** — clean, ownable, "today's point is…"
- **Joining Valley** — poetic, named for LI4; maybe too narrow
- **365 Points** — the daily promise built into the name
- **Meridian** — flagship feel, works for the journey series
- **Pressure Points of the World** — keep as the global sub-series title
- **Hegu & Friends** — no. (Cheesy. Listed only to kill it.)
- German twin (Werkbank bilingual): **Der Punkt des Tages** / **Akupunktur-Punkte**
  — same cards, German VO/captions.

**Recommendation:** umbrella **The Point**, sub-series *Meridian Journey*,
*Evidence Check*, *Pressure Points of the World*.

---

## 6. Production pipeline notes

- **Data-driven:** every card renders from `pressure-points.jsonl` fields
  (code, names, meridian, location, cautions, evidence tier) — write the
  template once, generate hundreds. New points collected by the sweep slot
  straight in.
- **Voice:** TTS with a strong, calm man's voice; build a pronunciation
  dictionary for pinyin/Japanese/Korean terms and lock it (Hégǔ = "huh-goo",
  Zúsānlǐ = "dzoo-sahn-lee") so every card says names the same correct way.
  Ben's German-word rule applies here too: hear it right, every time.
- **Animation:** 2D body-map rig with per-meridian paths pre-drawn once;
  point ignition + zoom are template moves. Hand-demo cards (Format B) can
  start as stylised 3D hands to avoid filming 361 locations.
- **Captions:** burned-in EN captions always; DE caption track (and later DE
  VO) given the Werkbank bilingual direction. Characters + pinyin on screen
  in both versions.
- **Formats:** 9:16 master (shorts/reels), 1:1 and 16:9 crops from the same
  render; card thumbnail = ignited point on blue, readable at postage size.
- **Cadence:** Point of the Day daily once the template exists; Evidence
  Check + World weekly; Meridian Journey as a monthly flagship drop.

---

## 7. Safety / disclaimer framing (non-negotiable)

- Every card ends: **"Educational only — not medical advice."**
- **Needling is practitioner-only.** Cards teach location and acupressure
  descriptively; never needle depth/angle as DIY instruction.
- Point-specific cautions from the data always spoken/on screen
  (pregnancy points LI4/SP6/BL60/GB21, chest points, fontanelle, etc.).
- Evidence stated honestly per our strength tiers — traditional use is
  labelled traditional, trial support is labelled with its tier.
- No diagnosis, no "this will fix your…", no dosing-style prescriptions
  ("press 3× daily to cure") — descriptive traditional practice only.

---

## 8. Decisions for Ben

1. **Presenter:** Vitruvian-only, or build the master-guide character
   (name? Master Wei / Dr. Shen / other) with Vitruvian hosting Evidence Check?
2. **Series name:** The Point / 365 Points / Meridian / other?
3. **First format to prototype:** Point of the Day (fastest) or Find the
   Point (most useful)?
4. **Hand demo:** stylised 3D hands, or film a real practitioner's hands?
5. **Consultant:** bring in a real acupuncturist to review scripts/point
   locations and credit them on cards? (Recommended for credibility.)
6. **German version:** captions only at first, or full German VO from day one?
7. **Where cards live first:** Health Stories point pages, social feed
   (note: Instagram feed posting is currently paused), or both?

*Nothing here is produced or posted. Ideas parked for development, per Ben
2026-12-15: "develop the ideas, put it all on GitHub and work on it later."*
