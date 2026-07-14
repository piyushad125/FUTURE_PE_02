# Prompt 04 — Platform Adapter (Same Ad, 4 Platforms)

**Purpose:** Take a single base UGC ad script and adapt it for Instagram Reels, TikTok, YouTube Shorts, and Facebook Reels. Each platform has different conventions, audience expectations, and algorithm preferences. This prompt produces 4 platform-optimized versions from one source ad.

**Used in:** Task 2 — AI Content Marketing using UGC Ads

---

## 1. Reusable Template

```
ROLE:
You are a multi-platform short-form video strategist who has managed $5M+ in ad spend across Instagram Reels, TikTok, YouTube Shorts, and Facebook Reels. You understand that "cross-posting the same ad everywhere" is the #1 waste of ad budget — each platform rewards different pacing, hook styles, CTA conventions, and caption strategies.

TASK:
Take the BASE AD SCRIPT below and produce 4 platform-optimized adaptations.

BASE AD SCRIPT:
---
{{base_ad_script}}
---

PRODUCT / BUSINESS CONTEXT:
- Product: {{product_name}}
- Target audience: {{target_audience}}
- Conversion action: {{conversion_action}}
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce 4 platform adaptations. Each labeled with H2 (##). For each, include:
- PLATFORM NAME (H2)
- PLATFORM-SPECIFIC CONSTRAINTS (1 line — length, format, conventions)
- ADAPTED SCRIPT (using the same SHOT format: SHOT [n] — [duration] sec / VISUAL / VOICEOVER / CAPTION)
- CAPTION (the post caption text — different from on-screen caption)
- HASHTAGS (3–7 platform-appropriate hashtags)
- WHAT CHANGED AND WHY (1–2 sentences on the key adaptation)

PLATFORM CONVENTIONS TO RESPECT:

1. INSTAGRAM REELS
   - Length: 15–30 seconds ideal, max 60
   - Hook pace: 1.5 seconds (fastest of all platforms)
   - On-screen text: REQUIRED — most Reels are watched on mute
   - Caption: 2–3 sentences, can be longer than TikTok
   - CTA convention: "Link in bio" or "Tap to shop"
   - Hashtags: 3–5, mix of broad + niche
   - Audio: trending audio boosts reach — note this in the script

2. TIKTOK
   - Length: 15–21 seconds ideal for ads, max 60
   - Hook pace: 2–3 seconds (TikTok tolerates slightly slower setups)
   - On-screen text: optional, more raw/authentic feel
   - Caption: 1–2 sentences, casual
   - CTA convention: "Link in bio" or "Tap below" (for Spark Ads)
   - Hashtags: 3–5, niche + trending
   - Audio: trending sounds strongly boost reach — must specify
   - Tone: raw, less polished, more "person talking to phone"

3. YOUTUBE SHORTS
   - Length: 15–60 seconds, but viewers tolerate longer (up to 60)
   - Hook pace: 2 seconds
   - On-screen text: required (large, bold)
   - Caption: 1–2 sentences, SEO-friendly (include keywords)
   - CTA convention: "Subscribe for more" + product CTA in last 2 sec
   - Hashtags: 3 in title, 5 in description
   - Audio: YouTube favors original audio or licensed music
   - Mandatory: "Subscribe" CTA in last 2 seconds (not needed on other platforms)

4. FACEBOOK REELS
   - Length: 15–30 seconds ideal
   - Hook pace: 2 seconds
   - On-screen text: required (older audience watches on mute more)
   - Caption: 2–4 sentences, can be longer and more detailed
   - CTA convention: "Learn more" / "Send message" / "Shop now" (button-driven)
   - Hashtags: 3–5, broad
   - Audio: trending audio helps but less critical than Reels/TikTok
   - Tone: slightly more informative, less raw than TikTok

CONSTRAINTS:
- The core message (problem → solution → CTA) must stay consistent across all 4
- BUT pacing, hook style, caption length, and CTA convention must match each platform
- Do NOT just copy-paste the same script 4 times with different labels — adapt genuinely
- Hashtags must be platform-appropriate (TikTok favors niche, Facebook favors broad)
- Output as plain Markdown

FORMAT:
Return ONLY the 4 platform adaptations as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cold Brew Flight

**Base ad script (the Reels version from Prompt 01):**

```
SHOT 1 — 2.5 seconds
VISUAL: Close-up of three small glasses of cold brew side-by-side on a wooden bar. Hand reaches in, picks up leftmost glass.
VOICEOVER: "I just found the only coffee flight in Austin."
CAPTION: —

