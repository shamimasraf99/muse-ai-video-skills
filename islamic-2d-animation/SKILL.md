---
name: islamic-2d-animation
description: Make viral Islamic 2D silhouette motivational reels in Bengali — dark night palette, faceless figures, glowing light motifs, on-screen Bengali text, calm voiceover, no music. Vertical 9:16. Use when the user asks for an Islamic motivational video, a namaz/sajda/du'a reel, or a video "like the namaz reel" / in this 2D silhouette style.
---

# Islamic 2D Silhouette Animation

## When to use

Use this skill when the user wants an Islamic motivational reel in the flat 2D silhouette style: a short Bengali message about namaz, sajda, du'a, sabr, or tawakkul, told in 8–12 short lines over dark, glowing night scenes. This is a different look from the 3D cartoon story reels (e.g. "মাদ্রাসার ছাত্রের স্বপ্ন", "ডিজিটাল মাদ্রাসা") — flat vector silhouettes, not 3D characters.

## Reference video (analyzed 2026-12-03)

Source the user provided: `~/workspace/user/media_library/video/74/7400b27e3525d6f376d82abe6e0e4e71baef20006551ae03f9222c7a23cf1055.mp4` — a namaz/sajda motivational reel. Frame contact sheet: `references/contact-sheet.jpg`.

## Second reference — "Jubair Talks" reel (analyzed 2026-12-03)

Same flat 2D silhouette style, different message. Source: Facebook reel https://www.facebook.com/reel/2183088232321730/ by Jubair Talks, posted 2026-12-02, caption "এখন যদি তুমি নামাজ না পড়ো তাহলে আর কবে পড়বে?" (5080 likes, 35 comments). Narration: youth thinks "enjoy now, pray in old age" — but in old age weakness makes even bowing/prostration impossible, and reaching the mosque becomes hard. Visual motifs: lone figure on a prayer mat under a large clock (~4 o'clock) → young people celebrating under lights → hourglass against a starry sky → elderly hunched silhouette with a cane at sunset → elderly figure walking toward a mosque silhouette at dusk. Same rules as above (faceless silhouettes, dark palette, one light source per scene, slow pacing, Bengali narration + on-screen text, no music). The user wants to make videos of this type — see the namaz-sajda remake (~/workspace/video-scripts/namaz-sajda-reel/) built in this style.

**Technical specs (verified with ffprobe):** 25.8 s, 720×1280 (9:16 vertical), 30 fps, H.264 + AAC stereo 44.1 kHz, ~1.7 MB. Audio is a single Bengali voiceover track (mean −16.9 dB, max −1.5 dB) — no music.

**Scene breakdown** (each line is spoken by the voiceover AND shown as on-screen text):

| Time | Visual | Text (voiceover line) |
|---|---|---|
| 0:00–2:00 | Clock tower at night, two silhouettes, glowing clock face | নামাজকে জীবনের একটা কাজ মনে করবেন না। |
| 2:00–4:00 | Rain over a mosque, glowing doorway | নামাজকে জীবনের আশ্রয় বানান। |
| 4:00–7:00 | Crowd of silhouettes at dusk, two street lamps | দুনিয়ার মানুষ হয়তো আপনার কষ্ট বুঝবে না |
| 7:00–9:00 | Figure in sujood by a window, shaft of light | কিন্তু আপনি যখন সেজদায় যাবেন |
| 9:00–11:30 | Heavenly light beam and stars over the prostrating figure | তখন আপনার রব আপনার কথা শুনবেন। |
| 11:30–14:30 | Lone figure under a starry sky | মনের ভেতরে যে কথাগুলো কাউকে বলতে পারেন না |
| 14:30–16:30 | Figure raising hands in du'a, crescent moon, golden particles rising | সেগুলো আল্লাহর কাছে বলুন। |
| 16:30–17:30 | Transition | বিশ্বাস করুন |
| 17:30–20:00 | Sujood silhouette, dark blue | সেজদা শুধু কপাল মাটিতে রাখার নাম নয়। |
| 20:00–24:00 | Glowing cracked heart, then a figure walking a lit path to a mosque at dawn | সেজদা হলো ভাঙা হৃদয় নিয়ে আল্লাহর কাছে ফিরে যাওয়া |

