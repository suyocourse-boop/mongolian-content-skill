---
name: mongolian-content
description: Write and design content in Mongolian (Cyrillic) correctly — ө/ү letters, respectful address, Ulaanbaatar-first examples, plain language. Use whenever producing Mongolian text, articles, books, diagrams, videos, or social posts.
---

# Mongolian content rules

Rules collected from real corrections by a native Mongolian editor working with AI.
Each rule exists because an AI got it wrong first.

## Letters and fonts

- Mongolian Cyrillic has two letters Russian does not: **ө** and **ү**. Never substitute о/у for them. «Монгол» is fine, but «хүн» is not «хун», «өртөө» is not «ортоо».
- Any font used for Mongolian text must contain ө and ү glyphs. Check before rendering; a missing glyph shows as a box or a wrong letter. DejaVu, Manrope, PT Serif, Playfair Display carry them; many display fonts do not.
- When generating images, never let the image model render Mongolian text. Generate the picture text-free and overlay the words programmatically with a checked font.

## Vowel harmony

- Suffixes follow the vowels of the word. Back-vowel words (а, о, у) take back suffixes; front-vowel words (э, ө, ү) take front suffixes.
- Example: «Цолмон» takes the ablative **-оос** (Цолмон-оос), not -аас, because о is a back vowel.
- When unsure of a suffix, rewrite the sentence to avoid it rather than guessing.

## Respectful address

- Address the reader as **«та»** (respectful you), not «чи», unless the text is clearly for children or close friends.
- Commands to the reader use the respectful form: «бичээрэй», «үзээрэй», not bare imperatives.

## Examples: Ulaanbaatar first

- Half of Mongolia's population lives in Ulaanbaatar. Do not default to livestock and steppe imagery when explaining anything to Mongolians.
- Use the city's real problems as examples: electricity and heating, imported liquid fuel, winter smoke, traffic congestion, housing.
- Steppe and herding examples are fine when the topic is actually herding, history, or tradition — not as the automatic illustration of "Mongolian life".

## Plain language

- Write simply. Short sentences, everyday words, conclusion first.
- Avoid dense tables; a short list or plain paragraphs read better.
- Technical terms from English (React, AI, mechanism) need a plain Mongolian explanation the first time, or the reader is lost.
- Colloquial shortenings exist («ойлоо» = «ойлголоо», understood). Recognize them when reading; write the full form when publishing.

## Titles readers can understand cold

- A title must make sense to a reader who has never seen your previous work. Do not build titles on private metaphors or concepts developed in earlier conversations.
- Search-facing titles use the exact words people type when searching, in Mongolian.

## Numbers, dates, money

- Currency is tögrög, written **₮** after the number: 10,000₮.
- Lunar-calendar holidays (Tsagaan Sar, Buddha Day, Chinggis Khaan Day) move every year and are confirmed by the Government. Computed dates must be flagged as computed, never presented as official.
- Long-term money comparisons should use Mongolia's long-run inflation (about 8% over 30 years), not today's rate held constant.

## Check before delivering

1. Search the text for о/у where ө/ү belongs.
2. Read titles as a cold reader.
3. Check every example: is it Ulaanbaatar-real, or a steppe default?
4. Render and look at the actual page or frame. Text clipping and missing glyphs are invisible in code.
