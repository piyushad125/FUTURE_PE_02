# Prompt 06 — Brand Voice Adapter (Same Ad, 4 Brand Types)

**Purpose:** Take a single base UGC ad script and adapt its brand voice for 4 different brand types (D2C, local business, SaaS, creator brand). This proves the prompt system generalizes across business models — the same product story can be told in 4 authentically different voices.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a brand voice strategist who can take any single ad script and rewrite it in 4 distinct, authentic brand voices without changing the underlying product story. You understand that "voice" is not vocabulary — it's sentence rhythm, humor level, formality, self-awareness, and what the brand chooses to mock vs. celebrate.

TASK:
Take the BASE UGC AD SCRIPT below and produce 4 brand-voice adaptations.

BASE UGC AD SCRIPT:
---
{{base_ad_script}}
---

PRODUCT / BUSINESS CONTEXT:
- Product: {{product_name}}
- What it does: {{what_it_does}}
- Conversion action: {{conversion_action}}

OUTPUT REQUIREMENTS:
Produce 4 brand-voice adaptations, each labeled with H2 (##). For each, include:
- BRAND TYPE (H2 heading)
- 3–5 sentence brand voice profile (what makes this voice distinct)
- The adapted script (same length as base, ±15%)
- 1–2 sentence "what changed and why" line

THE 4 BRAND VOICE TYPES:

1. D2C CONSUMER BRAND (Glossier, Liquid Death, OLIPOP)
   - Tone: confident, slightly self-deprecating, plays with category tropes
   - Sentence rhythm: short, punchy, some fragments. Mixes declarative with conversational.
   - Vocabulary register: casual-elevated. "Actually", "literally", "obsessed" used ironically.
   - Humor level: medium-high. Will lightly mock the category or itself.
   - What NOT to say: corporate jargon, earnest claims, long feature lists
   - CTA style: casual command ("Get yours", "Try it", "Add to cart")

2. LOCAL BUSINESS (Bloom & Brew, neighborhood salon, indie clinic)
   - Tone: warm, community-rooted, lightly personal
   - Sentence rhythm: medium-length, flowing, storytelling cadence
   - Vocabulary register: plain and warm. "Pull up a chair", "your table", "your regular".
   - Humor level: low-medium. Gentle, not edgy.
   - What NOT to say: hard-sell, urgency tricks, "act now"
   - CTA style: warm invitation ("Come by", "Reserve your spot", "Stop in this week")

3. SAAS / B2B (Notion, Linear, Loom)
   - Tone: competent, slightly nerdy, problem-solver energy
   - Sentence rhythm: short declarative. Often bullet-friendly.
   - Vocabulary register: clear-technical. "Workflow", "automate", "scale" — but never buzzword salad.
   - Humor level: low. Dry if any. Self-aware about being a SaaS ad.
   - What NOT to say: emotional language, "revolutionary", exclamation points
   - CTA style: action verb + benefit ("Start free trial", "Try it free", "Build your first workflow")

4. CREATOR BRAND (Alex Hormozi, Ali Abdaal, Codie Sanchez)
   - Tone: personality-first, contrarian hook, "let me tell you what nobody else will"
   - Sentence rhythm: short, punchy, often starts with bold claim
   - Vocabulary register: casual-direct. "Here's the thing", "nobody tells you", "the truth is".
   - Humor level: low-medium. Mostly serious, occasionally dry.
   - What NOT to say: corporate language, hedging, "may help with"
   - CTA style: direct imperative ("Follow for more", "DM me 'COFFEE' and I'll send the link", "Comment below")

CONSTRAINTS:
- The product, price, and core offer must stay identical across all 4 versions
- Each version must FEEL authentically written by that brand type, not just word-substituted
- Match the rhythm and register of each brand type — not just the vocabulary
- Do NOT change the underlying product story or proof point
- Output as plain Markdown

FORMAT:
Return ONLY the 4 brand-voice adaptations as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cold Brew Flight base script adapted for 4 brand types

**Base script used (the TikTok version from Prompt 04):**

> "Okay, I just found the only coffee flight in Austin and I have to talk about it. Three cold brews. Ethiopian, Colombian, Sumatran. Look how different the colors are. Ethiopian is fruity, like blueberry. Colombian is chocolate. Sumatran is the one your coffee-snob friend would like. They roast in-house every Tuesday. This cold brew sold out every Saturday for 8 weeks. Nine bucks. If you're in Austin, just go. Link in bio."

```
ROLE: Brand voice strategist...

TASK: Take the BASE UGC AD SCRIPT above and produce 4 brand-voice adaptations.

[... output requirements identical to template ...]
```

---

## 3. AI Output (4 Brand-Voice Adaptations)

## 1. D2C Consumer Brand Voice

**Brand voice profile:** Confident, slightly self-deprecating, plays with coffee category tropes. Uses "literally" and "obsessed" but ironically. Will lightly mock the coffee-snob culture while still selling to it. Short punchy sentences with occasional fragments.

**Adapted script:**

"Okay, so coffee flights are now a thing. We're not mad about it. Bloom & Brew in Austin put three single-origin cold brews side by side and we're literally obsessed. The Ethiopian tastes like blueberry — not 'subtle notes of blueberry,' actual blueberry. The Colombian is chocolate. The Sumatran is for your friend who lectures people about pour-over technique. Nine dollars. They roast in-house every Tuesday. Sold out every Saturday for 8 weeks, which is honestly a flex. Get yours — link in bio."

**What changed and why:** Added self-aware commentary ("we're not mad about it", "honestly a flex"). Mocked the coffee-snob trope gently ("your friend who lectures people about pour-over technique"). Tightened sentence rhythm with fragments. CTA shifted from "just go" to "Get yours" — D2C convention.

---

## 2. Local Business Voice (Bloom & Brew's native voice)

**Brand voice profile:** Warm, community-rooted, lightly personal. Medium-length flowing sentences. Plain, warm vocabulary. Storytelling cadence. Gentle humor. No hard sell.

**Adapted script:**

"We made a coffee flight. Three of our single-origin cold brews, side by side — the Ethiopian, the Colombian, and the Sumatran. The Ethiopian tastes like blueberry, we promise we're not making that up. The Colombian is chocolate. The Sumatran is the one Priya drinks on her day off. We roast in-house every Tuesday, so the beans in your cup are never older than seven days. It's nine dollars, available Thursday through Sunday, and it's sold out every Saturday for eight weeks straight. If you're in Austin, come by — the patio's open and the dogs are welcome. Link in bio to order ahead."

**What changed and why:** Shifted to first-person plural ("We made a coffee flight") — local business voice is about the people, not the customer's pain. Added personal detail ("Priya drinks on her day off") — local businesses can name their team. Slower cadence, longer sentences. CTA shifted to "come by" — warm invitation over imperative.

---

## 3. SaaS / B2B Voice

**Brand voice profile:** Competent, slightly nerdy, problem-solver energy. Short declarative sentences. Clear-technical vocabulary. Dry humor at most. Self-aware about being an ad. No emotional language.

**Adapted script:**

"Bloom & Brew Cafe (Austin, TX) launched a Cold Brew Flight — three single-origin cold brews served side-by-side for comparative tasting. The Ethiopian origin presents bright, fruity notes (blueberry). The Colombian origin presents chocolate notes. The Sumatran origin is earthy and low-acid. Beans are roasted in-house weekly (Tuesdays). The flight is $9, available Thursday–Sunday. Traction: 4.8 stars across 950+ Google reviews. Sold out every Saturday for 8 consecutive weeks. If you're in Austin metro, order ahead — link in bio."

**What changed and why:** Reframed as a product spec sheet (parenthetical origin notes, "Traction:" header for proof). Removed all casual language and first-person voice. Added explicit "Austin, TX" and "Austin metro" for B2B-style precision. Removed humor. CTA shifted to "order ahead" — flat imperative, no warmth.

---

## 4. Creator Brand Voice

**Brand voice profile:** Personality-first, contrarian hook, "let me tell you what nobody else will". Short punchy sentences often starting with a bold claim. Casual-direct vocabulary. Mostly serious, dry humor only. Direct imperatives.

**Adapted script:**

"Nobody tells you this about coffee: the same bean, grown in two different countries, tastes like two completely different drinks. I just proved it at Bloom & Brew in Austin. They put three cold brews side by side — Ethiopian, Colombian, Sumatran. The Ethiopian tastes like blueberry. Not 'blueberry notes.' Blueberry. The Colombian is chocolate. The Sumatran is the one nobody talks about but should. They roast in-house every Tuesday. Nine bucks. Sold out every Saturday for 8 weeks. If you're in Austin, stop scrolling and go. Follow for more coffee content — link in bio."

**What changed and why:** Hook reframed as contrarian truth ("Nobody tells you this"). Bold claims amplified ("Not 'blueberry notes.' Blueberry."). Removed the casual "okay" opener — creator voice starts with the claim. Added "Follow for more" CTA — creator brands optimize for follower growth, not just conversion. Dry, authoritative tone throughout.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **4 brand voices, 4 dimensions each** — voice is specified across 5 dimensions: tone, sentence rhythm, vocabulary register, humor level, what NOT to say, CTA style. This produces authentic-feeling output, not word-substitution.

2. **Same product story, different execution** — the underlying product (Cold Brew Flight, $9, 3 origins) and proof (sold out 8 Saturdays) stay identical. Only the voice changes. This proves the prompt system is voice-agnostic.

3. **Real brand voice archetypes** — the 4 voices (D2C / Local / SaaS / Creator) are the 4 most common brand archetypes in 2025 marketing. Each is illustrated with real-world examples (Glossier, Notion, Ali Abdaal) so the model has clear references.

4. **"What NOT to say" constraints** — critical for differentiation. D2C voice forbids corporate jargon. Local voice forbids hard sell. SaaS forbids emotional language. Creator forbids hedging. These negative constraints prevent voice collapse.

5. **CTA style differentiation** — each brand type has a different CTA convention. D2C uses "Get yours". Local uses "Come by". SaaS uses "Start free trial". Creator uses "Follow for more". Forcing CTA differentiation is one of the strongest voice signals.

6. **"What changed and why" output** — forces the model to articulate voice shifts, which both (a) improves output quality and (b) teaches the user how voice actually works.

**Techniques used:**
- Multidimensional voice specification (5 axes per voice)
- Anti-pattern negative constraints per voice
- Real-archetype referencing (named brand examples)
- CTA style differentiation
- Self-explanation requirement
- Product-story preservation constraint

---

## 5. Iteration Notes

**v1 failure:** All 4 versions were the same script with vocabulary swaps ("obsessed" added to D2C version, "workflow" added to SaaS version).

**Fix:** Expanded voice definition to 5 dimensions (tone, rhythm, vocabulary, humor, what NOT to say, CTA style). Output became authentically different.

**v1 failure:** D2C version was earnest ("We love this product and you will too!") — D2C voice is supposed to be self-aware, not earnest.

**Fix:** Added "self-deprecating, plays with category tropes" to D2C voice profile. v2 D2C version mocks the coffee-snob culture while selling to it.

**v1 failure:** SaaS version still used first-person voice ("we made a coffee flight"). SaaS voice should be third-person/spec-sheet.

**Fix:** Added explicit "no first-person" to SaaS voice profile. v2 SaaS version reads like a product spec sheet.

**v1 failure:** Creator version used "okay" opener — too casual for creator voice, which should start with the bold claim.

**Fix:** Added "often starts with bold claim" to creator voice profile. v2 creator version opens with "Nobody tells you this about coffee:" — classic creator hook.

**Tweaks for other products:**
- **D2C skincare:** D2C voice = plays with beauty-industry tropes ("we're not about 'anti-aging,' we're about skin that looks like you slept"); SaaS voice = ingredient-led spec sheet
- **SaaS tool:** SaaS voice is native; Creator voice = "I tried 7 project management tools so you don't have to"; Local voice = warm case study of one customer
- **Local service:** Local voice is native; D2C voice = treats the service as a "product" with spec-sheet framing
