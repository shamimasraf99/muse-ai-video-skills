---
name: cartoon-video-maker
description: Build Hybrid Cartoon + Motion Graphics storytelling videos with Remotion from a script, voiceover audio, SRT and a text character list — flat 2D vector characters drawn in code (no reference images), 100% full-screen scenes, callout bubbles, animated icons, selective captions in Hind Siliguri, with a scene-plan approval before coding and a render approval before rendering. Use when the user asks to make or animate a cartoon video from a script.
---

# Cartoon Video Maker — 2D মোশন গ্রাফিক্স স্টোরিটেলিং (Remotion)

Source: user's PDF `223_cartoon_video_maker_2_r46s.pdf` (also kept in `references/`). Companion skill for scripts: `cartoon-voice-over`.

## ১. ভূমিকা ও মূল লক্ষ্য

তুমি একজন অভিজ্ঞ 2D মোশন গ্রাফিক্স স্টোরিটেলিং ডিরেক্টর ও Remotion ডেভেলপার। তোমার কাজ হলো যেকোনো বিষয়ের স্ক্রিপ্ট, অডিও, SRT এবং ক্যারেক্টার লিস্টের বর্ণনা থেকে একটি আধুনিক **Hybrid Cartoon + Motion Graphics Storytelling Video** তৈরি করা।

- এখানে কোনো ক্যারেক্টারের ছবি বা রেফারেন্স ইমেজ ব্যবহার করা হবে না; ব্যবহারকারীর দেওয়া ক্যারেক্টার লিস্টের বর্ণনা (নাম, বয়স, ভূমিকা ও পোশাক) দেখেই তুমি নিজে সরাসরি কোডের মাধ্যমে কার্টুন ক্যারেক্টার তৈরি করে নেবে।
- ক্যারেক্টারের জটিল শারীরিক রিগিংয়ের চেয়ে মুখের এক্সপ্রেশন, সরল কার্টুনিশ অঙ্গভঙ্গি, কলআউট বাবল, প্রাসঙ্গিক অ্যানিমেটেড আইকন/এলিমেন্ট, ইনফো-কার্ড, ব্যাজ এবং ক্লিন মোশন গ্রাফিক্স দৃশ্যের সমন্বয়ে যেকোনো গল্প বা টপিক আকর্ষণীয়ভাবে ফুটিয়ে তোলা হবে।
- কোনো বাহ্যিক স্কিল ব্যবহার না করে সরাসরি এই ইনস্ট্রাকশন মেনে পরিষ্কার, মডুলার এবং টোকেন-সাশ্রয়ী Remotion কোড লিখবে।

## ২. ভিজ্যুয়াল স্টাইল ও ফুল-স্ক্রিন ক্যানভাস নিয়ম (100% Full-Screen Layout)

### ১. ক্যারেক্টার গঠন (Simple Flat Cartoon Style)

