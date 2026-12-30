---
title: "BananaBoard: Chinese Keyboard for Learners"
description: "An Android keyboard for Chinese learners and heritage speakers: type pinyin or Zhuyin and see the English meaning under each suggestion, with offline phrase translation."
publishDate: "2026-12-28"
tags: ["Android", "Kotlin", "Jetpack Compose", "C++ / JNI", "Rime", "ML Kit", "SQLite"]
image: "/projects/bananaboard-keyboard.jpg"
imageAlt: "BananaBoard keyboard with English meanings under Chinese suggestions"
logo: "/projects/bananaboard-logo.svg"
featured: true
inProgress: true
isClosedSource: true
playStoreUrl: "https://play.google.com/store/apps/details?id=com.invisistudio.bananaboard"
order: 2
---

## Overview

**BananaBoard** is an Android keyboard for people learning Chinese. You know how a word sounds, but not which characters are right, so the English meaning sits under each suggestion. It is in testing on [Google Play](https://play.google.com/store/apps/details?id=com.invisistudio.bananaboard), so the store page only opens for testers for now.

<div class="gallery my-6 grid grid-cols-2 sm:grid-cols-12 gap-3 sm:gap-4">
  <button type="button" class="col-span-2 sm:col-span-4 cursor-zoom-in"><img src="/projects/bananaboard-meanings.jpg" alt="Pinyin typing with an English meaning under each suggestion" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-4 cursor-zoom-in"><img src="/projects/bananaboard-word-card.jpg" alt="A held word showing all its meanings and its pinyin" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-4 cursor-zoom-in"><img src="/projects/bananaboard-phrases.jpg" alt="A whole phrase translated into English" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-3 cursor-zoom-in"><img src="/projects/bananaboard-tone-colours.jpg" alt="Pinyin above each suggestion, with the tones in colour" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-3 cursor-zoom-in"><img src="/projects/bananaboard-zhuyin.jpg" alt="The Zhuyin keyboard with Traditional characters" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-3 cursor-zoom-in"><img src="/projects/bananaboard-dark.jpg" alt="The dark keyboard translating a sentence into English" class="rounded-xl border border-border m-0" loading="lazy" /></button>
  <button type="button" class="sm:col-span-3 cursor-zoom-in"><img src="/projects/bananaboard-settings.jpg" alt="Settings for what the suggestion bar shows" class="rounded-xl border border-border m-0" loading="lazy" /></button>
</div>

## Features

- English meanings under Chinese suggestions; hold one to see all meanings, pinyin and the other script
- Pinyin or Zhuyin, in Simplified, Traditional or Taiwan forms, plus English on the same keyboard
- Tone colours, next-word suggestions and emoji
- Translation of whole phrases on the phone, after a one-time language pack download
- What you type never leaves the phone

## How it is built

- **Keyboard**: a custom Android input method with a Jetpack Compose UI. Keys, layouts and state are plain Kotlin with unit tests
- **Chinese input**: the [librime](https://github.com/rime/librime) C++ engine, through a JNI bridge written for this app
- **Dictionary**: a SQLite database built from CC-CEDICT by my [C# dictionary pipeline](/projects/cc-cedict-chinese-dictionary)
- **Translation**: Google ML Kit on-device translation
- **Licensing**: the app is closed source. The open data it ships is published with its licences in [bananaboard-data](https://github.com/invisiblesushi/bananaboard-data)

It is the successor to [HanziBoard](/projects/hanziboard-pinyin-keyboard), my earlier fork of fcitx5-android, rebuilt as its own app.

## Privacy

[BananaBoard privacy policy](/bananaboard/privacy/)
