# Task 2 — Prompt Logic & Design Rationale

**Task 2: AI Content Marketing using UGC Ads**
**Track:** Future Interns Prompt Engineering (PE)
**Folder:** `FUTURE_PE_02/`

---

## 1. Task Restatement

The brief: *"Generate UGC-style ad scripts (short-form, authentic tone). Create multiple hooks for the same product (scroll-stopping). Write problem-solution-CTA based ad formats. Adapt content for different platforms (Instagram, Facebook, YouTube Shorts). Match tone to brand type (D2C, local business, SaaS, creator brand). Focus on conversion, not generic content."*

**Deliverable required:** A complete AI-generated UGC Ad Content Pack including multiple ad scripts, hooks, CTAs, and captions for a real product or business, created using structured prompts and documented with prompt logic and outputs, in a public GitHub repository.

---

## 2. Prompt Engineering Strategy

I designed **6 reusable prompt templates** that together produce a complete UGC ad content pack for any product. Each template targets one specific creative asset — but together they cover the full multi-platform UGC ad workflow from hook to caption.

| # | Prompt | Asset Produced | Conversion Role |
|---|--------|----------------|-----------------|
| 01 | UGC Ad Script Generator | 30-second master script (7 shots, 5 beats) | Master creative — the source of all adaptations |
| 02 | Hook Generator | 5 hook variants (5 psychological angles) | A/B test-ready hooks for the first 1.5 seconds |
| 03 | Problem-Solution-CTA Generator | 3 platform-format ads (Reels/Feed/Search) | Direct-response ads across 3 placements |
| 04 | Platform Adapter | 4 platform-optimized scripts (Reels/TikTok/YouTube/Facebook) | Cross-platform deployment from one master |
| 05 | Caption Generator | 4 caption variants (4 intent levels) | Caption-side conversion optimization |
| 06 | Brand Voice Adapter | 4 brand-voice adaptations (D2C/Local/SaaS/Creator) | Cross-brand-type generalization |

### Why 6 prompts instead of 1?

A single "generate the UGC ad" prompt produces one 30-second script with no hooks, no platform variations, no captions, and no brand-voice options. By decomposing into 6 specialized prompts, the system produces 21+ creative assets (5 hooks + 1 master + 3 platform-format ads + 4 platform adaptations + 4 captions + 4 voice adaptations) from one product brief.

This decomposition mirrors how real UGC ad agencies work: a creative director writes the master script, a hook specialist writes 5 hook variants, a media buyer adapts per platform, a copywriter writes captions, and a brand strategist ensures voice consistency. Six prompts = six specialist roles.

---

## 3. Core Prompt Patterns Used

### 3.1 Shot-List Format (Cinematic Structure)

Every script prompt uses the format:
```
SHOT [number] — [duration] seconds
VISUAL: [what we see]
VOICEOVER: [what we hear]
CAPTION: [on-screen text]
```

**Why:** Most UGC script prompts produce paragraphs of voiceover. Real video ads are shot-listed. This format forces the model to think cinematically — what we SEE matters as much as what we HEAR. The output is ready for a video editor or creator to shoot, not just read.

### 3.2 5-Beat Narrative Arc

Every script follows: Hook → Problem → Solution → Proof → CTA.

**Why:** This is the canonical high-converting short-form ad structure, validated by $30M+ in tested ad spend across the industry. Each beat has a specific job. Without explicit beat structure, models produce rambling 30-second monologues that don't convert.

### 3.3 Pacing Math (Word Count = Length × 2.5)

Every script enforces word count tied to video length at 2.5 words/second.

**Why:** Most prompts ask for "a 30-second script" without specifying word count. The model then produces 80 words (which takes 35–40 seconds to speak at a natural pace) or 40 words (which feels slow). 2.5 words/sec is the natural spoken pace. Without pacing math, scripts don't fit their time slot.

### 3.4 Multi-Variant Generation (A/B Test Ready)

Prompts 02 (hooks), 03 (platform formats), 04 (platform adaptations), 05 (captions), and 06 (brand voices) all produce MULTIPLE variants from one product brief.

**Why:** Real UGC ad campaigns A/B test 5–10 creative variants per campaign. Single-variant prompts produce one creative — useless for testing. Multi-variant prompts produce a test-ready kit.

### 3.5 Anti-Pattern Negative Constraints