SHOT 2 — 3.5 seconds
VISUAL: Same hand swirls the glass. Light catches the cold brew — visibly different colors across the three glasses.
VOICEOVER: "Three single-origin cold brews. Ethiopian, Colombian, Sumatran. Side by side."
CAPTION: 3 ORIGINS · 1 FLIGHT

SHOT 3 — 4 seconds
VISUAL: Person takes a sip of the leftmost glass. Eyes widen slightly. Nods.
VOICEOVER: "The Ethiopian tastes like blueberry. I'm not making that up."
CAPTION: ETHIOPIAN = BLUEBERRY?

SHOT 4 — 5 seconds
VISUAL: Person sips the middle glass. Different reaction.
VOICEOVER: "The Colombian is chocolate. Like, actual chocolate. The Sumatran is earthy, low-acid."
CAPTION: COLOMBIAN = CHOCOLATE · SUMATRAN = EARTHY

SHOT 5 — 6 seconds
VISUAL: Quick montage — barista pouring cold brew from tap, the patio with dogs, "Tuesday Roast" sign.
VOICEOVER: "Bloom & Brew roasts in-house every Tuesday. This cold brew? Thursday through Sunday only. Sold out every Saturday for 8 weeks straight."
CAPTION: THU–SUN ONLY · SOLD OUT 8 SATURDAYS

SHOT 6 — 5 seconds
VISUAL: Person holds up the empty flight tray, smiles, points to address lower-third.
VOICEOVER: "Nine dollars. Three origins. Order ahead, skip the line. East Austin, South Congress."
CAPTION: $9 · ORDER AHEAD · EAST AUSTIN

SHOT 7 — 4 seconds
VISUAL: Bloom & Brew logo. "Order Online" button mockup.
VOICEOVER: "Link in bio. They open at 7am Thursday."
CAPTION: ORDER ONLINE · LINK IN BIO
```

---

## 3. AI Output (4 Platform Adaptations)

## 1. Instagram Reels

**Platform-specific constraints:** 15–30 sec ideal, hook in 1.5 sec, on-screen text required (mute viewing), CTA = "Link in bio" or "Tap to shop", 3–5 hashtags.

**Adapted script:**

```
SHOT 1 — 1.5 sec
VISUAL: Close-up of three differently-colored cold brew glasses sliding into frame. Trending audio: lo-fi beat drop on the cut.
VOICEOVER: "Only coffee flight in Austin."
CAPTION: ONLY COFFEE FLIGHT IN AUSTIN 📍

SHOT 2 — 3 sec
VISUAL: Hand picks up leftmost glass, swirls. Light catches the color difference.
VOICEOVER: "Three origins. Side by side. Ethiopian, Colombian, Sumatran."
CAPTION: ETHIOPIAN · COLOMBIAN · SUMATRAN

SHOT 3 — 4 sec
VISUAL: Sip. Eyes widen. Reaction shot.
VOICEOVER: "Ethiopian tastes like blueberry. Colombian is chocolate. Sumatran is earthy."
CAPTION: BLUEBERRY 🫐 · CHOCOLATE 🍫 · EARTHY

SHOT 4 — 4 sec
VISUAL: Quick montage — tap pour, patio, dogs, "Tuesday Roast" sign.
VOICEOVER: "Roasted in-house Tuesdays. Sold out 8 Saturdays straight."
CAPTION: SOLD OUT 8 SATURDAYS