## Visual style rules

- **Figures:** solid black silhouettes, completely faceless. No facial features, no detailed bodies. Crowds are rows of simple head-and-shoulder shapes.
- **Palette:** dark night blues (deep navy, teal-blue) with warm amber/gold light as the only accent — glowing clock, lamps, windows, moon, heart, dawn sky. One light source per scene.
- **Light motif:** light = hope/Allah's attention. Every scene has a single glow: clock face, mosque doorway, street lamps, window beam, heavenly beam, moon, cracked heart, dawn horizon.
- **Composition:** figure(s) low in frame, large empty sky above; text sits in the middle third. Lots of negative space — never cluttered.
- **Motion:** almost still images with slow, subtle life — falling rain, rising golden particles, twinkling stars, slow push-in. No fast cuts, no camera shake. Transitions are slow crossfades/dissolves.
- **Pacing:** 2–3.5 s per line, ~10 lines in ~26 s. Each line gets its own scene; the scene changes when the line changes.
- **Text:** white Bengali text, centered, middle of frame, with a soft dark shadow/outline for readability. **Font: Hind Siliguri** (user's standing preference, installed 2026-12-03 in `~/.local/share/fonts/`; also in `~/workspace/fonts/hind-siliguri/`). Keep text inside the vertical safe zone — away from the top/bottom 15% where app UI covers it.
- **Resolution:** 720×1280 is enough for this style (flat vector look); render 1080×1920 when the source art supports it.

## Audio rules

- **Voiceover only — no music, ever.** Calm, slow, sincere Bengali delivery, one line per scene. Use Cartesia TTS with a Bangladeshi Bengali voice; verify the voice ID against the live list first (see `cartesia_voice_check` skill). For this solemn style a gentle masculine voice (e.g. Kian) usually fits; confirm with the user if unsure.
- No sound effects except very light ambient ones if the scene asks for it (e.g. faint rain) — optional, never over the voice.

## Islamic boundaries (non-negotiable)

From the user's earlier study of the viral Islamic 2D stick-figure method, and applying to this style too:

- No depiction of Prophets, Sahaba, or the first three generations — no human figures representing them at all.
- Accurate Salah postures when showing prayer (sujood: forehead, nose, both hands, both knees and toes on the ground; ruku and qiyam correct if shown).
- Faceless figures only — never draw faces.
- No music. No romantic or inappropriate imagery. Keep the message about Allah, prayer, patience and hope.

## Production pipeline (how to build one)

1. **Script:** 8–12 short Bengali lines, one idea per line, one scene per line. Hook in line 1, emotional turn in the middle, closing line with the core lesson. Total ~25–30 s for a short reel, ~60 s for a 1-minute version.
2. **Voiceover:** Cartesia TTS, one clip per line (follow `cartesia_voice_check`: verify the voice ID live, then synthesize). Keep delivery slow and calm.
3. **Visuals:** one still image per scene in the flat silhouette style (generate with the image tool: "flat 2D vector silhouette, dark navy night, single warm golden light source, faceless black figures, minimalist, vertical 9:16"). One image per line — the scene holds while its line is spoken.
4. **Assembly:** ffmpeg slideshow (see `ffmpeg-essentials`, `vertical-shorts`, `captions-subtitles` skills): each image for its line's duration, crossfade between scenes, voiceover clips laid end to end, Bengali text burned in with libass using Hind Siliguri. No music track.
5. **QA:** check with the `video-qa` skill (probe for black frames, loudness, caption legibility, audio alignment). Verify duration, 9:16, and that the text is readable on a phone screen.

## Notes

- This style works best for short, emotional, single-message reels (namaz, du'a, sabr, hope). For story reels with characters and plot, use the 3D cartoon style instead (see the "মাদ্রাসার ছাত্রের স্বপ্ন" / "ডিজিটাল মাদ্রাসা" reels).
- The reference video's exact font could not be confirmed from frames alone; Hind Siliguri is the user's chosen font for all Bengali video text going forward.
