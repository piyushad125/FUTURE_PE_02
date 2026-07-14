# Prompt 02 — Hook Generator (Multiple Hooks for Same Product)

**Purpose:** Generate 5+ scroll-stopping hooks for the same product. Hooks are the most important part of a short-form ad — if the first 1.5 seconds don't grab the viewer, the rest doesn't matter. This prompt produces hook variations across 5 psychological angles so you can A/B test which angle converts best for your audience.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a short-form video hook specialist. You've studied 10,000+ viral Reels and TikToks and reverse-engineered the 5 hook patterns that consistently stop the scroll. You understand that "good hook" doesn't mean "clever" — it means "the viewer can't NOT keep watching".

TASK:
Generate 5 scroll-stopping hooks for {{product_or_business}}. Each hook must use a DIFFERENT psychological angle, so the brand can A/B test which angle converts best with their audience.

PRODUCT / BUSINESS CONTEXT:
- Product: {{product_name}}
- Category: {{category}}
- What it does: {{what_it_does}} (1 sentence, plain language)
- Target audience: {{target_audience}}
- The #1 problem it solves: {{problem_solved}}
- The #1 reason people love it: {{love_reason}}
- Specific proof point: {{proof_point}}
- Platform: {{platform}}
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Generate exactly 5 hooks, each using a different angle from the list below. For each hook, produce:
- HOOK NUMBER + ANGLE NAME (H2 heading)
- THE HOOK (1–2 sentences, ≤25 words total, spoken pace)
- VISUAL DIRECTION (1 line — what we see in the first 1.5 seconds)
- WHY IT WORKS (1–2 sentences — the psychology)
- EXPECTED AUDIENCE FIT (1 line — who this hook resonates with most)

THE 5 HOOK ANGLES:

1. PATTERN INTERRUPT
   - A surprising claim or unexpected visual that breaks the viewer's expectation
   - Example structure: "I just discovered [unexpected thing] and I'm mad I didn't know sooner."
   - Best for: products in crowded categories where the viewer thinks they've seen it all

2. SPECIFIC NUMBER / DATA
   - Lead with a specific number that creates curiosity
   - Example structure: "[Number] of [things] in [unexpected place/timeframe]."
   - Best for: products with quantifiable proof points (sales count, ratings, time saved)

3. RELATABLE PAIN (NEGATIVE)
   - Name the viewer's pain in their own language, mirroring how they actually complain about it
   - Example structure: "If you also [specific annoying thing], don't scroll."
   - Best for: problem-solution products where the pain is universally felt

4. TRANSFORMATION TEASE
   - Show the "after" state first, then tease that you'll show how to get there
   - Example structure: "I went from [bad state] to [good state] in [time]. Here's the thing that did it."
   - Best for: products with visible before/after (skincare, fitness, home, hair)

5. AUTHORITY / INSIDER
   - Position the speaker as someone with insider knowledge the viewer doesn't have
   - Example structure: "I've been a [expert role] for [X] years. This is the [product type] I actually recommend."
   - Best for: high-consideration products where trust is the conversion barrier

CONSTRAINTS:
- Each hook must be ≤25 words (short enough to speak in 1.5 seconds)
- Hooks must NOT overlap angles (each must use a clearly different psychological lever)
- No generic openers: "Hey guys", "So I recently", "Are you tired of", "Let me tell you about" — all banned
- No marketing language: "introducing", "revolutionary", "game-changing"
- Each hook must reference the product OR the problem in the first 5 words (no abstract setup)
- Output as plain Markdown with H2 headings

FORMAT:
Return ONLY the 5 hooks as Markdown, each with its H2 heading and supporting details.
```

---

## 2. Filled-in Version — Bloom & Brew Cold Brew Flight

```
ROLE: Short-form video hook specialist, 10,000+ viral Reels studied...

TASK: Generate 5 scroll-stopping hooks for Bloom & Brew Cold Brew Flight. Each using a different psychological angle for A/B testing.

PRODUCT / BUSINESS CONTEXT:
- Product: Bloom & Brew Cold Brew Flight (3 x 4oz single-origin cold brews, side-by-side)
- Category: Local cafe — specialty coffee
- What it does: Lets you taste 3 single-origin cold brews side-by-side (Ethiopian, Colombian, Sumatran)
- Target audience: 25–40 year-old Austin professionals who care about coffee quality
- Problem solved: "I want to understand specialty coffee but I don't want to be a snob about it"
- Love reason: "Fastest coffee education — 3 sips, 3 origins, 60 seconds"
- Proof point: 4.8 stars / 950+ reviews; sold out every Saturday for 8 weeks
- Platform: Instagram Reels
- Tone: casual-authentic, low-key, friend-recommending-to-friend