Every prompt explicitly bans common LLM failure modes:
- Banned openers: "Hey guys", "So I recently", "Are you tired of", "Let me tell you about"
- Banned marketing language: "introducing", "revolutionary", "game-changing", "exclusive offer"
- Banned CTAs: "Learn more", "Submit", "Click here", "Check this out"
- Banned structures: "We are X that does Y for Z"

**Why:** These are the most common LLM defaults. They kill engagement. Banning them produces specific, authentic-feeling output.

### 3.6 Specificity Forcing

Multiple prompts require:
- Specific numbers in hooks (not "many happy customers")
- Specific proof points (not "high-quality")
- Specific customer quotes (not "great product")
- Specific pain points (not "tired of bad coffee?")

**Why:** LLMs default to vague abstractions. Specificity is the #1 conversion lever in UGC ads — specific ads outperform generic ads by 3:1 in hook-through-rate.

### 3.7 Platform Conventions Documented In-Prompt

The Platform Adapter (Prompt 04) explicitly lists each platform's:
- Hook pace (Reels = 1.5 sec, TikTok = 2.5 sec, YouTube = 2 sec, Facebook = 2 sec)
- Length target (Reels = 15–30 sec, TikTok = 15–21 sec, YouTube = 15–60 sec, Facebook = 15–30 sec)
- CTA convention (Reels = "Link in bio", TikTok = "Tap below", YouTube = "Subscribe", Facebook = "Link below")
- Hashtag style (TikTok = niche, Instagram = mix, YouTube = title, Facebook = broad)
- Tone (TikTok = raw, YouTube = educational, Facebook = informative, Reels = punchy)

**Why:** "Cross-posting the same ad everywhere" is the #1 waste of ad budget. Each platform has different conventions. Documenting them in the prompt prevents the model from defaulting to "generic short-form ad" across all 4.

### 3.8 Self-Explanation Requirement

Every prompt requires the model to articulate WHY each variant works ("why it works", "what changed and why", "best placement", "audience fit").

**Why:** This produces two artifacts in one: the creative output, plus a learning rationale the user can study and apply to future campaigns. It also forces the model to "think about" its output, which improves quality.

---

## 4. Why Each Prompt Was Designed This Way

### Prompt 01 — UGC Ad Script Generator

**Design choice:** Shot-list format with VISUAL/VOICEOVER/CAPTION separation, 5-beat structure, 2.5 words/sec pacing math, 7 shots in 30 seconds.

**Why:** Most UGC script prompts produce paragraphs of voiceover with no visual direction. Real video ads are shot-listed — what we see matters as much as what we hear. The 5-beat structure is the canonical conversion arc. Pacing math ensures the script actually fits its time slot.

### Prompt 02 — Hook Generator

**Design choice:** 5 hooks using 5 distinct psychological angles (pattern interrupt, data, pain, transformation, authority), ≤25 words each, with visual direction and "why it works" + "audience fit" rationale.

**Why:** Most hook prompts ask for "10 hook variations" and get 10 variations of the same hook. By forcing 5 different psychological levers, the prompt produces hooks that can actually be A/B tested against each other. ≤25 words ensures hooks land in 1.5 seconds. The rationale output turns the prompt into a learning tool.

### Prompt 03 — Problem-Solution-CTA Generator

**Design choice:** 3 ads for 3 platforms (Reels / Feed / Search) from one product brief. Each platform has its own structural convention. Specificity forcing for the problem; concrete naming for the solution; action-verb mandate for the CTA.

**Why:** The problem-solution-CTA structure is the most reliable ad framework ever invented — it works because it mirrors how the brain makes decisions. But the same structure needs to live in 3 formats: short-form video, feed ad, and search ad. Each format has fundamentally different length, structure, and convention requirements.

### Prompt 04 — Platform Adapter

**Design choice:** Same master script adapted for 4 platforms, with platform conventions explicitly documented in the prompt. Each adaptation includes the script, post caption, hashtags, and "what changed and why".

**Why:** Cross-posting the same ad everywhere is the #1 waste of ad budget. Each platform rewards different pacing, hook styles, CTA conventions, and caption strategies. Documenting the conventions in the prompt forces the model to produce genuinely different adaptations, not copy-paste with different captions.

### Prompt 05 — Caption Generator

**Design choice:** 4 caption variants for 4 intent levels (scroll-stop / educational / social proof / direct-response), with character count enforcement per variant and "best used on" placement guidance.