SHOT 5 — 3 sec
VISUAL: Logo + "Order Online" button mockup.
VOICEOVER: "Nine bucks. Link in bio."
CAPTION: $9 · LINK IN BIO
```

**Caption:** Found the only coffee flight in Austin and I'm not gatekeeping. 3 single-origin cold brews, side-by-side, $9, 60 seconds. Sold out every Saturday — order ahead.

**Hashtags:** #austincoffee #specialtycoffee #coldbrewflight #east6th #bloombrewaustin

**What changed and why:** Tightened to 15.5 seconds (Reels rewards brevity). Hook compressed to 1.5 sec with trending audio cue. On-screen captions added on every shot for mute viewing. Caption longer and more "insider-feel" than TikTok — Instagram audiences tolerate (and reward) slightly longer copy.

---

## 2. TikTok

**Platform-specific constraints:** 15–21 sec ideal for ads, hook in 2–3 sec (slower than Reels), raw/authentic feel, on-screen text optional, CTA = "Link in bio" or "Tap below", 3–5 niche hashtags, trending sound strongly boosts reach.

**Adapted script:**

```
SHOT 1 — 2.5 sec
VISUAL: Person (clearly a real customer, not a model) holding the cold brew flight at the bar, talking directly to phone camera propped on the bar. Slightly shaky selfie-style. Trending sound: low-key hip-hop loop.
VOICEOVER (on-camera): "Okay, I just found the only coffee flight in Austin and I have to talk about it."
CAPTION: (none — let the voice carry)

SHOT 2 — 3 sec
VISUAL: Same person turns camera to show the three glasses.
VOICEOVER: "Three cold brews. Ethiopian, Colombian, Sumatran. Look how different the colors are."
CAPTION: 3 ORIGINS · LOOK AT THE COLORS

SHOT 3 — 4 sec
VISUAL: Person sips the leftmost, makes a face. Sips middle, nods. Sips right, considers.
VOICEOVER: "Ethiopian is fruity, like blueberry. Colombian is chocolate. Sumatran is the one your coffee-snob friend would like."
CAPTION: ETHIOPIAN = BLUEBERRY · COLOMBIAN = CHOCOLATE

SHOT 4 — 4 sec
VISUAL: Quick pan around the cafe — patio, dogs, the "Tuesday Roast" sign.
VOICEOVER: "They roast in-house every Tuesday. This cold brew sold out every Saturday for 8 weeks."
CAPTION: SOLD OUT 8 SATURDAYS

SHOT 5 — 3.5 sec
VISUAL: Person back on camera, holds up flight tray.
VOICEOVER: "Nine bucks. If you're in Austin, just go. Link in bio."
CAPTION: $9 · LINK IN BIO
```

**Caption:** Austin coffee people — this exists. $9, 60 seconds, you'll never look at a cafe menu the same.

**Hashtags:** #austincoffee #coffeeflight #specialtycoffee #east6thaustin #coffeetok

**What changed and why:** Slower hook (2.5 sec, on-camera selfie style — TikTok tolerates and rewards "person talking to camera"). Less polished — slightly shaky phone footage, not shot-listed like Reels. No on-screen text on hook (let voice carry). Caption shorter and more casual. Hashtags lean TikTok-native ("coffeetok").

---

## 3. YouTube Shorts

**Platform-specific constraints:** 15–60 sec, hook in 2 sec, on-screen text required (large/bold), caption SEO-friendly with keywords, mandatory "Subscribe" CTA in last 2 sec, 3 hashtags in title.

**Adapted script:**

```
SHOT 1 — 2 sec
VISUAL: Close-up of three cold brew glasses. Big bold text overlay.
VOICEOVER: "What's the difference between Ethiopian and Colombian coffee?"
CAPTION: WHAT'S THE DIFFERENCE? ☕

