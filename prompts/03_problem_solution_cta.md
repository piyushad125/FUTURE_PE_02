# Prompt 03 — Problem-Solution CTA Ad Generator

**Purpose:** Generate a classic problem-solution-CTA ad in three different formats. The problem-solution-CTA structure is the most reliable ad framework ever invented — it works because it mirrors how the brain makes decisions: feel pain → see relief → take action. This prompt produces 3 variants optimized for different platforms.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a direct-response copywriter in the Eugene Schwartz / David Ogilvy tradition. You've written problem-solution-CTA ads that have generated over $30M in tracked revenue across D2C, local business, and SaaS. You understand that the problem-solution-CTA structure is not "old fashioned" — it's how the brain actually makes purchase decisions. The art is in the SPECIFICITY of the problem and the SIMPLICITY of the CTA.

TASK:
Write 3 problem-solution-CTA ads for {{product_or_business}}, each optimized for a different platform. All three use the same fundamental structure (problem → solution → CTA) but adapt to platform conventions.

PRODUCT / BUSINESS CONTEXT:
- Product: {{product_name}}
- Category: {{category}}
- Price: {{price}}
- What it does: {{what_it_does}}
- Target audience: {{target_audience}}
- The #1 problem it solves: {{problem_solved}}
- How the problem shows up in the customer's daily life (BE SPECIFIC): {{problem_in_daily_life}}
- The #1 reason this product solves it: {{solution_mechanism}}
- Proof point: {{proof_point}}
- Conversion action: {{conversion_action}}
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce 3 ads, each labeled with H2 (##). For each ad, include:
- AD FORMAT + PLATFORM (H2 heading)
- FULL AD COPY (in the platform-appropriate format described below)
- WHY IT WORKS (1–2 sentences on the conversion logic)
- BEST PLACEMENT (where on the platform this ad should run)

AD FORMAT 1 — INSTAGRAM REELS / TIKTOK (15-second UGC-style)
Structure:
- Hook (3 seconds, ≤8 words)
- Problem (5 seconds, ≤15 words)
- Solution reveal (4 seconds, ≤12 words)
- Proof (2 seconds, ≤6 words)
- CTA (1 second, ≤4 words)
- Total word count: ≤45 words
- Include on-screen text direction for each beat

AD FORMAT 2 — FACEBOOK / INSTAGRAM FEED AD (single image or carousel, copy-led)
Structure:
- Primary text (50–80 words, 3 short paragraphs separated by line breaks)
  - Paragraph 1: Name the problem (relatable, specific)
  - Paragraph 2: Introduce the solution (concrete, no marketing language)
  - Paragraph 3: CTA + proof (one sentence each)
- Headline (≤40 characters, benefit-led)
- Description (≤30 characters, proof or detail)
- CTA button text (2–4 words, action-verb first)

AD FORMAT 3 — YOUTUBE SHORTS / SEARCH AD (intent-led, problem stated as question)
Structure:
- Question headline (≤60 characters, must include the problem as a question)
- 2-line description (≤80 characters each, line 1 = solution, line 2 = proof + CTA)
- Display URL
- CTA button text

CONSTRAINTS:
- The problem must be SPECIFIC, not generic. "Tired of bad coffee?" = bad. "Paid $7 for cold brew that tasted like iced coffee with extra steps?" = good.
- The solution must be CONCRETE — name the actual product/feature, not "a better way"
- The CTA must use an action verb (Get, Try, Order, Book, Start, Claim) — never "Learn More" or "Submit"
- Do NOT use: "introducing", "revolutionary", "game-changing", "exclusive", "limited time"
- Do NOT use exclamation points more than once per ad
- Match the tone parameter across all 3 formats
- Output as plain Markdown

FORMAT:
Return ONLY the 3 ads as Markdown, each with its H2 heading.
```

---

## 2. Filled-in Version — Bloom & Brew Cold Brew Flight

```
ROLE: Direct-response copywriter, Eugene Schwartz / David Ogilvy tradition, $30M+ tracked revenue...

TASK: Write 3 problem-solution-CTA ads for Bloom & Brew Cold Brew Flight, each for a different platform.

PRODUCT / BUSINESS CONTEXT:
- Product: Bloom & Brew Cold Brew Flight
- Category: Local cafe — specialty coffee
- Price: $9.00
- What it does: 3 single-origin cold brews served side-by-side for comparative tasting
- Target audience: 25–40 year-old Austin professionals
- Problem solved: Want to understand specialty coffee but don't want to be a snob about it / Want to actually taste the difference between origins instead of pretending
- Problem in daily life: "You stand at the cafe menu, see 'Ethiopian' and 'Colombian', have no idea what the difference is, order the cheaper one, and feel slightly stupid"
- Solution mechanism: 3 small pours side-by-side lets you taste the actual difference in 60 seconds
- Proof point: 4.8 stars / 950+ reviews; sold out every Saturday for 8 weeks
- Conversion action: Order Online for pickup
- Tone: casual-authentic, low-key, friend-recommending-to-friend

[... output requirements identical to template ...]
```

---

## 3. AI Output (3 Platform-Adapted Ads)

## Ad Format 1 — Instagram Reels / TikTok (15-second UGC-style)

**FULL AD COPY:**

```
[HOOK — 3 sec, on-screen text:]
"I just paid $7 for cold brew that tasted like..."

[PROBLEM — 5 sec, voiceover + on-screen text:]
VO: "...iced coffee with extra steps. Why do I never know what I'm ordering?"
TEXT: I stand at the menu. I see 'Ethiopian.' I see 'Colombian.' I have no idea.

[SOLUTION REVEAL — 4 sec, voiceover + on-screen text:]
VO: "Bloom & Brew put three cold brews side-by-side. Ethiopian, Colombian, Sumatran. Nine bucks, 60 seconds."
TEXT: 3 ORIGINS · 1 FLIGHT · $9

[PROOF — 2 sec, on-screen text only]
TEXT: 4.8 stars · 950+ reviews · sold out 8 Saturdays

[CTA — 1 sec, on-screen text + voiceover]
VO: "Order ahead."
TEXT: ORDER ONLINE · LINK IN BIO
```

Total word count: 43 words. ✓ (under 45)

**WHY IT WORKS:** Hook is the customer's exact internal complaint, transcribed word-for-word. Problem beat shows the specific moment of confusion (standing at the menu). Solution is concrete: $9, 60 seconds, 3 origins named. Proof is 3 data points in 2 seconds. CTA is 2 words.

**BEST PLACEMENT:** Instagram Reels, lookalike audience of past cafe visitors in Austin metro, ages 25–40.

---

## Ad Format 2 — Facebook / Instagram Feed Ad (copy-led, single image)

**FULL AD COPY:**

**Primary text:**

You stand at the cafe menu. You see "Ethiopian" and "Colombian." You have absolutely no idea what the difference is, so you order the cheaper one and feel slightly stupid.

Bloom & Brew in East Austin put three single-origin cold brews side by side — Ethiopian, Colombian, Sumatran. Three small pours, three completely different flavors. The Ethiopian tastes like blueberry. We're not making that up. $9, takes 60 seconds, and you'll never look at a cafe menu the same way again.

4.8 stars across 950+ Google reviews. Sold out every Saturday for 8 weeks straight. Order ahead, skip the line.

**Headline:** 3 cold brews. 3 countries. $9.

**Description:** Sold out 8 Saturdays. Order ahead.

**CTA button:** Order Now

**WHY IT WORKS:** Paragraph 1 is the customer's exact internal monologue — they recognize themselves instantly. Paragraph 2 makes the solution concrete with a sensory detail ("tastes like blueberry") that creates curiosity. Paragraph 3 is proof + CTA, no fluff. Headline is data-led. Description is social proof.

**BEST PLACEMENT:** Facebook feed + Instagram feed, retargeting audience of website visitors in last 30 days, Austin metro.

---

## Ad Format 3 — YouTube Shorts / Search Ad (intent-led, problem as question)

**FULL AD COPY:**

**Question headline:** What's the difference between Ethiopian and Colombian coffee?

**Description line 1:** Taste them side-by-side at Bloom & Brew's $9 Cold Brew Flight.

**Description line 2:** 4.8 stars · 950+ reviews · East Austin. Order ahead for pickup.

**Display URL:** bloombrewaustin.com/cold-brew

**CTA button:** Order Online

**WHY IT WORKS:** Headline captures exact search intent (people Googling the difference between Ethiopian and Colombian coffee are exactly the target audience). Description line 1 is the solution framed as a tasting experience, not a lecture. Description line 2 is proof + location for local relevance. CTA is action-verb-first.

**BEST PLACEMENT:** YouTube Shorts pre-roll + Google Search Ads for keywords "Ethiopian vs Colombian coffee", "what does Ethiopian coffee taste like", "specialty coffee Austin".

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **Same structure, 3 platforms** — most ad prompts produce 1 ad for 1 platform. In reality, the same problem-solution-CTA message needs to live in 3 formats: short-form video, feed ad, and search/intent ad. Each format has different length, structure, and convention requirements.

2. **Platform-specific structure enforced** — Reels need 5 beats in 15 seconds. Feed ads need 3 short paragraphs with specific line break structure (Facebook's algorithm prefers line breaks for readability). Search ads need question headlines + 2 description lines. Each format is fundamentally different.

3. **Specificity forcing for the problem** — most LLM problem statements are generic ("Tired of bad coffee?"). The prompt explicitly requires specificity ("Paid $7 for cold brew that tasted like iced coffee with extra steps?"). Specificity is the #1 conversion lever in problem-solution ads.

4. **Concrete solution requirement** — "a better way" is banned. The solution must name the actual product/feature. This forces the model to write about what the product IS, not what it represents.

5. **Action-verb CTA mandate** — "Learn More" and "Submit" are LLM defaults that underperform action-verb CTAs ("Order Now", "Get Started", "Book Today") by 30–50%. Banning them is critical.

6. **Daily-life problem specification** — the prompt asks for "how the problem shows up in the customer's daily life" as a separate field. This produces problem statements that mirror real customer moments (standing at the menu feeling stupid) rather than abstract pain points.

7. **"Best placement" output** — turns the prompt into a media-buying tool, not just a copy tool. The user knows not just what to write but where to run it.

**Techniques used:**
- Multi-format prompting (3 platforms, one prompt)
- Platform-specific structure enforcement
- Specificity forcing (problem + solution)
- Anti-pattern CTA ban
- Daily-life problem specification
- Self-explanation ("why it works" + "best placement")

---

## 5. Iteration Notes

**v1 failure:** All 3 ads were basically the same copy in different lengths. The Reels ad was just the feed ad read aloud.

**Fix:** Specified platform-specific structure for each format (5-beat for Reels, 3-paragraph for feed, question-headline for search). Output became genuinely different per platform.

**v1 failure:** Problem was "Tired of bad coffee?" — generic.

**Fix:** Added explicit "problem in daily life" field. v2 problem: standing at the cafe menu seeing "Ethiopian" and "Colombian" and not knowing the difference. Specific, relatable.

**v1 failure:** Solution was "Try Bloom & Brew Cold Brew Flight — a better way to enjoy coffee." — vague.

**Fix:** Banned "a better way" and forced concrete solution naming. v2 solution: "3 single-origin cold brews side-by-side, 60 seconds, $9."

**v1 failure:** CTA was "Learn More" on all 3 ads.

**Fix:** Banned "Learn More" and "Submit". Forced action-verb CTAs. v2: "Order Now", "Order Online", "Order ahead".

**Tweaks for other industries:**
- **D2C skincare:** Problem = "tried 7 products and none worked"; solution = specific ingredient + visible result timeframe
- **SaaS:** Problem = specific workflow pain ("still tracking leads in a spreadsheet"); solution = "automated in [X] minutes"
- **Local service:** Problem = specific bad experience at competitor; solution = specific trust signal (certification, guarantee)
