---
title: "CC-CEDICT Dictionary Sorter & SQLite Pipeline"
description: "A .NET 8 pipeline that turns CC-CEDICT into a learner-friendly SQLite dictionary, with ranked meanings, AI-assisted meaning selection and example sentences. It builds the dictionary inside BananaBoard."
publishDate: "2024-05-22"
tags: ["C#", ".NET 8", "SQLite", "Data Pipeline", "Local LLMs", "Algorithms"]
githubUrl: "https://github.com/invisiblesushi/CC-CEDICT-Chinese-Dictionary-English-Glossary-Frequency-Sorter"
featured: true
order: 3
---

## Overview

When developing a responsive Chinese-English dictionary for mobile devices, raw open-source datasets like [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cedict) present significant challenges: unsorted definitions, archaic linguistic metadata dominating first positions, duplicate headwords, and numbered pinyin instead of tone marks.

This project is a high-performance **.NET 8 console pipeline** engineered to clean, rank, and index the entire CC-CEDICT database into a single, indexed SQLite file ready for instant lookups. It builds the dictionary inside [BananaBoard](/projects/bananaboard), my Chinese keyboard.

## Architecture & Technical Highlights

- **Language & Runtime**: C#, .NET 8 SDK
- **Data Persistence**: SQLite with targeted single-column and composite indexes
- **Architecture**: Modular separation with clear boundaries for Configuration (`appsettings.json`), Parsing, Ranking (`GlossScorer`), and Storage (`SqliteWriter`)
- **Memory Efficiency**: Streaming parser processing large text exports (`cedict_ts.u8`) without loading unnecessary object graphs into memory

## How Meanings Are Ordered

A dictionary entry often lists a dozen meanings, and CC-CEDICT's first one is often not the one a learner needs: 住 starts with "to stop" instead of "to live". The pipeline decides the order in layers, and a later layer beats an earlier one:

1. **Score**: every meaning is sorted by a heuristic score, and ties keep CC-CEDICT's order. A few characters have pinned rules instead. Notes like "variant of" sink to the bottom.
2. **Surnames**: "surname …" is put where a reader expects it. 陈 starts with "surname Chen", while 黄 keeps "yellow" first.
3. **AI choice**: for common words, the meaning a local AI picked moves to the front.
4. **Hand-picked**: about 500 of the most used characters are set by hand, and these always win over the AI (住 → "to live").

Places are not sorted: their English name stays first, so 北京 reads "Beijing" and then the description.

### 1. The score

Each meaning gets a score from 0 to 1:

```text
Score = 0.50 + simplicity + position + part of speech
             − metadata penalty − complexity penalty
```

- **Simplicity**: one word `+0.18`, two words `+0.10`
- **Position in CC-CEDICT**: first `+0.10`, second `+0.06`, third `+0.03`
- **Part of speech**: verbs starting with "to " `+0.08`, single-word nouns `+0.06`
- **Metadata penalty**: classifiers `−0.70`, radicals `−0.80`, surnames `−0.60`, variants and transliterations `−0.50`, archaic `−0.45`, literary `−0.35`, dialect and abbreviations `−0.25`
- **Complexity penalty**: more than five words `−0.15`, many semicolons `−0.10`, brackets or many commas `−0.08`

### 2. AI-chosen meanings with a local model

A separate tool asks a local model (Qwen2.5 7B through [Ollama](https://ollama.com) by default) which meaning of a common word a learner needs, plus a 1–3 word short form. The model only **chooses**: it never writes new meanings. An answer is rejected and asked again if it picks a meaning that doesn't exist, runs too long, or contains Chinese or dictionary notes.

It sees the meanings in CC-CEDICT's original order, with their readings, so an earlier answer can't influence it. Runs can be resumed, shared between several servers (local GPU or RunPod) and compared on a test word list.

### 3. Short meanings for the keyboard

Every word also gets a short meaning that fits under a keyboard suggestion. It is taken from the hand-picked list, else the AI, else the first sorted meaning that isn't tagged or just a note, cut short if it is long.

## Cleaning the Dictionary

- **Cross-references**: an entry that only says `see 深圳市` gets the meanings it points to
- **Places and names**: detected and marked, with references cleaned out of the text
- **One main entry per Simplified form**: where several Traditional forms share one, the most used wins, based on word frequencies (了 leads to the particle, not 瞭)
- **Tone marks**: numbered pinyin (`ni3 hao3`) becomes `nǐ hǎo`
- **Indexes**: SQLite indexes on the Simplified and Traditional columns for fast lookups on a phone

## Example Sentences and Next-Word Data

A second tool builds up to three example sentences per word from [Tatoeba](https://tatoeba.org), splitting Chinese text jieba-style and converting scripts with OpenCC. The same run counts which words follow each other, which gives BananaBoard its next-word suggestions.
