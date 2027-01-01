---
name: ffmpeg-skill
description: ffmpeg-skill v5.0.0 (kajisho5/ffmpeg-skill, MIT) installed 2026-12-25 for owner rocks — one-command FFmpeg video editing with built-in output checks. Use when user says "ffmpeg-skill দিয়ে edit করো", or for quick post-processing of finished videos: WhatsApp small copy (--max-mb/--smaller), loudness set/measure to -14 LUFS, platform check (shorts/tiktok/reels/youtube), vertical reframe, captions from SRT, pause/ums removal, make short from long talk, look contact-sheet/strip QA. Not a replacement for Remotion/HyperFrames builds — this is finishing/QA/conversion of existing files.
---

# FFmpeg Skill (kajisho5/ffmpeg-skill v5.0.0)

Installed 2026-12-25, tested same day. MIT license, no cloud, no API key,
nothing uploaded. Needs FFmpeg 6.1+ (VM has FFmpeg 9.1, Node v24.22.1).

## Install / invoke

- Durable install: `~/workspace/tools/ffmpeg-skill/`
  (`npm install ffmpeg-skill`, version **5.0.0**)
- Binary: `~/workspace/tools/ffmpeg-skill/node_modules/.bin/ffmpeg-skill`
  (alias it `FS=...` in shell; not on PATH)
- User invoke phrase: **"ffmpeg-skill দিয়ে edit করো"**
- Help: `$FS --help`, `$FS edit --help`, `$FS <tool> --help`, `$FS tools`
- Every written file is re-opened and checked (size/shape/duration/fps/
  loudness/limit); failures are reported first. Source file never touched;
  existing output replaced only with `--overwrite`.

## Main commands

- `edit in.mp4 -o out.mp4 [wishes...]` — many changes, one encode:
  `--from/--to/--only/--cut`, `--frame 9:16|1:1|4:5|16:9` (follows face),
  `--for shorts|tiktok|reels|youtube` (frame+loudness+length),
  `--captions subs.srt|auto`, `--title "..."`, `--text "X@1-4"`,
  `--logo logo.png`, `--lufs -14`, `--music song.mp3`, `--no-pauses`,
  `--no-ums`, `--speed 2`, `--max-mb 10`, `--smaller`, `--size 720p`,
  crossfade join of several clips, gif/mp3/frame.jpg/srt outputs.
- `make short talk.mp4` — talking video → vertical clip: pauses/ums out,
  face kept in frame, word captions (needs speech model, see below).
  Lists sentences first; `--keep NUMBERS` picks which to keep.
- `look in.mp4 -o sheet.png [--strip]` — contact sheet / timeline strip
  picture + scene-change moments. Good for QA of long videos.
  `--safe shorts` shades platform UI zones.
- `review talk.mp4` — browser editor (strike a word = cut there).
  Interactive; only useful with owner at a browser.
- `prove "ffmpeg ..."` — dry-run what a raw ffmpeg command would make.
- 41 single-purpose tools: `loudness`, `check`, `caption`, `cut`, `fit`,
  `export`, `audio`, `color`, `graphics`, `probe`, `verify`, `silence`,
  `scenes`, `broll`, `batch`, etc. (`$FS tools` lists all.)

## Recipes for rocks

```bash
FS=~/workspace/tools/ffmpeg-skill/node_modules/.bin/ffmpeg-skill

# Loudness measure only (no file written)
$FS loudness video.mp4 --measure-only
# → measured: -14.1 LUFS, TP -1.4 dBTP, LRA 3.5 LU (+ JSON)

# Loudness set to YouTube/TikTok standard (two-pass EBU R128)
$FS loudness video.mp4 -o video-loud.mp4 --lufs -14 --tp -1
# or inside edit:  $FS edit in.mp4 -o out.mp4 --lufs -14

# Platform check before upload (duration/aspect/codec/loudness/size)
$FS check video.mp4 --platform shorts   # or tiktok / reels / youtube

# WhatsApp small copy under a size cap (see Limits — resolution drops)
$FS edit master.mp4 -o whatsapp.mp4 --max-mb 10 --lufs -14
$FS edit master.mp4 -o whatsapp.mp4 --smaller

# Vertical version for Shorts/TikTok from a 16:9 video
$FS edit long.mp4 -o vertical.mp4 --for shorts

# Captions burned in from SRT (Bangla: verify conjuncts in a still after)
$FS edit in.mp4 -o out.mp4 --captions subs.srt

# Short clip from long video / pause removal
$FS edit long.mp4 -o clip.mp4 --from 0:15 --to 0:45 --no-pauses
$FS make short talk.mp4 --max-seconds 60

# QA contact sheet / timeline strip
$FS look video.mp4 -o sheet.png
$FS look video.mp4 -o strip.png --strip
```

## Speech / captions-auto

- `--captions auto` and `make short` word captions need a speech model.
  Built-in: `$FS setup speech` downloads Whisper small (250 MB) or
  base (78 MB) — **not downloaded** (owner already has faster-whisper).
- Existing setup: `~/workspace/tools/whisper` (faster-whisper 1.2.1,
  wrapper prints timestamped lines, not JSON).
- Plug-in route: env `FFMPEG_SKILL_LISTENER` takes a command line like
  `whisper-cli -m small.bin -ojf -of {out} -l {language:auto} -f {wav}`
  (docs/listeners.md in repo). Our wrapper's output format differs, so
  an adapter script would be needed before `--captions auto` works with
  it. Until then: transcribe with `~/workspace/tools/whisper`, make SRT,
  burn with `--captions subs.srt` — or keep using Remotion karaoke
  captions as in Faceless Reel Style (preferred for student reels).

## Tested 2026-12-25 (Binary Subtraction WhatsApp copy, 720×1280, 169.1s, 7.6 MB)

Test folder: `~/workspace/your_files/ffmpeg-skill-test/`
(original untouched — md5 verified identical after tests)

1. `loudness --measure-only` → **-14.07 LUFS, TP -1.42 dBTP, LRA 3.5**
   in 19.4s. Matches build report (-14.05 LUFS). ✅
2. `check --platform shorts` → **11 checks, 0 failed, 2 warnings**
   (720p below 1080 short-side guidance; colour tag bt709/iec61966-2-1)
   in 17.4s. ✅
3. `edit --max-mb 3 --lufs -14` → 3.0 MB file in 57.0s, **but resolution
   crushed to 236×420** and its own check flagged true peak -0.32 dBTP
   (wanted -1). Honest self-report, poor result at aggressive cap. ⚠️
4. `look --strip` → timeline strip PNG + 19 scene-change moments
   in 13.3s. ✅

## Limits (honest)

- `--max-mb` aggressive caps shrink resolution hard to stay clear
  (3 MB for 169s → 236×420). For WhatsApp copies prefer moderate caps
  (e.g. 10 MB) or `--smaller`, and always eye-check a still. Long-video
  WhatsApp copies still better made as 854×480 encode (Roman Empire
  30 MB lesson) unless cap is generous.
- Loudness measure/check decode the whole file: ~17–19s for a 2:49 reel.
  Fine, but not instant on 10+ min videos.
- `--captions auto` not working yet (no speech model downloaded;
  faster-whisper adapter not written). SRT burn-in works.
- Bangla caption/title text rendering not yet eye-tested — check
  conjuncts in a still before delivering, same rule as always.
- Editing/finishing tool only: no motion graphics, no karaoke marker
  captions, no scene building. Remotion/HyperFrames remain the builders;
  ffmpeg-skill is for convert/check/loudness/small-copy/QA finishing.
- `review` browser editor untested (needs owner interaction).
