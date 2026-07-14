# Task 2 — AI Content Marketing using UGC Ads

**Track:** Future Interns — Prompt Engineering (PE)
**Folder:** `FUTURE_PE_02/` (per naming convention `FUTURE_PE_TaskNumber`)

---

## Task Brief

Generate a complete AI-generated UGC Ad Content Pack including multiple ad scripts, hooks, CTAs, and captions for a real product or business, created using structured prompts and documented with prompt logic and outputs, in a public GitHub repository.

## What's in this folder

```
FUTURE_PE_02/
├── README.md                              ← you are here
├── prompt_logic.md                        ← design rationale for all 6 prompts
├── prompts/                               ← 6 reusable prompt templates
│   ├── 01_ad_script_generator.md
│   ├── 02_hook_generator.md
│   ├── 03_problem_solution_cta.md
│   ├── 04_platform_adapter.md
│   ├── 05_caption_generator.md
│   └── 06_brand_voice_adapter.md
├── outputs/
│   ├── bloom_brew_cafe_cold_brew/         ← primary (local cafe product launch)
│   │   └── complete_ugc_ad_pack.md
│   └── lumiere_skincare/                  ← secondary (D2C skincare product launch)
│       └── complete_ugc_ad_pack.md
└── Task2_UGC_Ad_Content_Pack.pdf
```

## Prompt System Overview

6 reusable prompts, each producing one creative asset:

| Prompt | Asset | Conversion Role |
|--------|-------|-----------------|
| 01 | 30-sec master UGC script (7 shots, 5 beats) | Master creative — source of all adaptations |
| 02 | 5 hook variants (5 psychological angles) | A/B test-ready hooks |
| 03 | 3 problem-solution-CTA ads (Reels/Feed/Search) | Direct-response across 3 placements |
| 04 | 4 platform-adapted scripts | Cross-platform deployment |
| 05 | 4 caption variants (4 intent levels) | Caption-side conversion optimization |
| 06 | 4 brand-voice adaptations | Cross-brand-type generalization |

Each prompt file contains: reusable template + filled version + AI output + prompt logic notes + iteration notes.

## Sample Products

**Primary:** Bloom & Brew Cold Brew Flight — new product launch at the Austin cafe from Task 1
**Secondary:** Lumière Glow Serum — Vitamin C + Hyaluronic Acid serum, D2C skincare brand

The same prompt system produced authentically different ad packs for both products — proving the prompts are true cross-industry templates, not single-product generators.

## Deliverables Per Product

For each product, the UGC Ad Content Pack includes:

- **5 scroll-stopping hooks** (5 psychological angles, A/B test ready)
- **1 master 30-second UGC ad script** (7 shots, 5 beats, shot-listed format)
- **3 problem-solution-CTA ads** (Reels / Feed / Search formats)
- **4 platform-adapted scripts** (Reels / TikTok / YouTube Shorts / Facebook Reels)
- **4 caption variants** (scroll-stop / educational / social proof / direct-response)
- **4 brand-voice adaptations** (D2C / Local / SaaS / Creator)

**Total per product:** 21 creative assets
**Total in this folder:** 42 creative assets (2 products × 21 assets each)

## How to Reproduce / Extend

1. Open any `prompts/0X_*.md` file
2. Copy the **Reusable Template** block
3. Replace `{{placeholders}}` with your product details
4. Paste into ChatGPT / Claude / Gemini
5. Iterate using the **Iteration Notes** at the bottom of each prompt file

## Skills Gained (per task brief)

- AI-driven content marketing ✓
- UGC ad scripting ✓
- Ad psychology & hooks ✓
- Prompt engineering for conversions ✓
- Brand voice adaptation ✓
- Platform-specific adaptation (Instagram, Facebook, YouTube Shorts) ✓
- Multi-brand-type adaptation (D2C, local business, SaaS, creator brand) ✓