[... output requirements identical to template ...]
```

---

## 3. AI Output (5 Hooks for Bloom & Brew Cold Brew Flight)

## Hook 1 — Pattern Interrupt

**THE HOOK:** "I just found the only coffee flight in Austin and I'm not telling you where."

**VISUAL DIRECTION:** Close-up of three differently-colored cold brew glasses on a wooden bar. Hand reaches in, picks one up. Quick cut before revealing location.

**WHY IT WORKS:** Specificity ("only coffee flight in Austin") + withholding ("not telling you where") creates an information gap the viewer MUST close by watching. The "not telling" line is the pattern interrupt — most ads immediately reveal everything.

**EXPECTED AUDIENCE FIT:** Austin locals 25–40 who pride themselves on knowing the city's hidden spots. The "I'm not telling" challenges them to prove they can find it.

---

## Hook 2 — Specific Number / Data

**THE HOOK:** "Three cold brews. Three countries. Nine dollars. Austin."

**VISUAL DIRECTION:** Three glasses slide into frame one at a time, each labeled in fast-cut text: "ETHIOPIA" → "COLOMBIA" → "SUMATRA". Then "$9" appears.

**WHY IT WORKS:** Pure data, no fluff. The "three countries" detail creates immediate curiosity (most cold brew drinkers don't know cold brew varies by origin). The "$9" anchors price upfront — disqualifies non-buyers early, qualifies buyers early. "Austin" triggers local relevance for the algorithm.

**EXPECTED AUDIENCE FIT:** Coffee nerds and analytical buyers who respond to data over emotion. Will underperform with casual coffee drinkers.

---

## Hook 3 — Relatable Pain (Negative)

**THE HOOK:** "If you've ever paid $7 for cold brew that tasted like iced coffee with extra steps, don't scroll."

**VISUAL DIRECTION:** Hand holding a generic to-go cold brew cup from a chain, looking at it skeptically. Quick cut to the Bloom & Brew flight.

**WHY IT WORKS:** Names a pain that real cold brew drinkers have actually felt (paying premium for something that tastes like regular iced coffee). "Don't scroll" is a direct command — works on Reels where the viewer is mid-scroll. The pain is specific enough that non-coffee-people won't self-select, but coffee-people will recognize themselves instantly.

**EXPECTED AUDIENCE FIT:** Cold brew regulars who've been disappointed by chain coffee. Will resonate most with 30–40 year-olds who've been drinking coffee long enough to have an opinion.

---

## Hook 4 — Transformation Tease

**THE HOOK:** "I went from 'coffee is coffee' to 'oh, this one tastes like blueberry' in 60 seconds."

**VISUAL DIRECTION:** Speaker's face, looking genuinely surprised, mid-sip of the Ethiopian cold brew. Then quick cut to the flight.

**WHY IT WORKS:** Shows the transformation (ignorance → insight) and the timeframe (60 seconds). The "tastes like blueberry" detail is the curiosity trigger — most viewers don't believe coffee can taste like blueberry and will keep watching to verify. "I went from X to Y" is a classic transformation structure that signals a story is coming.

**EXPECTED AUDIENCE FIT:** Coffee-curious people who don't yet consider themselves "specialty coffee" people. The 60-second promise lowers the barrier to entry.

---

## Hook 5 — Authority / Insider

**THE HOOK:** "I've been a barista in Austin for 6 years. This is the cold brew I actually drink on my day off."

**VISUAL DIRECTION:** Speaker (clearly a barista — apron, behind a bar) holds up the flight. Authentic, behind-the-counter feel.

**WHY IT WORKS:** Authority anchor (6 years, barista) establishes trust instantly. "On my day off" is the key phrase — it implies the speaker chooses this product when they're not being paid to, which is the highest endorsement in the coffee world. Authority hooks convert best for high-consideration purchases where trust is the barrier.

**EXPECTED AUDIENCE FIT:** Coffee enthusiasts who already trust baristas more than ads. Will outperform other hooks with the 25–35 coffee-nerd segment.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **5 distinct psychological angles** — most hook prompts ask for "10 hook variations" and get 10 variations of the same hook. By forcing 5 different psychological levers (pattern interrupt, data, pain, transformation, authority), the prompt produces hooks that can actually be A/B tested against each other.

2. **≤25 words per hook** — short enough to be spoken in 1.5 seconds. Most LLM hooks run 40+ words, which means the viewer scrolls before the hook lands.

3. **Specific banned openers** — "Hey guys", "So I recently", "Are you tired of" are the holy trinity of bad LLM hooks. Banning them forces specific, pattern-interrupt hooks.

4. **Visual direction required** — hooks are not just words. The visual in the first 1.5 seconds is 50% of the hook. Forcing the model to specify visual direction produces hooks that work as video, not just as text.

5. **"Why it works" + "audience fit" outputs** — these two artifacts turn the prompt from a generator into a learning tool. The user can study the psychology behind each hook and apply it to future campaigns. The audience fit helps decide which hook to test first against which audience segment.

6. **Product/problem reference in first 5 words** — prevents the model from writing abstract setup hooks ("Let me tell you about something amazing that happened to me last week...") that lose viewers before the product appears.

**Techniques used:**
- Multi-angle prompting (5 distinct psychological levers)
- Word-count constraint (≤25 words)
- Anti-pattern negative constraints (banned openers)
- Visual + verbal co-design (visual direction required)
- Self-explanation requirement ("why it works" + "audience fit")
- First-5-words specificity forcing

---

## 5. Iteration Notes

**v1 failure:** All 5 hooks were variations of "Are you tired of bad coffee? Try Bloom & Brew Cold Brew Flight." — same hook, 5 wordings.

**Fix:** Specified 5 distinct psychological angles. Output became genuinely different hooks that can be A/B tested.

**v1 failure:** Hooks were 35–45 words each — too long to land in 1.5 seconds.

**Fix:** Added ≤25 word constraint. Hooks tightened dramatically.

**v1 failure:** No visual direction. Hooks were text-only and the model assumed the user would figure out visuals.

**Fix:** Made "VISUAL DIRECTION" a required field per hook. Output became video-ready, not just text hooks.

**v1 failure:** Authority hook said "I'm a coffee expert and I recommend this." — vague authority.

**Fix:** Constrained authority hook to use specific expert role + timeframe ("I've been a [expert role] for [X] years"). v2 hook: "I've been a barista in Austin for 6 years. This is the cold brew I actually drink on my day off." — specific, credible.

**Tweaks for other industries:**
- **D2C skincare:** Transformation tease works best (visible before/after); authority = dermatologist
- **SaaS:** Data hook + authority hook outperform others (analytical audience)
- **Local service business (salon, dentist):** Pain hook + authority hook work best (trust-driven conversion)
- **Creator brand:** Pattern interrupt + transformation tease (personality-driven audience)