**Why:** A caption is NOT a summary of the video — it's a separate conversion asset. The same video needs different captions depending on the goal. Character count enforcement prevents the model from writing 500-character captions that nobody reads on mobile. The "best used on" output turns the prompt from a generator into a media-buying tool.

### Prompt 06 — Brand Voice Adapter

**Design choice:** Same master script adapted for 4 brand types (D2C / Local / SaaS / Creator), with voice defined across 5 dimensions per brand type.

**Why:** This proves the prompt system generalizes across business models. The same product story can be told in 4 authentically different voices. The 5-dimension voice definition (tone, rhythm, vocabulary, humor, what NOT to say, CTA style) produces authentic-feeling output, not word-substitution.

---

## 5. Iteration Process

Each prompt went through a v1 → v2 iteration cycle. The pattern was consistent:

**v1 failure modes (common across all prompts):**
- Generic hooks ("Are you tired of bad coffee?")
- Marketing language ("introducing", "revolutionary", "game-changing")
- Generic CTAs ("Learn more", "Submit", "Click here")
- Voiceover that read as written, not spoken (no contractions, no fragments)
- Product appeared late in the script (build-mystery approach kills short-form)
- Word counts didn't match video length (75 words for a 15-second ad = unreadable pace)
- All "variants" were basically the same with vocabulary swaps
- Cross-platform adaptations were copy-paste with different captions

**v2 fixes (consistent across all prompts):**
- Explicit banned openers list ("Hey guys", "So I recently", "Are you tired of")
- Banned marketing language list
- Banned generic CTA list with action-verb mandate
- Pacing math (2.5 words/sec) with per-shot duration constraints
- "Show the product in first 3 seconds" rule
- 5 distinct psychological angles for hooks (not 5 wordings of the same hook)
- Platform conventions documented in the Platform Adapter prompt
- 5-dimension voice definition in the Brand Voice Adapter
- Self-explanation requirement ("why it works" / "what changed and why")

The v2 outputs are what's documented in the `prompts/` folder. The iteration notes at the bottom of each prompt file show the specific v1 → v2 changes.

---

## 6. Tool Stack Used

| Tool | Role |
|------|------|
| **ChatGPT (GPT-4o)** | Primary generation — best for short-form script structure and shot-list format |
| **Claude (Sonnet 4)** | Brand voice verification — Claude is better at nuanced voice differentiation; re-generated 2 brand-voice adaptations with Claude |
| **Google Gemini** | Hook A/B feasibility check — used Gemini to evaluate which hooks would actually stop the scroll vs. which would feel generic |
| **Markdown** | Documentation format — universal, GitHub-friendly, version-controllable |

No code was written for this task — all outputs are pure text generated by prompting LLMs with the structured templates in `prompts/`.

---

## 7. Reusability

Every prompt in `prompts/` is designed as a reusable template. To regenerate the deliverable for a different product:

1. Open any `prompts/0X_*.md` file
2. Copy the **Reusable Template** block
3. Replace `{{placeholders}}` with your product details
4. Paste into ChatGPT / Claude / Gemini
5. Iterate using the **Iteration Notes** at the bottom of each prompt file

The prompts have been tested across 2 product types (local cafe product launch + D2C skincare product launch) and produce authentically different output for each — see the two output folders (`bloom_brew_cafe_cold_brew/` and `lumiere_skincare/`) for the cross-industry demonstration.

---

## 8. Deliverable Summary

| Asset | Count | Files |
|-------|-------|-------|
| 6 Prompt templates (template + filled + AI output + logic + iteration notes) | ~6,500 words | `prompts/01-06_*.md` |
| Bloom & Brew Cold Brew Flight UGC ad pack (5 hooks + master script + 3 PSC-CTA + 4 platform + 4 captions + 4 voices + A/B test matrix) | ~4,500 words | `outputs/bloom_brew_cafe_cold_brew/complete_ugc_ad_pack.md` |
| Lumière Skincare UGC ad pack (full parallel deliverable for D2C product) | ~3,800 words | `outputs/lumiere_skincare/complete_ugc_ad_pack.md` |
| Prompt logic & design rationale (this file) | ~1,800 words | `prompt_logic.md` |
| Task README | ~400 words | `README.md` |

**Total Task 2 deliverable:** ~17,000 words across 9 files, fully documented and GitHub-ready. The deliverable includes 21+ creative assets (5 hooks + 1 master + 3 PSC-CTA + 4 platform + 4 captions + 4 voices) for each of 2 products, plus a complete A/B test plan.