SHOT 2 — 4 sec
VISUAL: Hand picks up Ethiopian glass, holds to camera. Side-by-side comparison.
VOICEOVER: "Ethiopian cold brew tastes like blueberry. Colombian tastes like chocolate. Sumatran is earthy and low-acid."
CAPTION: ETHIOPIAN = BLUEBERRY · COLOMBIAN = CHOCOLATE · SUMATRAN = EARTHY

SHOT 3 — 5 sec
VISUAL: Pour-over montage, barista, "Tuesday Roast" sign. B-roll of the cafe.
VOICEOVER: "Bloom & Brew Cafe in East Austin roasts in-house every Tuesday. Their $9 Cold Brew Flight lets you taste all three single origins side-by-side — the fastest coffee education you'll get."
CAPTION: $9 COLD BREW FLIGHT · EAST AUSTIN

SHOT 4 — 4 sec
VISUAL: Person sips, reacts.
VOICEOVER: "4.8 stars, 950+ reviews, sold out every Saturday for 8 weeks."
CAPTION: 4.8 ★ · 950+ REVIEWS · SOLD OUT 8 WEEKS

SHOT 5 — 3 sec
VISUAL: Logo, "Order Online" button, subscribe button animation.
VOICEOVER: "Order online — link in description. And subscribe for more coffee breakdowns."
CAPTION: ORDER ONLINE · SUBSCRIBE FOR MORE
```

**Caption:** Taste the difference between Ethiopian, Colombian, and Sumatran cold brew in 60 seconds at Bloom & Brew Cafe, East Austin. $9 Cold Brew Flight — 3 single-origin cold brews side-by-side. Sold out every Saturday for 8 weeks.

**Hashtags (in title):** #austincoffee #coldbrew #specialtycoffee

**What changed and why:** Hook reframed as a question (YouTube rewards search-intent hooks). More informative voiceover (YouTube audience tolerates and rewards educational content). "Subscribe" CTA added in last 2 seconds (YouTube-specific requirement). Caption is SEO-stuffed (YouTube rewards keyword-rich descriptions). Title hashtags (YouTube-specific).

---

## 4. Facebook Reels

**Platform-specific constraints:** 15–30 sec ideal, hook in 2 sec, on-screen text required (older audience mute-watches more), CTA = "Learn more" / "Send message" / "Shop now" button, 3–5 broad hashtags, slightly more informative tone.

**Adapted script:**

```
SHOT 1 — 2 sec
VISUAL: Close-up of three cold brew glasses sliding into frame on the bar.
VOICEOVER: "There's only one cafe in Austin serving a coffee flight."
CAPTION: ONLY COFFEE FLIGHT IN AUSTIN

SHOT 2 — 5 sec
VISUAL: Hand picks up each glass in turn, holds to camera so color difference is clear.
VOICEOVER: "Three single-origin cold brews, side by side. The Ethiopian is bright and fruity. The Colombian is chocolatey. The Sumatran is smooth and low-acid."
CAPTION: ETHIOPIAN — BRIGHT & FRUITY · COLOMBIAN — CHOCOLATEY · SUMATRAN — SMOOTH & LOW-ACID

SHOT 3 — 5 sec
VISUAL: Cafe B-roll — barista at pour-over bar, patio with dogs, "Tuesday Roast" sign, customer at table.
VOICEOVER: "Bloom & Brew Cafe in East Austin roasts their beans in-house every Tuesday morning. The cold brew flight is nine dollars, available Thursday through Sunday."
CAPTION: $9 · THU–SUN ONLY · EAST AUSTIN

SHOT 4 — 4 sec
VISUAL: Person sips, smiles. Quick cut to sold-out sign on door.
VOICEOVER: "Four-point-eight stars across 950 Google reviews. Sold out every Saturday for 8 weeks straight."
CAPTION: 4.8 ★ · 950+ REVIEWS · SOLD OUT 8 SATURDAYS

