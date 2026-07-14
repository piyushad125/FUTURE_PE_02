# Prompt 01 — UGC Ad Script Generator

**Purpose:** Generate authentic-feeling UGC (User-Generated Content) short-form video ad scripts. UGC ads look like real people reviewing or using a product — not like ads. The script must read as something a real person would say to their phone camera, not as a copywriter's ad.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a UGC ad creative director who has scripted 500+ short-form ads that have collectively driven over $20M in tracked revenue. You've worked with D2C brands, local businesses, and SaaS companies. You understand that UGC ads do NOT sound like ads — they sound like a friend recommending something. The script must feel authentic on the first read, not "ad-pretty".

TASK:
Write a UGC-style short-form video ad script for {{product_or_business}}. The ad will run on {{platform}} and must convert {{target_audience}} into {{conversion_action}}.

PRODUCT / BUSINESS CONTEXT:
- Product or business name: {{product_name}}
- Category: {{category}} (e.g., D2C skincare, local cafe, SaaS tool, creator brand)
- Price point: {{price}}
- What it does (1 sentence, plain language): {{what_it_does}}
- Who it's for: {{target_audience}}
- The #1 problem it solves: {{problem_solved}}
- The #1 reason people love it: {{love_reason}}
- 1 specific proof point: {{proof_point}} (e.g., "4.8 stars / 2,000+ reviews", "sold out 3x in 2024", "used by 12,000+ customers")
- Conversion action: {{conversion_action}} (e.g., "Tap to shop", "Book a table", "Start free trial")
- Platform: {{platform}} (Instagram Reels / TikTok / YouTube Shorts / Facebook Reels)
- Tone: {{tone_descriptor}} (e.g., casual-authentic, excited-bestie, low-key-recommendation, problem-solver)
- Length target: {{length_seconds}} seconds (typically 15, 30, or 45)

OUTPUT REQUIREMENTS:
Produce the following script structure. Use the format below.

SCRIPT FORMAT:
For each shot, write:

SHOT [number] — [duration] seconds
VISUAL: [what we see — be specific, e.g., "close-up of product on bathroom counter, hand reaches in"]
VOICEOVER / ON-SCREEN TEXT: [exact words spoken OR shown as text overlay]
CAPTION: [on-screen text if any — separate from voiceover]

SCRIPT STRUCTURE (must include all 5 beats):

1. HOOK (0–3 seconds)
   - Goal: stop the scroll. The first 1.5 seconds determine if the viewer stays.
   - Must be pattern-interrupt: unexpected visual, bold claim, question, or "I was today years old" moment
   - Must NOT start with "Hey guys" or "So I recently" — these kill watch-through

2. PROBLEM (3–8 seconds)
   - Name the viewer's pain in their own language
   - Show, don't tell — visual demonstration of the problem beats talking about it

3. SOLUTION REVEAL (8–15 seconds)
   - Introduce the product as the answer
   - 1 key feature shown visually, not listed verbally
   - Optional: founder or "person like you" demo

4. PROOF / TRANSFORMATION (15–25 seconds)
   - Before/after, testimonial snippet, or specific result
   - Use the proof point provided in context
   - This is the "okay I'm interested" moment

5. CTA (last 3–5 seconds)
   - Tell the viewer exactly what to do next
   - Use the conversion action verb
   - Make it feel like an invitation, not a sales pitch

CONSTRAINTS:
- Word count must match the length target (≈2.5 words per second of video)
- Voiceover must sound SPOKEN, not written — use contractions, fragments, casual rhythm
- Do NOT use marketing language: "introducing", "revolutionary", "game-changing", "exclusive offer"
- Do NOT use the phrase "I've been using this for..." — overused and unbelievable
- Hook must be specific (not "Are you tired of...?") — specific hooks outperform generic 3:1
- Show the product in the first 3 seconds — don't build mystery, it kills watch-through
- Output as plain text using the SHOT format above

FORMAT:
Return ONLY the script as plain text. No preamble, no explanations.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe Cold Brew Launch

```
ROLE: UGC ad creative director, 500+ scripts, $20M+ tracked revenue...

TASK: Write a UGC-style short-form video ad script for Bloom & Brew Cafe's new Cold Brew Flight. The ad will run on Instagram Reels and must convert 25-40 year-old Austin professionals into "Order Online" for in-store pickup.

PRODUCT / BUSINESS CONTEXT:
- Product: Bloom & Brew Cold Brew Flight (3 x 4oz single-origin cold brews, served side-by-side)
- Category: Local cafe — new product launch
- Price: $9.00 per flight (Thursday–Sunday only)
- What it does: Lets you taste three single-origin cold brews (Ethiopian / Colombian / Sumatran) side-by-side
- Who it's for: 25-40 year-old Austin professionals who care about coffee quality
- #1 problem it solves: "I want to understand specialty coffee but I don't want to be a snob about it"
- #1 reason people love it: "It's the fastest coffee education you'll ever get — 3 sips, 3 origins, 60 seconds"
- Proof point: 4.8 stars across 950+ Google reviews; Cold Brew Flight has sold out every Saturday since launch (8 weeks)
- Conversion action: "Order Online for pickup"
- Platform: Instagram Reels
- Tone: casual-authentic, low-key, friend-recommending-to-friend
- Length: 30 seconds

OUTPUT REQUIREMENTS:
[... identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cold Brew Flight — 30s Reel)

```
SHOT 1 — 2.5 seconds
VISUAL: Close-up of three small glasses of cold brew side-by-side on a wooden bar. Hand reaches into frame, picks up the leftmost glass. Quick cut.
VOICEOVER: "I just found the only coffee flight in Austin."
CAPTION: — 

