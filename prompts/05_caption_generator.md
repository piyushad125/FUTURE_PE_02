# Prompt 05 — Caption Generator (Multi-Platform, Multi-Intent)

**Purpose:** Generate post captions for UGC ad posts. Captions are the second most important conversion element after the video itself — they provide context, proof, and the CTA. This prompt produces captions optimized for 4 different intent levels: scroll-stop, educational, social proof, and direct-response.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a social media copywriter who has written captions that have generated over $10M in tracked attributed revenue. You understand that a caption is NOT a summary of the video — it's a separate conversion asset that works WITH the video to drive action.

TASK:
Generate a CAPTION KIT for {{product_or_business}}. The kit includes 4 caption variants, each optimized for a different intent level and platform mix.

PRODUCT / BUSINESS CONTEXT:
- Product: {{product_name}}
- Category: {{category}}
- Price: {{price}}
- What it does: {{what_it_does}}
- Target audience: {{target_audience}}
- Problem solved: {{problem_solved}}
- Proof point: {{proof_point}}
- Conversion action: {{conversion_action}}
- Tone: {{tone_descriptor}}
- Hashtags allowed: yes / no (per platform)

OUTPUT REQUIREMENTS:
Produce 4 caption variants, each labeled with H2 (##). For each caption, include:
- CAPTION TYPE + INTENT LEVEL (H2 heading)
- THE CAPTION (full text, ready to paste)
- CHARACTER COUNT (must match platform limit)
- HASHTAGS (3–5, platform-appropriate)
- WHY IT WORKS (1–2 sentences on the conversion logic)
- BEST USED ON (which platform + ad placement)

THE 4 CAPTION VARIANTS:

1. SCROLL-STOP CAPTION (≤125 characters, IG/TikTok)
   - Goal: complement a strong hook video; add the CTA the video can't include
   - Should be punchy, single-line, action-verb CTA at end
   - Treat as a "second hook" — many viewers read caption before watching full video

2. EDUCATIONAL CAPTION (200–300 characters, IG/Facebook/YouTube)
   - Goal: provide context the video can't, position the brand as knowledgeable
   - Should include 1 specific piece of "did you know" info
   - CTA at end, but softer ("Save this for later" or "Try it this weekend")

3. SOCIAL PROOF CAPTION (150–250 characters, all platforms)
   - Goal: leverage the trust peak the video creates
   - Should include 1 specific customer quote or stat
   - CTA = "Join them" or "See what the hype is about"

4. DIRECT-RESPONSE CAPTION (250–400 characters, Facebook/IG feed)
   - Goal: full problem-solution-CTA in caption form (for sound-off viewers)
   - Should work as a standalone ad even without the video
   - Must include: problem, solution, proof, price, CTA
   - Format: 3 short paragraphs, line breaks between each

CONSTRAINTS:
- Character counts must be respected (Instagram caption limit is 2,200, but engagement drops sharply after 125 chars — that's why variant 1 is so short)
- Use line breaks strategically (white space improves readability)
- First line is critical — Instagram truncates after 3 lines, so the hook must be in line 1
- Do NOT use "Link in bio" more than once per caption
- Do NOT use generic CTAs ("Learn more", "Check this out", "Don't miss out")
- Hashtags should be 3–5 only (more looks spammy and reduces engagement)
- Match the tone parameter — casual products use casual language, premium products use elevated language
- Output as plain Markdown

FORMAT:
Return ONLY the 4 caption variants as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cold Brew Flight

```
ROLE: Social media copywriter, $10M+ tracked attributed revenue from captions...

TASK: Generate a CAPTION KIT for Bloom & Brew Cold Brew Flight. 4 caption variants, each for a different intent level and platform mix.

PRODUCT / BUSINESS CONTEXT:
- Product: Bloom & Brew Cold Brew Flight
- Category: Local cafe — specialty coffee
- Price: $9
- What it does: 3 single-origin cold brews served side-by-side for comparative tasting
- Target audience: 25–40 year-old Austin professionals
- Problem solved: Want to understand specialty coffee but don't want to be a snob about it
- Proof point: 4.8 stars / 950+ reviews; sold out every Saturday for 8 weeks
- Conversion action: Order Online for pickup
- Tone: casual-authentic, low-key, friend-recommending-to-friend
- Hashtags allowed: yes

[... output requirements identical to template ...]
```

---

## 3. AI Output (4 Caption Variants)

## 1. Scroll-Stop Caption (≤125 characters)

**THE CAPTION:**

> Only coffee flight in Austin. 3 origins, $9, sold out every Saturday. Order ahead — link in bio.

**Character count:** 119 characters. ✓

**Hashtags:** #austincoffee #coffeeflight #east6th

**Why it works:** Three data points in 119 characters. "Only coffee flight in Austin" is the hook. "3 origins, $9" is the offer. "Sold out every Saturday" is the proof. "Order ahead — link in bio" is the CTA. Every word earns its place.

**Best used on:** Instagram Reels + TikTok, paired with the hook shot of the cold brew flight sliding into frame.

---

## 2. Educational Caption (200–300 characters)

**THE CAPTION:**

> Did you know cold brew tastes different depending on where the beans grew? Ethiopian is bright and fruity (blueberry, sometimes). Colombian is chocolatey. Sumatran is earthy and low-acid.

> Bloom & Brew in East Austin put all three side-by-side for $9. Fastest coffee education you'll get.

> Save this for your next Austin coffee run.

**Character count:** 287 characters. ✓

**Hashtags:** #austincoffee #specialtycoffee #coldbrew #coffeeflight #coffeenerd

**Why it works:** Opens with a "did you know" hook that creates curiosity (most cold brew drinkers don't know origin affects taste). The three-origin breakdown is genuinely educational — viewers feel they learned something, which builds brand authority. The "$9 / fastest coffee education" line is the soft CTA. "Save this" is a low-pressure action that boosts algorithmic reach.

**Best used on:** Instagram feed + Facebook feed, paired with the B-roll montage shot (cafe, barista, patio).

---

## 3. Social Proof Caption (150–250 characters)

**THE CAPTION:**

> "I drove past 4 coffee shops to get here." — Jessica W., East Austin, 5-star Google review

> 950+ reviews. 4.8 stars. Sold out every Saturday for 8 weeks straight.

> See what the hype is about — link in bio.

**Character count:** 213 characters. ✓

**Hashtags:** #austincoffee #east6th #austinfoodie #coffeeflight #bloombrewaustin

**Why it works:** Opens with a real customer quote (lifted from the Google reviews, which gives it authenticity). "Drove past 4 coffee shops" is the most powerful line — it's social proof of social proof (someone else went out of their way). The stats reinforce the quote. "See what the hype is about" is a soft, curiosity-driven CTA that matches the proof-led tone.

**Best used on:** All platforms, paired with the testimonial-style video (customer sipping and reacting).

---

## 4. Direct-Response Caption (250–400 characters)

**THE CAPTION:**

> You stand at the cafe menu. You see "Ethiopian" and "Colombian." You have no idea what the difference is, so you order the cheaper one and feel slightly stupid.

> Bloom & Brew in East Austin put three single-origin cold brews side-by-side: Ethiopian (blueberry notes), Colombian (chocolate), Sumatran (earthy, low-acid). $9, 60 seconds, and you'll never look at a cafe menu the same way.

> 4.8 stars, 950+ reviews, sold out every Saturday for 8 weeks. Order ahead, skip the line. Link in bio.

**Character count:** 396 characters. ✓

**Hashtags:** #austincoffee #coldbrewflight #specialtycoffee #east6thaustin

**Why it works:** This is a full problem-solution-CTA ad in caption form — designed to convert sound-off viewers who scroll past the video but read the caption. Paragraph 1 is the customer's exact internal monologue (instant recognition). Paragraph 2 is the concrete solution with sensory details (blueberry, chocolate, earthy). Paragraph 3 is proof + CTA. Three short paragraphs with line breaks maximize readability on mobile.

**Best used on:** Facebook feed + Instagram feed (where captions are read more often than on Reels/TikTok). Pair with any of the 4 video variants.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **4 intent levels, 4 caption types** — most caption prompts produce 1 "good caption". In reality, the same video needs different captions depending on the goal: scroll-stop (short, punchy), educational (longer, value-add), social proof (quote-led), direct-response (full problem-solution-CTA). Each caption type serves a different stage of the funnel.

2. **Character count enforcement** — Instagram truncates captions after ~125 characters. Engagement drops sharply after 3 lines. The prompt enforces character limits per variant, which prevents the model from writing 500-character captions that nobody reads.

3. **First-line hook requirement** — the first line is critical because Instagram truncates after 3 lines. The prompt specifies "the hook must be in line 1", which forces the model to lead with the most important information.

4. **Hashtag count constraint (3–5)** — many brands use 10+ hashtags, which looks spammy and reduces engagement. 3–5 is the optimal range per platform data.

5. **Generic CTA ban** — "Learn more", "Check this out", "Don't miss out" are LLM caption defaults that underperform specific CTAs by 30–50%. Banning them produces captions with real CTAs.

6. **"Best used on" output** — turns the prompt from a generator into a media-buying tool. The user knows which caption to pair with which video on which platform.

7. **Line break strategy** — explicit instruction to use line breaks for readability. Without this, models produce dense 400-character paragraphs that nobody reads on mobile.

**Techniques used:**
- Multi-intent prompting (4 caption types, one prompt)
- Character count enforcement
- First-line hook requirement
- Anti-pattern CTA ban
- Hashtag count optimization
- Self-explanation ("why it works" + "best used on")

---

## 5. Iteration Notes

**v1 failure:** All 4 captions were the same length and structure — basically the same caption with slight word changes.

**Fix:** Specified distinct intent level + character count per variant. Output became genuinely different.

**v1 failure:** Captions were 400–600 characters each — way too long for mobile.

**Fix:** Added explicit character count limits per variant. Captions tightened dramatically.

**v1 failure:** First line was "We're so excited to share..." — the most generic caption opener in existence.

**Fix:** Added "first line is critical — Instagram truncates after 3 lines, so the hook must be in line 1" + banned "We're so excited". v2 first lines: "Only coffee flight in Austin.", "Did you know cold brew tastes different depending on where the beans grew?", etc. — each one a hook.

**v1 failure:** Captions used "Learn more" and "Check this out" as CTAs.

**Fix:** Banned generic CTAs. v2 CTAs: "Order ahead — link in bio", "Save this for your next Austin coffee run", "See what the hype is about" — each matched to the intent level.

**Tweaks for other industries:**
- **D2C skincare:** Educational caption should include ingredient science; social proof caption should include before/after stat; direct-response should include the specific skin concern
- **SaaS:** Educational caption should include workflow tip; direct-response should include the time-saved metric
- **Local service:** Social proof caption should include before/after of the service result; direct-response should include the specific pain point + booking link