SHOT 5 — 3 sec
VISUAL: Logo, "Order Online" button mockup, address lower-third.
VOICEOVER: "Order online, pick up at the cafe. Link below."
CAPTION: ORDER ONLINE · LINK BELOW
```

**Caption:** Austin coffee lovers — Bloom & Brew Cafe in East Austin just launched a $9 Cold Brew Flight. Three single-origin cold brews (Ethiopian, Colombian, Sumatran) served side-by-side so you can actually taste the difference. Roasted in-house every Tuesday. Sold out every Saturday for 8 weeks. Order online for pickup — link below.

**Hashtags:** #austin #austincoffee #coldbrew #coffeeflight #east6th

**What changed and why:** Slower pacing (older audience, less tolerance for fast cuts). More informative voiceover (Facebook audience rewards clear info over personality). On-screen captions denser (older audience mute-watches more often). Caption is longer and more detailed (Facebook tolerates and rewards longer copy). CTA convention is "Link below" (Facebook's CTA button is below the post, not in bio).

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **4 platforms, 4 conventions** — most cross-platform prompts produce one ad with different captions. This prompt produces genuinely different scripts per platform because each platform has different conventions: Reels want 1.5-sec hooks and trending audio, TikTok wants raw selfie-style and 2.5-sec hooks, YouTube wants search-intent questions and Subscribe CTAs, Facebook wants slower pacing and denser captions.

2. **Platform conventions documented in the prompt itself** — the prompt explicitly lists each platform's hook pace, length, CTA convention, hashtag style, and tone. This prevents the model from defaulting to "generic short-form ad" across all 4.

3. **Same message, different execution** — the core problem-solution-CTA message stays consistent, but pacing, hook style, caption length, and CTA convention adapt. This is how real social media managers handle cross-platform deployment.

4. **Post caption as a separate field** — most prompts conflate on-screen captions with post captions. They're different things: on-screen captions are part of the video; post captions are the text under the post. This prompt separates them, which mirrors how ads are actually built.

5. **Hashtags tailored per platform** — TikTok favors niche hashtags (#coffeetok), Instagram favors mix (#austincoffee + #east6th), YouTube wants hashtags in the title, Facebook favors broad (#austin). The prompt enforces this differentiation.

6. **"What changed and why" output** — forces the model to articulate the adaptation logic, which both (a) improves output quality and (b) teaches the user the platform differences for future campaigns.

**Techniques used:**
- Multi-platform prompting with explicit per-platform conventions
- Message consistency + execution differentiation
- Caption vs. on-screen-text separation
- Platform-appropriate hashtag strategy
- Self-explanation requirement

---

## 5. Iteration Notes

**v1 failure:** All 4 versions were the same 30-second script with different captions. The model "cross-posted" instead of adapting.

**Fix:** Added explicit platform convention block in the prompt (hook pace, length, CTA convention, hashtag style). Output became genuinely different per platform.

**v1 failure:** TikTok version was too polished — looked like a Reels ad on TikTok.

**Fix:** Added "raw, less polished, more 'person talking to phone'" to TikTok conventions. v2 TikTok version is selfie-style, shaky, on-camera — authentic TikTok feel.

**v1 failure:** YouTube Shorts version didn't have a Subscribe CTA — major YouTube-specific miss.

**Fix:** Added "Mandatory: Subscribe CTA in last 2 seconds (not needed on other platforms)" to YouTube conventions.

**v1 failure:** Facebook version used "Link in bio" — wrong CTA for Facebook, which uses buttons below the post.

**Fix:** Added Facebook-specific CTA convention: "Link below" (referring to the CTA button under the post, not in bio).

**Tweaks for other products:**
- **D2C skincare:** TikTok = bare-faced transformation selfie; Reels = polished before/after with trending audio; YouTube = "Why I stopped using [ingredient]" educational; Facebook = problem-led informative
- **SaaS:** TikTok = "I was today years old" tool discovery; Reels = quick demo with on-screen text; YouTube = tutorial-style hook; Facebook = use-case led with longer explanation
