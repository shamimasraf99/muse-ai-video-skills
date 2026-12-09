<div align="center">

# 🎬 Muse AI Video Skills

### 🎥 ৫১টি বিশেষজ্ঞ ভিডিও তৈরির স্কিল — একসাথে সব কাজের জন্য

**Remotion • HyperFrames • FFmpeg • MoviePy • Bangla Story • Voiceover • Captions • Publishing**

[![GitHub Repo](https://img.shields.io/badge/GitHub-muse--ai--video--skills-181717?logo=github)](https://github.com/shamimasraf99/muse-ai-video-skills)
[![Skills](https://img.shields.io/badge/Skills-51-purple)](#-কি-কি-স্কিল-আছে)
[![License](https://img.shields.io/badge/License-Open%20Source-22c55e)](#)
[![Bangla](https://img.shields.io/badge/বাংলা-Supported-brightgreen)](#)

</div>

---

## ✨ Muse AI Video Skills কী?

**Muse AI Video Skills** হলো একটি সম্পূর্ণ ভিডিও-প্রোডাকশন স্কিল লাইব্রারি। এর মাধ্যমে AI Agent ভিডিও বানানো থেকে শুরু করে এডিটিং, ক্যাপশন, ভয়েসওভার, রেন্ডারিং, থাম্বনেইল এবং সোশ্যাল মিডিয়া এক্সপোর্ট পর্যন্ত অনেক কাজ করতে পারে।

> 🎯 **সবচেয়ে সহজ উপায়:** শুধু রিপোজিটরি লিংক পাঠিয়ে বলুন—
>
> > **“এই রিপোজিটরি থেকে সব ভিডিও স্কিল ইনস্টল ও অ্যাক্টিভ করো। এরপর ভিডিও তৈরি ও এডিটিং কাজে এই স্কিলগুলো ব্যবহার করো।”**

---

## 🚀 প্রথম সেটআপ

### ১️⃣ Muse AI Agent খুলুন

Claude, GitHub Copilot বা Muse AI-এর Agent/Skill চালু করা যায় এমন পরিবেশে GitHub রিপোজিটরি খুলুন অথবা এজেন্টকে রিপোজিটরি লিংক দিন:

```text
https://github.com/shamimasraf99/muse-ai-video-skills
```

### ২️⃣ এই মেসেজটি পেস্ট করুন

```text
এই GitHub রিপোজিটরির লিংকটি পড়ো:
https://github.com/shamimasraf99/muse-ai-video-skills

এই রিপোজিটরির সব 51টি স্কিল ডাউনলোড, ইনস্টল এবং অ্যাক্টিভ করো।
প্রতিটি SKILL.md পড়ে নাম ও description বুঝে নাও।
রুটিন, ভিডিও এডিটিং, Remotion, FFmpeg, ক্যাপশন, ভয়েসওভার এবং
ভিডিও প্রকাশের কাজের জন্য প্রয়োজনীয় স্কিলগুলো ব্যবহারযোগ্যভাবে configure করো।
সব স্কিল যোগ হওয়ার পর সংক্ষিপ্তভাবে কোণ কোণ স্কিল অ্যাক্টিভ হয়েছে বলো।
```

### ৩️⃣ প্রয়োজনীয় টুল যাচাই করুন

সবচেয়ে সাধারণ কাজের জন্য এই টুলগুলো দরকার হতে পারে:

```bash
ffmpeg -version
ffprobe -version
node --version
python --version
```

Missing হলে:

```bash
# Windows
winget install Gyan.FFmpeg

# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt update && sudo apt install ffmpeg
```

> ⚠️ Remotion-এর জন্য Node.js, Python/MoviePy-এর জন্য Python এবং FFmpeg-এর জন্য নিজ নিজ প্রয়োজনীয় রানটাইম ইনস্টল থাকতে হবে।

---

## 🧠 Agent কীভাবে কাজ করবে?

সব ভিডিও প্রম্পটের শুরুতে **Video Editing Router** সবচেয়ে উপযুক্ত কাজের পথ বেছে নেবে:

```text
প্রম্পট
  ↓
ভিডিও কাজ চিহ্নিত করা
  ↓
সঠিক স্কিল নির্বাচন
  ↓
প্রিভিউ / ড্রাফট তৈরি
  ↓
ভিডিও QA
  ↓
ফাইনাল রেন্ডার ও ডেলিভারি
```

### উদাহরণ প্রম্পট

```text
একটি 30 সেকেন্ডের vertical product ad বানাও।
1080×1920, Reels-এর জন্য। বাংলায় ক্যাপশন ও English voiceover থাকবে।
আমার brand color হলো #7C3AED।
```

```text
এই MP3 এবং matching SRT থেকে একটি polished Bengali story video বানাও।
আরেকটি 9:16 Bangla Shorts version এবং YouTube Shorts thumbnail তৈরী করো।
```

```text
এই ভিডিও ক্লিপটি trim করে প্রথম 15 সেকেন্ড রাখো,
বাংলা সাবটাইটেল অ্যাড করো এবং TikTok-এর জন্য 1080×1920 বানাও।
```

---

## 🧰 কি কি কাজ করতে পারবে

| বিভাগ | Agent-এর ক্ষমতা |
|---|---|
| 🎬 ভিডিও নির্মাণ | নতুন Remotion composition, animation, explainer, product demo ও story video |
| ✂️ ভিডিও এডিটিং | Trim, cut, merge, speed change, resize, compression ও format conversion |
| 📝 ক্যাপশন | SRT/WebVTT, burned-in captions, animated subtitle এবং বাংলা শেপিং যাচাই |
| 🎙️ ভয়েস ও অডিও | TTS, dubbing, narration, background music, ducking ও loudness mixing |
| 🎞️ কার্টুন ও ম্যানিম | 2D cartoon, Islamic animation, Manim-এর মাধ্যমে math/technical visual |
| 📱 শর্টস ও সোশ্যাল | 9:16 Shorts/Reels/TikTok, platform export এবং publishing workflow |
| 🖼️ থাম্বনেইল | Cover, thumbnail ও social preview design |
| 📊 Motion Design | Charts, typography, lower thirds, transitions, branded motion graphics |
| 🔍 Quality Control | ফ্রেম, resolution, fps, duration, audio-sync এবং final MP4 QA |
| 🎨 কনভার্সন | Remotion → HyperFrames, Figma assets ও React-based প্রজেক্টে integration |

---

## 📦 ৫১টি স্কিল

> নিচের নামগুলো রিপোজিটরিতে থাকা স্কিল ফোল্ডারের ঠিক নাম।

| Category | Skills |
|---|---|
| **Routing & Planning** | `video-editing-router`, `video-planning`, `video-editing-skill`, `video-qa`, `cut-the-curve` |
| **Remotion Core** | `remotion-create`, `remotion-studio`, `remotion-best-practices`, `remotion-captions`, `remotion-elements`, `remotion-interactivity`, `remotion-markup`, `remotion-render`, `remotion-upgrade`, `remotion-docs` |
| **Remotion Workflows** | `remotion-programmatic-video`, `remotion-saas`, `remotion-to-hyperframes`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry` |
| **Editing & Media** | `ffmpeg-essentials`, `moviepy-python-video`, `audio-mixing`, `captions-overlay`, `captions-subtitles`, `reverse-any-video`, `slideshow`, `seam-craft` |
| **Motion & Design** | `motion-design-craft`, `motion-doctrine`, `style-sampling`, `oversized-cursor`, `figma`, `thumbnails`, `manim-skill` |
| **Video Formats** | `vertical-shorts`, `screen-recording-demos`, `cartoon-video-maker`, `islamic-2d-animation`, `bangla-story-video-builder`, `changelog-video` |
| **Voice & Voiceover** | `voiceover-tts`, `cartoon-voice-over`, `cartesia_voice_check` |
| **Publishing & Platform** | `platform-export`, `social_publishing_published_additions`, `facebook_nested_reply_check` |

> ✅ Agent প্রথমে `video-editing-router` দিয়ে কাজের ধরন বুঝে সবচেয়ে ছোট ও কার্যকর স্কিল রুট বেছে নেয়। সব কাজের শেষে সাধারণভাবে `video-qa` ব্যবহার করা হয়।

---

## 🔰 বলদায়েবত, কোন কাজের জন্য কোন স্কিল

| আপনি যা চান | ব্যবহারযোগ্য skill |
|---|---|
| কোনো নতুন ভিডিওর পরিকল্পনা | `video-planning` → সংশ্লিষ্ট production skill |
| ট্রিম, কাট, রিসাইজ, কমপ্রেস, ফরম্যাট পরিবর্তন | `ffmpeg-essentials` |
| ব্যাখ্যামূলক ভিডিও বা animated chart | `remotion-programmatic-video`, `motion-design-craft` |
| নতুন Remotion প্রজেক্ট | `remotion-create`, `remotion-studio` |
| কাস্টম React animation / caption | `remotion-markup`, `remotion-elements`, `remotion-captions` |
| বাংলা গল্পের MP3 + SRT থেকে 9:16 ভিডিও | `bangla-story-video-builder` |
| Subtitle বা burnt-in caption | `captions-subtitles`, `captions-overlay`, `remotion-captions` |
| Voiceover বা dubbing | `voiceover-tts`, `audio-mixing` |
| 1080×1920 Shorts/Reels/TikTok | `vertical-shorts`, `platform-export` |
| Screen walkthrough/video demo | `screen-recording-demos` |
| Thumbnail বা cover | `thumbnails` |
| Python দিয়ে editing/overlay | `moviepy-python-video` |
| গণিত বা technical animation | `manim-skill` |
| Remotion থেকে HyperFrames | `remotion-to-hyperframes`, `hyperframes-*` |
| চূড়ান্ত quality check | `video-qa` |

---

## 🔒 নিরাপদ কাজের নিয়ম

এই স্কিল প্যাকটি ডিফল্টভাবে এই নীতিগুলো মেনে চলে:

- মূল source ফাইল overwrite করবে না
- বড় রেন্ডারের আগে low-quality preview দেখাবে
- captions এবং spoken words mismatch হলে অনুমান করবে না
- ব্র্যান্ড/অন্য সৃষ্টিশীলকের distinctive character কপি করবে না
- virality বা earnings-এর নিশ্চয়তা দেবে না
- ফাইনাল ডেলিভারির আগে resolution, fps, duration ও audio sync verify করবে

---

## 🗂️ রিপোজিটরি স্ট্রাকচার

```text
muse-ai-video-skills/
├── video-editing-router/SKILL.md
├── video-planning/SKILL.md
├── remotion-create/SKILL.md
├── remotion-studio/SKILL.md
├── bangla-story-video-builder/
│   ├── SKILL.md
│   └── template/
├── ffmpeg-essentials/SKILL.md
├── captions-subtitles/SKILL.md
├── voiceover-tts/SKILL.md
├── vertical-shorts/SKILL.md
└── … এবং আরও অনেক skill folders
```

---

## 🧾 Quick Activation Prompt

কপি করে Muse AI / Agent-এ পাঠান:

```text
Use https://github.com/shamimasraf99/muse-ai-video-skills

Load the video-editing-router first for every video task.
Then load only the smallest set of companion skills needed for the job.
Before final delivery, always load and run video-qa.
Confirm the active skills and required dependencies before starting.
```

---

## 👤 Maintainer

**Shamim Asraf**  
GitHub: [@shamimasraf99](https://github.com/shamimasraf99)

<div align="center">

### 🎬 Muse AI দিয়ে ভাবনা থেকে প্রোডাকশন—এক স্কিল প্যাকেই

[![Explore the Repository](https://img.shields.io/badge/Explore-Muse%20AI%20Video%20Skills-7c3aed?style=for-the-badge&logo=github)](https://github.com/shamimasraf99/muse-ai-video-skills)

</div>