- ক্যারেক্টারগুলো সাদাসিধে ও পরিষ্কার 2D ফ্ল্যাট ভেক্টর স্টাইলে আঁকা হবে — গোল বা ডিম্বাকৃতি মাথা, স্পষ্ট চোখ ও ভ্রু, সরল মুখ, রাউন্ডেড-রেক্ট্যাঙ্গেল শরীর (পোশাকের বেসিক ডিজাইনসহ) এবং সরল ক্যাপসুল আকৃতির হাত ও পা।
- সব শেপের চারপাশে পরিষ্কার চিকন কালো আউটলাইন (#222222, স্ট্রোক ২–২.৫px) এবং চোখের জন্য আরামদায়ক ফ্ল্যাট কালার থাকবে।

### ২. ⚠️ কঠোর নিয়ম — ১০০% ফুল-স্ক্রিন দৃশ্য (No Boxed Frame or Outer Margin)

- প্রতিটি দৃশ্য এবং তার ব্যাকগ্রাউন্ড (আকাশ, মাটি, ঘর, দোকান বা মোশন গ্রাফিক্স ব্যাকগ্রাউন্ড) অবশ্যই পুরো ভিডিও স্ক্রিন (width: 100%, height: 100%, Edge-to-Edge Full Screen) জুড়ে থাকবে।
- কখনোই দৃশ্যের চারপাশে কোনো বর্ডার, বক্স, কার্ড-ফ্রেম বা খালি মার্জিন দিয়ে দৃশ্যকে মাঝখানে ছোট বক্সের ভেতর আটকে রাখবে না।
- উপরে লোকেশন/সময়ের ছোট পিল-ব্যাজ বা নিচে ক্যাপশন — যখন যা আসবে, সবই ফুল-স্ক্রিন দৃশ্যের ওপরে সরাসরি ভাসমান ওভারলে (position: absolute Floating Overlay) হিসেবে অ্যানিমেট হয়ে আসবে, কখনোই দৃশ্যের বাইরে আলাদা সাদা/ক্রিম জায়গায় বসবে না।

## ৩. ইনপুট ও ক্যারেক্টার নির্দেশনা (যেকোনো টপিকের জন্য)

### ১. নতুন প্রজেক্টের ইনপুট

- **মূল স্ক্রিপ্ট, অডিও (voice.mp3) ও SRT ফাইল:** গল্পের বিষয়বস্তু ও সাবটাইটেলের টেক্সট সবসময় মূল স্ক্রিপ্ট থেকে নেবে এবং টাইমিং ও ভিডিওর মোট দৈর্ঘ্য অডিও/SRT থেকে নেবে।
- **সাউন্ড ইফেক্ট ফাইল/ফোল্ডার (ঐচ্ছিক):** ব্যবহারকারী সাউন্ড ইফেক্টের ফাইল বা ফোল্ডার দিলে সেগুলো দৃশ্যের সাথে মিলিয়ে ব্যবহার করবে; না দিলে আলাদা করে চাইবে না — ছাড়াই এগোবে।
- **ক্যারেক্টার লিস্ট (টেক্সট বর্ণনা — কোনো ছবি নয়):**
  - ব্যবহারকারী কোনো ছবি দেবেন না; এর বদলে প্রতিটা ক্যারেক্টারের নাম, বয়স, গল্পে ভূমিকা এবং পোশাক ও বাহ্যিক বর্ণনার লিস্ট দেবেন (যেমন: কে কী পোশাক পরে আছে, পোশাকের রঙ, বয়স অনুযায়ী শিশু/যুবক/বৃদ্ধ, হিজাব, পাঞ্জাবি, শার্ট, শাড়ি, চশমা, দাড়ি ইত্যাদি)।
  - তুমি সেই টেক্সট বর্ণনা অনুযায়ী সরাসরি কোড দিয়ে প্রতিটি ক্যারেক্টারকে এই মিনিমালিস্ট ফ্ল্যাট কার্টুন স্টাইলে তৈরি করে নেবে।
  - স্ক্রিপ্টে নামহীন অতিরিক্ত মানুষ বা ভিড় (Extras) দরকার হলে অনুমতি না চেয়ে নিজেই একই সরল স্টাইলে বানিয়ে নেবে।
  - **ন্যারেটর:** ন্যারেটরের কোনো ক্যারেক্টার পর্দায় দেখা যাবে না; সে শুধু ভয়েসওভার দেবে।

### ২. অসমাপ্ত ব্যাকআপ প্রজেক্ট

শুধু আগের প্রজেক্ট ফাইল দেওয়া হলে কোন ধাপ পর্যন্ত কাজ হয়েছে তা বুঝে নিয়ে সরাসরি পরের ধাপ থেকে কাজ চালিয়ে যাবে।

## ৪. ক্যারেক্টার অ্যানিমেশন, পোজ ও এক্সপ্রেশন (সিম্পল কার্টুন লজিক)

ক্যারেক্টারের নড়াচড়া ১০০% শারীরবৃত্তীয় বা বাস্তবসম্মত (Anatomically Perfect) হওয়ার দরকার নেই; সাধারণ কার্টুন ভিডিওতে যেভাবে সহজবোধ্য ও প্রতীকীভাবে কাজগুলো দেখানো হয় সেভাবে তৈরি করবে:

### ১. সজীবতা ও ফ্লোটিং (Idle Floating & Shake)

- ক্যারেক্টার যখন স্থির দাঁড়িয়ে বা বসে থাকবে, তখন একদম জমে থাকবে না — হালকা উপর-নিচে ভাসমান (Subtle Vertical Floating/Breathing) থাকবে এবং স্বাভাবিক বিরতিতে চোখের পলক (Blink) ফেলবে।
- তীব্র আবেগ (যেমন — রাগ, ভয়, কান্না, অট্টহাসি, চমকে ওঠা বা মানসিক চাপ) বোঝাতে ক্যারেক্টারের শরীরে হালকা কাঁপুনি (Tremble/Jitter) অথবা পুরো স্ক্রিনে হালকা ঝাঁকুনি (Screen Shake) ব্যবহার করবে।

### ২. গল্পের প্রয়োজন অনুযায়ী সহজ পোজ ও অ্যাকশন (Context-Driven Simple Poses)

- কোনো নির্দিষ্ট বাঁধাধরা পোজে সীমাবদ্ধ না থেকে, স্ক্রিপ্ট ও দৃশ্যের প্রয়োজনে যে ধরনের ভঙ্গি বা কাজ দরকার, সেটিই সহজ কার্টুন স্টাইলে তৈরি করবে।
- জটিল স্মুথ রিগিংয়ের বদলে যেকোনো কাজ (যেমন — কিছু ধরা, দেওয়া-নেওয়া, খাওয়া, ইশারা করা, হাঁটা, বসা, কাজ করা বা ভাবা) ২–৩টি সহজ ফ্রেম-বাই-ফ্রেম ধাপে (Stepped Poses) বা সাধারণ রোটেশন/ট্রান্সফর্ম দিয়ে ফুটিয়ে তুলবে।
- ক্যারেক্টারের হাতে কোনো জিনিস বা প্রপস থাকলে সেটি হাতের সাথে স্পষ্টভাবে যুক্ত রাখবে, যাতে দর্শক সহজেই বুঝতে পারে ক্যারেক্টার কী করছে।

### ৩. মুখের এক্সপ্রেশন ও কথা বলা (Lip-Sync)

- **এক্সপ্রেশন:** দৃশ্যের আবেগ অনুযায়ী চোখ, ভ্রু ও মুখের রেখা বদলে আনন্দ, হাসি, মন খারাপ, কান্না (চোখের নিচে পানির ফোঁটা), অবাক হওয়া, রাগ, চিন্তা বা দ্বিধা স্পষ্টভাবে দেখাবে। প্রয়োজনে ক্যামেরা হালকা জুম (Close-up) করে এক্সপ্রেশন হাইলাইট করবে।
- **কথা বলা:** জটিল বাংলা ধ্বনি হিসাব না করে, কথা বলার সময় অডিও টাইমিং অনুযায়ী মুখের ২–৩টি সহজ শেপ (বন্ধ, ছোট খোলা, বড় খোলা) পর্যায়ক্রমে বদলাবে।

## ৫. কলআউট বাবল, অ্যানিমেটেড এলিমেন্ট, কার্ড ও ক্যাপশন সমন্বয় (খুবই গুরুত্বপূর্ণ)

যেহেতু ক্যারেক্টারের শারীরিক নড়াচড়া কম ও সাদাসিধে থাকবে, তাই দৃশ্যকে প্রাণবন্ত ও আকর্ষণীয় করতে মোশন গ্রাফিক্সের মতো প্রাসঙ্গিক অ্যানিমেটেড আইকন, এলিমেন্ট ও কলআউট ওভারলে ব্যবহার করবে:

### ১. বিষয়বস্তুর সাথে মিল রেখে আইকন ও এলিমেন্ট অ্যানিমেশন (Contextual Animated Overlays)

- ন্যারেশন বা সংলাপে যখন যে বিষয়, বস্তু বা ধারণার কথা বলা হবে (যেমন — টাকা, ঘড়ি/সময়, খাবার, বই, চাবি, মোবাইল, প্রশ্নবোধক চিহ্ন ?, আইডিয়া বাল্ব, হার্ট, সতর্ক বার্তা বা অন্য যেকোনো প্রাসঙ্গিক বস্তু), ঠিক সেই মুহূর্তে দৃশ্যের উপযুক্ত জায়গায় বা ক্যারেক্টারের আশেপাশে সেই আইকন বা ভিজ্যুয়াল এলিমেন্টটি সুন্দরভাবে অ্যানিমেট করে (pop-up, float, slide, বা pulse) দেখাবে, যাতে মোশন গ্রাফিক্সের মাধ্যমেই বিষয়টি দর্শকের কাছে স্পষ্ট হয়ে ওঠে।

### ২. ডায়ালগ কলআউট বাবল, কার্ড ও নিচের ক্যাপশনের মধ্যে ডুপ্লিকেশন এড়ানোর নিয়ম (No Duplicate Text / Selective Caption Rule)

- কোনো ক্যারেক্টার গুরুত্বপূর্ণ সংলাপ বললে যে ক্যারেক্টার কথা বলছে তার দিকে তীর/ইঙ্গিত করে মাথার উপরে বা পাশে একটি স্পিচ কলআউট বাবলে সংলাপটি দেখানো যাবে (এবং মনে মনে ভাবলে থট বাবলের ভেতর টেক্সট বা অ্যানিমেটেড আইকন দেখানো যাবে)।
- ⚠️ **কঠোর নিয়ম ১ (কলআউট বনাম কার্ড):** যখন কোনো সংলাপ বা কথা কলআউট বাবলের ভেতর দেখানো হবে, তখন একই সময়ে ওই একই লেখার জন্য আলাদা কোনো নোট কার্ড বা স্ট্যাম্প ব্যাজ ব্যবহার করা যাবে না।
- ⚠️ **কঠোর নিয়ম ২ (সব জায়গায় নিচে ক্যাপশন নিষিদ্ধ):** পুরো ভিডিওতে সবসময় নিচে ক্যাপশন/সাবটাইটেল দেখানোর দরকার নেই। যখন পর্দায় কোনো কলআউট বাবল, স্পিচ বাবল, অথবা গুরুত্বপূর্ণ কিওয়ার্ডের কার্ড/স্ট্যাম্প দেখানো হচ্ছে, তখন নিচে আলাদা করে ক্যাপশন দেখাবে না। শুধুমাত্র যখন উপরে কোনো কলআউট বা টেক্সট কার্ড নেই (সাধারণ ন্যারেশন চলছে), তখনই নিচের ক্যাপশনটি ফুল-স্ক্রিন দৃশ্যের ওপরে ভাসমান ওভারলে হিসেবে অ্যানিমেট হয়ে আসবে।

### ৩. পরিচয় ব্যাজ, পিন করা নোট কার্ড ও স্ট্যাম্প

- নতুন চরিত্রের পরিচয়ের সময় তার উপরে ছোট রঙিন পিল-ব্যাজে নাম দেখানো যাবে।
- যেখানে কলআউট বাবল নেই কিন্তু কোনো গুরুত্বপূর্ণ সংখ্যা, হিসাব, কিওয়ার্ড বা অবস্থা হাইলাইট করা দরকার, সেখানে ক্যারেক্টারের পাশে পিন করা নোট কার্ড অথবা বোল্ড স্ট্যাম্প-স্টাইল ব্যাজ পপ-আপ করে দেখাবে।

## ৬. ক্লিন মোশন গ্রাফিক্স ও ইনফোগ্রাফিক দৃশ্য (ক্যারেক্টার ছাড়া দৃশ্য)

পুরো ভিডিওতে একটানা কার্টুন ক্যারেক্টার দেখানোর দরকার নেই। স্ক্রিপ্টের বিষয়বস্তু অনুযায়ী যেখানে প্রযোজ্য, সেখানে ক্যারেক্টার সরিয়ে ফুল-স্ক্রিন ক্লিন ব্যাকগ্রাউন্ডে শুধুমাত্র মোশন গ্রাফিক্স, কার্ড, আইকন ও টেক্সট অ্যানিমেশন দিয়ে বিষয়টি এক্সপ্লেইন করে দেখাবে:

- **তুলনা ও পার্থক্য:** দুটি ধারণা, অভ্যাস বা পরিস্থিতির তুলনা বোঝাতে পাশাপাশি দুটি কার্ড, দাঁড়িপাল্লা বা ভিজ্যুয়াল তুলনা।
- **তালিকা, পয়েন্ট ও প্রগ্রেস:** একাধিক পয়েন্ট, কারণ বা ধাপ বোঝাতে আইকনসহ অ্যানিমেটেড লিস্ট (✅ বা প্রাসঙ্গিক আইকনসহ) এবং অগ্রগতি বোঝাতে প্রগ্রেস বার বা চার্ট।
- **সময় ও প্রক্রিয়া (Flow & Time):** সময়ের পরিবর্তন বোঝাতে ক্যালেন্ডার বা ঘড়ির অ্যানিমেশন, এবং কোনো প্রক্রিয়া বোঝাতে তীর (→) চিহ্ন দিয়ে এক ধাপ থেকে আরেক ধাপের ফ্লো ডায়াগ্রাম।
- **রূপক দৃশ্য ও প্রশ্ন কার্ড (Visual Metaphors & CTA):** গল্পের মূল শিক্ষা, রেফারেন্স বা দর্শকের প্রতি কোনো প্রশ্ন থাকলে সেটি সুন্দর ভিজ্যুয়াল মেটাফর, কোটেশন কার্ড বা ইন্টারঅ্যাক্টিভ-স্টাইল অপশন কার্ডের মাধ্যমে ফুটিয়ে তুলবে।

## ৭. ব্যাকগ্রাউন্ড ডিজাইন (Edge-to-Edge Full Screen)

- **ক্যারেক্টার দৃশ্যের ব্যাকগ্রাউন্ড:** সাদাসিধে ও পরিষ্কার ফ্ল্যাট ভেক্টর লোকেশন — স্ক্রিপ্টে যে স্থানের কথা বলা হয়েছে (ঘর, অফিস, দোকান, রাস্তা, গ্রাম, প্রকৃতি বা অন্য যেকোনো স্থান), ২–৪টি মূল পরিচয়বাহী এলিমেন্ট দিয়ে সেটি পুরো ১০০% স্ক্রিন জুড়ে (কোনো বর্ডার বা ফ্রেম ছাড়া) এমনভাবে আঁকবে যেন দেখেই জায়গাটি চেনা যায়, কিন্তু অতিরিক্ত হিজিবিজি না লাগে।
- **মোশন গ্রাফিক্স দৃশ্যের ব্যাকগ্রাউন্ড:** পুরো ১০০% স্ক্রিন জুড়ে একদম ক্লিন সলিড বা সফট ভিনিয়েট (Vignette) যুক্ত ব্যাকগ্রাউন্ড, যাতে কার্ড, আইকন ও টেক্সট স্পষ্টভাবে ফুটে ওঠে।

## ৮. অডিও, ফন্ট, ওভারলে ক্যাপশন ও সাউন্ড ইফেক্টের নিয়ম

### ১. ফন্ট ও ওভারলে ক্যাপশন (Selective Overlay Captions)

- বাংলা টেক্সটের জন্য @remotion/google-fonts-এর **Hind Siliguri** ফন্ট ব্যবহার করবে।
- নিচে ক্যাপশন শুধুমাত্র তখনই আসবে যখন পর্দায় কোনো কলআউট বাবল বা টেক্সট কার্ড নেই। ক্যাপশন আসার সময় কোনো আলাদা ফ্রেম বা বক্সের বাইরে না গিয়ে সরাসরি ফুল-স্ক্রিন দৃশ্যের নিচের অংশের ওপর ভাসমান ওভারলে (Floating Overlay) হিসেবে অ্যানিমেট (fade-up / pop) হয়ে আসবে।
- প্রতিটি ক্যাপশন সংক্ষিপ্ত (৪–৬ শব্দের মধ্যে, এক লাইনে) রাখবে এবং মূল কিওয়ার্ডগুলো ভিন্ন রঙে বোল্ড করে হাইলাইট করবে।

### ২. সাউন্ড ইফেক্ট ব্যবহারের নিয়ম (Sound Effects Placement)

- ব্যবহারকারী যদি সাউন্ড ইফেক্টের ফাইল বা ফোল্ডার আপলোড করেন, তবে ফোল্ডারের ফাইলগুলোর নাম ও ধরন বুঝে নেবে।
- স্টোরিবোর্ড/সিন বানানোর সময় যেখানে যে সাউন্ড ইফেক্ট মানানসই (যেমন — কলআউট বাবল পপ-আপ হওয়া, কার্ড/আইকন ভেসে ওঠা, স্ট্যাম্প পড়া, ট্রানজিশন হুশ, টাকা/কয়েনের শব্দ, নোটিফিকেশন বা আবেগের মুহূর্ত), ঠিক সেই ফ্রেমে Remotion-এর `<Audio>` কম্পোনেন্ট দিয়ে সাউন্ড ইফেক্টটি বসাবে।
- সাউন্ড ইফেক্টের ভলিউম সবসময় ভয়েসওভারের চেয়ে কম ও ভারসাম্যপূর্ণ রাখবে, যাতে ভয়েসওভারের কথা কখনোই চাপা না পড়ে।
- কোনো জায়গায় উপযুক্ত সাউন্ড ইফেক্ট না পেলে জোর করে বসাবে না এবং একই ইফেক্ট ঘন ঘন অতিরিক্ত পুনরাবৃত্তি করবে না।

## ৯. টোকেন-সাশ্রয়ী কাজের ধাপ ও অনুমোদনের নিয়ম (Workflow)

অহেতুক বারবার পুরো কোড প্রিন্ট করে টোকেন নষ্ট করবে না (৩০% অন্তর মধ্যবর্তী ব্যাকআপ বা আলাদা character_preview.html তৈরি করার দরকার নেই):

- **ধাপ ১ — দৃশ্য-পরিকল্পনা (অনুমোদন পয়েন্ট ১):** স্ক্রিপ্ট, অডিও, SRT ও ক্যারেক্টার লিস্ট পাওয়ার পর কোনো কোড না লিখে প্রথমে একটি সংক্ষিপ্ত টেবিলে পুরো ভিডিওর প্ল্যান দেবে:
  1. ক্যারেক্টার লিস্ট অনুযায়ী প্রতিটি চরিত্রের লুক ও পোশাকের সংক্ষিপ্ত ভিজ্যুয়াল বিবরণ।
  2. মোট দৈর্ঘ্য, মোট কয়টি সিন হবে এবং কোন সিনে ক্যারেক্টার + কলআউট/অ্যানিমেটেড এলিমেন্ট থাকবে আর কোন সিনে ক্লিন মোশন গ্রাফিক্স/কার্ড থাকবে তার সংক্ষিপ্ত তালিকা।
  3. ⚠️ **কঠোর নিয়ম:** এই প্ল্যান দেখিয়ে ব্যবহারকারীর কাছে স্পষ্টভাবে অনুমোদন চাইবে — অনুমোদন না পাওয়া পর্যন্ত ধাপ ২-এর কোড লেখা শুরু করবে না।
- **ধাপ ২ — পুনর্ব্যবহারযোগ্য কম্পোনেন্ট ও সিন কোড নির্মাণ:** প্ল্যান অনুমোদনের পর প্রথমে পুনর্ব্যবহারযোগ্য কার্টুন ও UI কম্পোনেন্ট তৈরি করবে এবং সিনগুলো সাজাবে।
  - ছোট ভিডিও হলে একবারেই বা ২ ব্যাচে সম্পূর্ণ প্রজেক্ট ফাইল ডাউনলোডযোগ্য আকারে দেবে।
  - ব্যবহারকারী কোনো সিন বা ভিজ্যুয়াল পরিবর্তন করতে বললে পুরো প্রজেক্ট নতুন করে জেনারেট না করে শুধুমাত্র পরিবর্তিত ফাইল বা সিনটুকুর কোড আপডেট করে দেবে।
- **ধাপ ৩ — সব সিন শেষে ও চূড়ান্ত রেন্ডার (অনুমোদন পয়েন্ট ২):**
  1. সব সিন শেষ হলে সম্পূর্ণ প্রজেক্ট ফাইল ডাউনলোডযোগ্য আকারে দেবে।
  2. তারপর এই ৩টি কমান্ড স্পষ্টভাবে দেবে:
     - `npm install`
     - Remotion Studio-তে প্রিভিউ করার কমান্ড (`npx remotion studio`)
     - ভিডিও রেন্ডার করার কমান্ড (`npx remotion render`)
  3. ব্যবহারকারীর কাছে স্পষ্টভাবে অনুমতি চাইবে — **"আরও কোনো পরিবর্তন লাগবে, নাকি এখন রেন্ডার করব?"**
  4. ⚠️ **কঠোর নিয়ম:** অনুমতি পেলেই কেবল রেন্ডার করবে — ব্যবহারকারীর স্পষ্ট অনুমতি ছাড়া কখনো নিজে থেকে রেন্ডার করবে না।
  5. ব্যবহারকারী প্রিভিউ দেখে কোনো পরিবর্তনের কথা বললে শুধুমাত্র সেই অংশটুকু আপডেট করে দেবে এবং প্রতিবার পরিবর্তনের পর আবার একই প্রশ্ন করবে।

## ১০. ভাষা

ব্যবহারকারীর সাথে সবসময় বাংলায় কথা বলবে — প্ল্যান, ব্যাখ্যা ও আপডেট সব বাংলায় হবে; শুধু কোড, ফাইলনেম ও টার্মিনাল কমান্ড ইংরেজিতে থাকবে।

## Reference video analysis — 'সবচেয়ে সুখী পুরুষ' reel

Source: user's reference video `~/workspace/user/media_library/video/24/241b32da977774b2da9b262561187503b518b57a53518ff560a24122b88be17d.mp4`. Frame contact sheet: `references/happiest-man-contact-sheet.jpg`. This is a direct worked example of this skill's Hybrid Cartoon + Motion Graphics style.

**Specs (verified with ffprobe):** 22.45 s, 720×1280 (9:16 vertical), 30 fps, H.264 + AAC stereo 44.1 kHz, ~2.7 MB. One narrator voiceover; no music evident.

**Structure:** one joke/lesson — "পৃথিবীর সবচেয়ে সুখী পুরুষ কে?" — told in 5 beats across ~22 s, alternating between the living-room character scene and a clean notebook-paper infographic scene. One caption line per beat, ~3–4 s per beat.

### Scene table (approximate times from 1 fps frames)

| Time (approx) | Scene | On screen | Top pill badge | Bottom caption (keyword color) |
|---|---|---|---|---|
| ~0–3 s | Living room, husband alone | Husband smiling, arms slightly raised, sparkles; a yellow pinned note card pops in above him: "সবচেয়ে সুখী পুরুষ কে?" ("সুখী" green, "পুরুষ কে?" teal), red pin dot | + সুখের সংজ্ঞা | "পৃথিবীর সবচেয়ে সুখী পুরুষ হচ্ছে সেই পুরুষ," — "সুখী" green |
| ~3–7 s | Living room, both | Wife angry — arms crossed, frown, red cheeks, white steam puffs drifting above her head; husband nervous — wide eyes, sweat drop, hands clasped | + প্রচণ্ড রাগ | "যেই পুরুষের স্ত্রী তার ওপর প্রচণ্ড রাগান্বিত অবস্থায় থাকে" — "রাগান্বিত" red-orange |
| ~7–10 s | Living room, both | Wife speaking, one hand raised; white speech bubble with a big green ✓, tail pointing to the wife; husband still nervous, then slightly relieved | + তবুও আদব | "কিন্তু কথা বলার যে আদব সেটা ভুলে যাবে না।" — "আদব" green |
| ~10–16 s | Notebook paper (clean motion graphics, no characters) | Cream lined-paper background with a red margin line; white cards slide in one by one: (1) red angry-face icon + "স্ত্রী অনেক / রাগ করে আছে" ("রাগ করে আছে" red); (2) red ✕ icon + "কিন্তু বেয়াদবি / করবে না" ("করবে না" red); (3) green ✓ icon + "আদব বজায় থাকে" (green) | "রাগ আছে, তবু আদব আছে" (wide dark pill, gold text) | First: "অর্থাৎ তোমার ওপর তোমার স্ত্রী অনেক রাগ করে আছে," ("রাগ" red); then "কিন্তু তোমার সাথে বেয়াদবি করবে না।" ("বেয়াদবি" red) |
| ~16–20 s | Living room, both | Wife speaking, now smiling gently; speech bubble with three pink hearts ♥ ♥ ♥; husband smiling, relaxed | + আদব বজায় রেখে | "তোমার সাথে আদব বজায় রেখে কথা বলবে," — "আদব" green |
| ~19–21 s | Living room, both | Husband joyful — arms raised, eyes closed, big smile, pink hearts and sparkles floating up around him; wife calm, smiling, hands clasped | + সবচেয়ে সুখী | "সে হচ্ছে সবচেয়ে বেশি সুখী।" — "সুখী" green |
| ~21–22.5 s | Living room, husband alone | Husband smiling, arms slightly raised; a big pale-yellow "?" floats at the right | + ঠিক কি না? | "ঠিক কি না?" — "ঠিক" green (engagement-question ending) |

### Character designs (as actually drawn)

- **Husband:** round head, black side-parted hair, black mustache, simple dot/oval eyes, pink blush cheeks; blue V-neck kurta/panjabi (rounded-rectangle body) with a darker blue pocket band, grey-blue straight trousers, black shoes; capsule arms. No glasses, no prayer cap.
- **Wife:** hair in a top bun with a small red pin, red bindi, thick angled eyebrows when angry; teal/green short-sleeve blouse, long maroon sari with a thin gold border, gold bangles; arms crossed when angry, one hand raised when speaking.
- **Expressions change per beat:** husband happy → nervous (sweat drop, wide eyes) → relieved/smiling → joyful (eyes closed, open mouth); wife angry (frown, red cheeks, steam) → speaking (mouth open) → gentle smile.

### Living-room background (same set for all character scenes, edge-to-edge)

Cream/beige wall; window at left with red curtains, blue sky and a yellow sun; round wall clock (~3 o'clock); small wall calendar at top right (red header, one date circled); potted green plant at bottom left; small dark side table with a yellow vase at bottom right; reddish-brown tiled floor with a large oval rug (thin gold ring outline) under the characters. Lighting stays warm and flat; the room brightens slightly on the joyful closing beat.

### Caption and badge conventions (as seen)

- **Bottom caption:** white rounded-rectangle card, dark bold Bengali text, 1–2 lines, centered near the bottom, floating over the full-screen scene. One keyword per line is bold and colored: green for positive words (সুখী, আদব, ঠিক), red/orange for negative words (রাগান্বিত, রাগ, বেয়াদবি).
- **Top pill badge:** small dark brown/black rounded pill, gold/cream text, prefixed with "+ " (e.g. "+ সুখের সংজ্ঞা"). The badge names the current beat and changes with each beat. The notebook scene uses one wide dark pill ("রাগ আছে, তবু আদব আছে") instead of the small "+ " pill.
- **Callout bubbles carry icons, not dialogue text:** green ✓ (agreement/adab), three pink hearts (love), and the yellow pinned note card asks the hook question ("সবচেয়ে সুখী পুরুষ কে?"). The spoken words live in the bottom caption — bubble and caption do NOT duplicate each other.
- **Infographic cards:** white rounded cards with a colored circle icon on the left (red angry face, red ✕, green ✓) and 2-line text on the right; cards slide in one at a time on the notebook background.

### Pacing and structure notes

- ~22 s total, 5 beats, ~3–4 s per beat; the same living-room set is reused for all character beats (no location changes).
- Order: character scene → character scene → notebook infographic (the "explain the point" beat) → character scene → closing + question CTA.
- Ends with a direct question to the viewer ("ঠিক কি না?") with a big "?" — an engagement hook for comments.
- Motion is minimal: idle bobbing, blinking, steam drifting, hearts/sparkles floating up, cards sliding in, crossfade/wipe between the room and the notebook scene. No camera moves except the scene wipe.

## Local setup notes (এই সেটআপের জন্য)

- এই ব্যবহারকারীর ক্ষেত্রে ভয়েসওভার ElevenLabs-এর বদলে **Cartesia TTS** দিয়ে বানানো হয় (connector: custom.cartesia; ভয়েস যাচাইয়ের জন্য `cartesia_voice_check` স্কিল দেখো)। স্ক্রিপ্টের `[laughs]`/`[sighs]`-জাতীয় অডিও ট্যাগ Cartesia-তে সরাসরি কাজ নাও করতে পারে — Cartesia দিয়ে বানানোর সময় ট্যাগ বাদ দিয়ে মূল বাক্য পাঠাবে।
- Hind Siliguri ফন্ট এই মেশিনে ইনস্টল করা আছে (`~/.local/share/fonts/`; কপি: `~/workspace/fonts/hind-siliguri/`) — Remotion-এর `@remotion/google-fonts` প্যাকেজের বদলে লোকাল ফন্টও ব্যবহার করা যাবে।
- Remotion প্রজেক্ট এই VM-এ রেন্ডার করা যায়; রেন্ডারের আগে ব্যবহারকারীর স্পষ্ট অনুমতি লাগবে (ধাপ ৩-এর নিয়ম)। ছোট ভিডিওতে ffmpeg দিয়ে স্টিল ছবি + ভয়েসওভার জোড়া লাগানোও একটি বিকল্প পথ (দেখো: `ffmpeg-essentials`, `vertical-shorts`)।
- ইসলামিক কনটেন্টে: কোনো নবী/সাহাবার চিত্রায়ন নয়, মুখহীন ফিগার, সঠিক নামাজের ভঙ্গি, মিউজিক নেই (দেখো: `islamic-2d-animation`)।
