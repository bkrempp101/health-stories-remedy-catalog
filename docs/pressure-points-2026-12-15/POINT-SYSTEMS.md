# Pressure-Point Systems of the World — Health Stories map

Ben, 2026-12-15. Purpose: make Health Stories extremely knowledgeable about acupuncture points, acupressure points, and pressure-point modalities worldwide. This is the systems map; `starter-points.jsonl` (58 records) is the seed dataset.

**Hard rules for all point content:** educational/descriptive only, no medical advice, no needling how-to (no depth/angle/manipulation instruction), needling always practitioner-only with sterile single-use needles, traditional uses labelled as traditional, evidence graded honestly, provenance per system. Personal experience / tradition is not clinical evidence.

## The honest evidence picture (read first)

- **Acupuncture as a whole:** NCCIH — may help several pain conditions (back/neck, knee osteoarthritis, postoperative pain), mechanism not fully understood, nonspecific effects contribute, benefit larger vs no treatment than vs sham. Serious complications rare with trained practitioners/sterile needles. https://nccam.nih.gov/health/acupuncture/
- **Best point-specific evidence:** PC6 (Neiguan) stimulation for postoperative nausea/vomiting — Cochrane 2025, 77 trials / 9,847 participants, invasive and noninvasive PC6 may reduce nausea/vomiting vs sham, generally low certainty, no serious complications reported. https://www.cochrane.org/evidence/CD003281_wrist-pc6-acupuncture-point-stimulation-prevent-nausea-and-vomiting-after-surgery
- **Acupressure:** strongest signals for pain (dysmenorrhoea, low back, labour), postoperative nausea/vomiting, sleep in institutionalised elderly (Robinson 2011 systematic review, 71 acupressure studies). https://pubmed.ncbi.nlm.nih.gov/21982157/
- **Meridians / qi / organ maps:** no anatomical structure corresponding to meridians, sen lines, reflex zones, or marma channels has been demonstrated. Charts are traditional/teaching conventions. Health Stories must say so plainly while respecting the traditions.
- **Safety flags that must travel with every card:** pregnancy-avoid points (LI4, SP6, BL60, BL67, GB21, lower abdomen/lumbosacral — Singapore MOH/TCMPB advisory https://isomer-user-content.by.gov.sg/80/df64d7c6-1eaf-4584-ba49-ef2579da48e0/general-advisory-on-acupuncture-and-other-related-treatment-(2021).pdf), chest/skull-base/temple points practitioner-only, bleeding disorders/anticoagulants, broken skin/infection, pacemaker caution for electroacupuncture, never delay emergency care.

## Systems

### 1. Chinese classical acupuncture / acupressure (the backbone)
- Origin: China, Huangdi Neijing tradition (~2nd c. BCE–), systematised over two millennia.
- Count: **361 classical points on 14 meridians** (12 organ channels + Conception CV 24 + Governing GV 28; Bladder largest at 67, Heart/Pericardium 9 each), plus **48 WHO extra points**, 8 extraordinary vessels (only CV/GV have own points), scalp lines (below). WHO nomenclature 1991/1993, point locations Western Pacific standard 2008. http://apps.who.int/iris/handle/10665/40001
- Naming/code: two-letter channel code + number (LI4), pinyin name (Hegu), Han characters (合谷), English translation (Joining Valley). Note variants: LR vs LV (liver), TE/SJ/TW (triple energizer), CV/RN, GV/DU.
- Body map: whole-body channel network; location by anatomical landmarks + proportional cun measurement.
- Evidence: see above; point specificity largely unproven.
- Safety: as above.
- Dataset priority: all 361 + 48 extra = the core build. Starter set has 41 classical/extra.

### 2. Auricular (ear) — Nogier + Chinese ear
- Origin: Chinese ear lore + Paul Nogier, France, 1950s (inverted-foetus somatotopic map, 1957).
- Count: charts vary; ~90–200 named ear points/zones depending on school (Chinese standard vs Nogier vs Battle Acupuncture/NADA 5-point protocol).
- Naming: descriptive organ/zone names (Shenmen, Point Zero, Lung, Liver), some coded charts.
- Body map: microsystem — whole body projected on outer ear.
- Evidence: auricular therapy for pain meta-analysis (13 RCTs, n=806) significant vs sham/control, acupressure strongest, but few sham-controlled trials; large RCTs needed. https://pmc.ncbi.nlm.nih.gov/articles/PMC4140110/
- Safety: ear infection/perichondritis risk with needles/seeds left too long; seeds/pellets lower risk.
- Priority: Shenmen, Zero, Sympathetic, Lung, Liver, Kidney, NADA five.

### 3. Scalp acupuncture
- Origin: China since ~1970 (Jiao Shunfa motor/sensory zones projecting cortex), Japanese/other schools; WHO international standard lines 1991.
- Count: **14 WHO standard lines MS1–MS14** defined between classical points; Jiao system ~19 zones; multiple competing schools.
- Naming: MS codes + pinyin/English line names (Middle Line of Forehead), or functional zone names (motor area).
- Body map: lines/zones on scalp, claimed cortical projection.
- Evidence: reviews for post-stroke hemiparesis/spasticity report benefit vs rehab alone, low certainty, weak methods, mostly China trials, little sham control. https://pmc.ncbi.nlm.nih.gov/articles/PMC9389219/
- Safety: practitioner-only needling; scalp bleeding, infection.
- Priority: document lines as lines (not points) — card type must differ.

### 4. Korean hand (Koryo / Sooji Chim)
- Origin: Tae-Woo Yoo, South Korea, 1971.
- Count: sources differ — ~345 to 404 reflex points, 14 micro-meridians on hands (flag the discrepancy, don't pick silently).
- Naming: letter-number codes by micro-meridian (K-K9, K-D2, A12…).
- Body map: hand as homunculus/microsystem; middle finger = head/spine axis in common charts.
- Evidence: small trials, mostly postoperative nausea (K-K9 pellet/plaster), chronic low back pain quasi-experimental; concept needs scientific evidence per commentators. https://pubmed.ncbi.nlm.nih.gov/15314467/
- Safety: noninvasive pellets/plasters low risk; hand needling practitioner-only.
- Also Korean **Saam** acupuncture: 4-point tonify/sedate prescriptions from five transport points — a point-selection method, not a new map.

### 5. Japanese — shiatsu tsubo, anma, Sotai
- Origin: shiatsu codified early 20th c. (Tokujiro Namikoshi; Masunaga Zen shiatsu meridian extensions), from anma + tuina.
- Count: practitioners trained in **150+ pressure points (tsubo/keiketsu)** — largely the classical Chinese points plus Masunaga extended meridians; not a separate point universe.
- Naming: Japanese readings of Chinese names + tsubo terminology.
- Body map: meridian lines pressed in sequence, sustained thumb/palm pressure.
- Evidence: shiatsu evidence insufficient quantity/quality (9 studies in Robinson 2011); acupressure evidence stronger. https://pubmed.ncbi.nlm.nih.gov/21982157/
- **Sotai (Sotai-ho)**: Keizo Hashimoto (1897–1993), movement therapy — move toward comfort against gentle resistance, release on exhale. NOT a point system; include as adjacent modality, no points dataset. Evidence: anecdotal/practitioner literature, no robust trials found.
- Safety: generally low risk; avoid strong pressure in pregnancy points, osteoporosis, recent surgery.

### 6. Ayurvedic marma (+ South Indian varmam)
- Origin: India, Sushruta Samhita Sharira Sthana ch. 6; Charaka, Ashtanga Hridaya.
- Count: **107 marma** (Ayurvedic texts; 108 in Tamil/Kerala varmam traditions — keep both, labelled). Classified by tissue (muscle 11, vessel 41, ligament 27, bone 8, joint 20), region, and injury prognosis (19 rapidly fatal, 33 fatal after interval, 3 fatal on weapon removal, 44 disabling, 8 painful). Trimarma: heart, bladder, head.
- Naming: Sanskrit names (Sthapani, Adhipati, Hridaya, Nabhi, Talahridaya, Kshipra), size in anguli (finger-breadths).
- Body map: vital confluence points where muscle/vessel/ligament/bone/joint meet; originally injury/surgery knowledge, therapeutic pressing developed later (incl. kalaripayattu).
- Evidence: comparative/historical literature solid; clinical marma-therapy evidence sparse (pilots, case reports). https://pmc.ncbi.nlm.nih.gov/articles/PMC10382659/
- Safety: classical texts themselves warn these are vulnerable sites — never strong pressure/needling on vital marmas; educational only.
- Priority: all 107 with classification fields (tissue, region, prognosis class) — card needs those fields.

### 7. Thai sen lines (Nuad Thai)
- Origin: Thailand, Wat Pho inscriptions / royal medical texts, Ayurvedic + Chinese + indigenous roots.
- Count: **10 main sen lines (Sen Sib / Sen Prathan Sib)** of a traditional 72,000; ~150 major signal points in court-style Thai massage.
- Naming: Thai/Pali names (Ida, Pingala, Sushumna, Kalathari, Sahasrangsi, Dwari, Chandhabhusang, Rujam, Sukuman, Sikhini — spellings vary).
- Body map: lines pressed rhythmically along limbs/torso + passive stretching; lines, not discrete points, are primary.
- Evidence: Thai massage trials show pain/flexibility/strength signals in some conditions; sen-line theory itself untested. https://pubmed.ncbi.nlm.nih.gov/25892379/ and https://pmc.ncbi.nlm.nih.gov/articles/PMC5934701/
- Safety: stretching/artery-occlusion steps need trained practitioners; pregnancy, osteoporosis, joint replacement cautions.

### 8. Reflexology (foot/hand/ear zones)
- Origin: William Fitzgerald zone therapy 1917 (10 longitudinal zones), Eunice Ingham foot charts 1938; older Egyptian/Chinese antecedents claimed.
- Count: chart-dependent organ zones (~60+ labelled areas on common foot charts); Ingham/Marquardt/Chinese charts disagree.
- Naming: organ names assigned to foot areas (pituitary = big toe pad, solar plexus = ball/arch junction, spine = inner arch).
- Body map: microsystem chart, toes=head, ball=chest, arch=abdomen, heel=pelvis.
- Evidence: systematic review — no evidence for specific effect in any condition except possibly MS urinary symptoms; routine provision not recommended (Wang 2008). Later sleep meta-analysis positive but low quality. Relaxation/comfort plausible, organ-map claims unproven. https://pubmed.ncbi.nlm.nih.gov/18489444/
- Safety: low risk generally; caution DVT, diabetic foot neuropathy/ulcers, pregnancy claims.

### 9. Myofascial trigger points (Travell & Simons)
- Origin: Janet Travell & David Simons, USA, Trigger Point Manual 1983 (3rd ed. 2019).
- Count: per-muscle points, hundreds mapped across ~150 muscles; not a fixed total.
- Naming: muscle + location (upper trapezius MTrP), referred-pain pattern is the signature.
- Body map: palpable tender nodule in taut muscle band; diagnosis by palpation criteria (taut band, hypersensitive spot, referred pain — 2018 Delphi consensus).
- Evidence: inter-rater reliability only moderate (kappa ~0.45); diagnostic criteria historically variable (19 criteria in Tough 2007); underlying integrated hypothesis contested; manual pressure/dry needling short-term pain relief low-moderate certainty. https://pubmed.ncbi.nlm.nih.gov/17314589/
- Safety: dry needling practitioner-only (pneumothorax risk near chest/neck); pressure generally low risk, avoid over vessels/nerves, anticoagulant caution for needling.

### 10. Osteopathic Chapman reflex points
- Origin: Frank Chapman DO, early 1900s USA; published by Owens/Chapman.
- Count: paired anterior/posterior points per organ/system (charts list dozens; no single canonical total).
- Naming: organ-named (anterior lung points 3rd/4th intercostal spaces by sternum).
- Body map: fascial gangliform nodules claimed to reflect visceral dysfunction by dermatome; anterior = diagnosis, posterior = treatment in tradition.
- Evidence: minimal peer-reviewed research, largely anecdotal, no biopsy confirmation; taught in osteopathic curricula. StatPearls states this plainly. https://www.ncbi.nlm.nih.gov/books/NBK558953/
- Safety: pressure low risk; main risk is diagnostic overclaim — never present as diagnosis.

### Also to catalogue (next passes)
- Chinese extra points beyond WHO 48 (hundreds in later texts), abdominal acupuncture (Bo), wrist-ankle acupuncture, electroacupuncture/laser point stimulation (methods, not maps), moxibustion points, cupping/gua sha zones, tuina points, Tibetan / Mongolian point traditions, Unani, Siddha varmam (108), Kalari marma, Hawaiian lomilomi pressure, Native American / First Nations practices (only with proper sourcing and cultural care), chiropractic / applied kinesiology neurolymphatic & neurovascular points (Bennett), Bowen, Jin Shin Jyutsu safety energy locks (26 pairs), EFT tapping points (derivative), dry needling points (= trigger points), battlefield acupuncture (auricular protocol).

## Dataset design implications (for cards)
Point cards differ from remedy cards. Required fields: code, names (pinyin/English/characters or Sanskrit/Thai/Japanese), system, channel/line/zone, anatomical location (descriptive), body-map coordinates for diagram (front/back/ear/hand/foot/scalp view + x/y), traditional uses, evidence notes + tier, cautions, safety flag, sources. Line systems (sen, scalp, meridians) need line/path records, microsystems need inset maps (ear/hand/foot), marma needs classification fields, trigger points need referred-pain pattern field, Chapman needs anterior/posterior pair field.

## Starter dataset
`starter-points.jsonl` — 58 records: 41 Chinese classical/extra, 3 auricular, 2 Korean hand, 6 marma, 2 reflexology, 1 trigger point, 1 Chapman, 1 Thai sen, 1 shiatsu tsubo. All sources verified URLs above; no needling instructions.

## Gaps / next attack order
1. Full 361 + 48 extra Chinese points with WHO locations (needs WHO location standard text access — licensing check).
2. Auricular standard chart reconciliation (Chinese vs Nogier vs NADA).
3. All 107 marma with classifications; varmam 108 separately.
4. Sen Sib line paths + 150 signal points (Thai sources, translation).
5. Trigger points per muscle with referred patterns (Travell manual is copyrighted — summarise, don't copy charts).
6. Body-map coordinate system + diagram assets per view.
7. Point-specific evidence grading per point (most will honestly be "traditional / no point-specific trials").
