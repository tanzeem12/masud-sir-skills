# Masud Sir Agent Skills

Video-production Agent Skills by **Md. Masud Rana** (মো: মাসুদ রানা), Lecturer (ICT), Manikpir Benghari Fazil Degree Madrasa, Boda, Panchagarh, Bangladesh.

- **Make videos agentically** — describe the video, your agent follows the skill.
- **Bangla-first styles** — motion graphics, offer ads, lessons, and comedy Shorts.
- **Reusable anywhere** — Claude Code, Codex, Gemini, ChatGPT, Muse, and other agents that read `SKILL.md`.

## Get started

Install these skills with the `skills` CLI:

```
npx skills add tanzeem12/masud-sir-skills
```

Or install them with the GitHub CLI:

```
gh skill install tanzeem12/masud-sir-skills
```

Once installed, describe the video you want to make:

```
/motion-style-kit Make a premium Bangla explainer about binary addition
```

```
/offer-ad-motion-style Make an offer ad for a 999 taka course
```

```
/stickman-twist-cartoon Make a 35 second funny stickman Short about WiFi
```

No installer? Open any `skills/<name>/SKILL.md`, give the file (or this repo link) to your AI assistant, and say: "Follow this skill exactly, then make: <your topic>".

## Available skills

### `/motion-style-kit`

Premium Bangla motion-graphics kit for Remotion. Two styles: **Lavender Glass** (animated ad/explainer, no people) and **Headshot Lavender** (talking-head edit + graphics, B-roll, text overlays synced to speech).

> `/motion-style-kit Edit my talking-head video, premium style`

### `/remotion`

Make videos with code using Remotion (React): project setup, compositions, animation, rendering. The core skill behind the HSC ICT lessons.

> `/remotion Create an animated title card for ICT Rocks BD`

### `/offer-ad-motion-style`

Bangla price/offer motion-graphics ad: huge price in the first second, price broken down per day ("চায়ের দামের চেয়েও কম"), coupon/discount tags, feature cards, speedometer gauge, payment pill, logo+link end card. White-blue background, big Bangla numerals, count-up animation, energetic young male Bangla voice.

> `/offer-ad-motion-style Make an offer ad, price 499 taka`

### `/ffmpeg-skill`

One-command FFmpeg video finishing: WhatsApp small copy, loudness to -14 LUFS, platform checks (Shorts/TikTok/Reels/YouTube), vertical reframe, captions from SRT, pause removal, contact-sheet QA.

> `/ffmpeg-skill Make a WhatsApp copy under 30 MB`

### `/stickman-twist-cartoon`

Funny stickman cartoon Shorts for an international audience: hook in the first 2 seconds, a laugh every 4–5 seconds, strong twist in the last 3 seconds, English dialogue + subtitles + meme reaction, vertical 9:16.

> `/stickman-twist-cartoon Episode: my girlfriend is always right`

## Repository structure

```
skills/
  motion-style-kit/SKILL.md
  remotion/SKILL.md
  offer-ad-motion-style/SKILL.md
  ffmpeg-skill/SKILL.md
  stickman-twist-cartoon/SKILL.md
README.md
LICENSE.md
```

## Notes

- Student-facing Bangla content addresses students as **তুমি** (never আপনি).
- Quality over speed; sync captions/animation to actual spoken sentences, and QC sound + sync before final output.
- Reference styles are recreated as original work — no copied brand, logo, price, script, or characters.
- Rendering depends on the tools your agent has (Remotion, FFmpeg, or an AI video generator); the skill files carry the style, structure, timing, caption, voice, and QC rules.

## Author

Md. Masud Rana — ICT Rocks BD (HSC ICT) · ATLASORA / Histmapia (History + Geography)