SHOT 2 — 3.5 seconds
VISUAL: Same hand swirls the glass. Light catches the cold brew — visibly different colors across the three glasses (lightest on left, darkest on right).
VOICEOVER: "Three single-origin cold brews. Ethiopian, Colombian, Sumatran. Side by side."
CAPTION: 3 ORIGINS · 1 FLIGHT

SHOT 3 — 4 seconds
VISUAL: Person (mid-30s, casual, looks like a real customer not a model) takes a sip of the leftmost glass. Eyes widen slightly. Nods.
VOICEOVER: "The Ethiopian tastes like blueberry. I'm not making that up."
CAPTION: ETHIOPIAN = BLUEBERRY?

SHOT 4 — 5 seconds
VISUAL: Same person sips the middle glass. Different reaction — quieter, more considered.
VOICEOVER: "The Colombian is chocolate. Like, actual chocolate. The Sumatran is earthy, low-acid, the kind of coffee your dad would like but better."
CAPTION: COLOMBIAN = CHOCOLATE · SUMATRAN = EARTHY

SHOT 5 — 6 seconds
VISUAL: Quick montage — barista pouring cold brew from tap, the cafe patio with dogs, the "Tuesday Roast" sign on the wall.
VOICEOVER: "Bloom & Brew roasts in-house every Tuesday. This cold brew? Thursday through Sunday only. Sold out every Saturday for 8 weeks straight."
CAPTION: THU–SUN ONLY · SOLD OUT 8 SATURDAYS

SHOT 6 — 5 seconds
VISUAL: Person holds up the empty flight tray, smiles, points to the cafe address lower-third.
VOICEOVER: "Nine dollars. Three origins. Order ahead, skip the line. East Austin, South Congress."
CAPTION: $9 · ORDER AHEAD · EAST AUSTIN

SHOT 7 — 4 seconds
VISUAL: Bloom & Brew logo on screen. "Order Online" button mockup.
VOICEOVER: "Link in bio. They open at 7am Thursday."
CAPTION: ORDER ONLINE · LINK IN BIO
```

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **Shot-by-shot format with VISUAL / VOICEOVER / CAPTION separation** — most UGC script prompts produce paragraphs of voiceover. Real video ads are shot-listed. This format forces the model to think cinematically — what we SEE matters as much as what we HEAR.

2. **5-beat structure (Hook → Problem → Solution → Proof → CTA)** — this is the canonical high-converting short-form ad structure. Each beat has a specific job. Without explicit beat structure, models produce rambling 30-second monologues.

3. **Word count tied to length target (2.5 words/sec)** — most prompts ask for "a 30-second script" without specifying word count. The model then produces 80 words (which would take 35–40 seconds to speak at a natural pace) or 40 words (which feels slow). 2.5 words/sec is the natural spoken pace.

4. **Hook anti-patterns explicitly banned** — "Hey guys", "So I recently", "Are you tired of" are the three most common LLM hook defaults. They kill watch-through in the first 1.5 seconds. Banning them forces the model to write specific, pattern-interrupt hooks.

5. **"Show the product in first 3 seconds"** — most LLM scripts build mystery ("you won't believe what I found..."). Mystery-building works in long-form but kills short-form. Showing the product immediately is the #1 short-form best practice.

6. **Spoken-language constraint** — voiceover must use contractions, fragments, casual rhythm. Without this, models write voiceover as if it's print copy. Read aloud, it sounds like a textbook.

7. **Marketing-language ban** — "introducing", "revolutionary", "game-changing" are LLM defaults. Banning them produces scripts that sound like a friend, not a copywriter.

**Techniques used:**
- Shot-list format (cinematic structure)
- 5-beat narrative arc with explicit beats
- Anti-pattern negative constraints (3 specific banned hooks)
- Pacing math (word count = length × 2.5)
- Spoken-language enforcement
- Marketing-language ban

---

## 5. Iteration Notes

**v1 failure:** Hook was "Are you tired of boring coffee in Austin?" — generic, pattern-matches to thousands of bad ads.

**Fix:** Banned "Are you tired of" as a hook opener. Added "Hook must be specific (not generic) — specific hooks outperform generic 3:1". v2 hook: "I just found the only coffee flight in Austin" — specific, claim-driven, location-anchored.

**v1 failure:** Voiceover was 75 words for a 30-second script. Read aloud, it would take 40+ seconds.

**Fix:** Added pacing math: 2.5 words/sec × 30 sec = 75 words max. Constrained each shot to a duration, forcing the model to budget words against time.

**v1 failure:** Product didn't appear until shot 4. The script tried to "build suspense" — completely wrong for short-form.

**Fix:** Added explicit constraint: "Show the product in the first 3 seconds — don't build mystery, it kills watch-through." v2 shows the cold brew flight in shot 1.

**v1 failure:** Used the phrase "introducing Bloom & Brew's new Cold Brew Flight" in shot 3. Ad-language.

**Fix:** Banned "introducing", "revolutionary", "game-changing", "exclusive offer". v2 reveals the product naturally: "Three single-origin cold brews. Ethiopian, Colombian, Sumatran. Side by side."

**Tweaks for other platforms:**
- **TikTok:** Same structure but looser — TikTok tolerates 5-second hooks (vs. 1.5-sec on Reels). Allow the hook to breathe.
- **YouTube Shorts:** Add a "subscribe" CTA in the last 2 seconds (Reels/TikTok don't need this).
- **Facebook Reels:** Older audience — slow the pace to 2.0 words/sec, simplify the language.
