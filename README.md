# TOCFL A2 Flashcards · 字卡

A lightweight, offline-capable flashcard web app for self-studying TOCFL A2 (Band A, Level 2) Traditional Chinese vocabulary. Built as a single static HTML file — no backend, no dependencies, no install required.

🔗 **Live**: https://USERNAME.github.io/tocfl-flashcards/

---

## Features

- **398 vocabulary words** covering Lessons 1–10 of a TOCFL A2 curriculum
- **Traditional Chinese → English** multiple-choice quiz format
- **Pinyin hint** on demand, automatically revealed after each answer
- **Smart weighting**: words you answer incorrectly appear more often; words you've mastered (3+ correct, 0 wrong) de-prioritize
- **Weak-words review mode**: drill only the words you've gotten wrong
- **Per-lesson filtering**: study Lessons 1–7 together, or each of Lessons 8 / 9 / 10 individually
- **Persistent progress**: stats are saved in browser `localStorage` and survive across sessions
- **Mobile-friendly**: responsive layout, works as a Home Screen web app on iOS/Android
- **Keyboard shortcuts** (desktop): `1`–`4` to answer, `H` for pinyin hint, `Space`/`Enter` for next card

---

## Vocabulary Scope

| Lesson | Title | Word Count |
|---|---|---|
| 1–7 | (Various) | 297 |
| 8 | 學功夫 (Learning Kung Fu) | 37 |
| 9 | 那個城市好漂亮 (That City Is Beautiful) | 21 |
| 10 | 歡迎到我家來包餃子 (Welcome Home to Make Dumplings) | 43 |
| **Total** | | **398** |

---

## Usage

### Online (recommended)

Open the live URL above in any modern browser. On iOS Safari or Android Chrome, you can add it to your Home Screen for one-tap access:

- **iOS**: Share button → "Add to Home Screen"
- **Android**: Menu (⋮) → "Add to Home screen"

Once added, it behaves like a native app and works fully offline after the first load.

### Offline / local

Clone or download this repo, then open `index.html` directly in any browser. All vocabulary is embedded in the file — no internet connection required.

```bash
git clone https://github.com/USERNAME/tocfl-flashcards.git
cd tocfl-flashcards
open index.html   # macOS
# or just double-click the file
```

---

## How the Smart Weighting Works

Each word gets a dynamic weight based on your answer history:

- **Base weight**: 1
- **+2 per incorrect answer** (struggling words appear more often)
- **×0.3 multiplier** once a word reaches 3+ correct with 0 wrongs (mastered words appear rarely)
- **Minimum weight**: 0.1 (every word still gets shown occasionally)

A word is shown via weighted random sampling across the active pool. This gives a lightweight Leitner-style spaced repetition without the complexity of a full SRS scheduler.

---

## Data Privacy

- 100% client-side — no analytics, no tracking, no external requests
- All progress data lives only in your browser's `localStorage`
- Clearing your browser data will reset all progress (the "Reset all progress" button does the same)

---

## Tech Stack

- Vanilla HTML / CSS / JavaScript — single file, no framework, no build step
- Embedded vocabulary as JSON inside the script tag
- Browser `localStorage` for persistent stats
- ~34 KB total, loads instantly even on slow connections

---

## Tips for Effective Use

- **Daily short sessions** (10–15 min) beat occasional long ones for long-term retention
- Use **Weak Words mode** every few sessions to clear out your error log
- Don't peek at the pinyin hint until you've genuinely thought about the answer
- Reset stats at the start of a new study cycle (e.g., before each TOCFL practice test) to get a clean accuracy read

---

## Roadmap

Potential future additions (not committed):

- [ ] Reverse direction: English → Chinese (typing input)
- [ ] Chinese → Pinyin mode (tone identification practice)
- [ ] Export / import stats as JSON (sync between devices)
- [ ] Example sentences from the source textbook
- [ ] Audio pronunciation
- [ ] Additional lessons (11+)
- [ ] PWA manifest for true offline install

---

## License

Personal study material. Vocabulary content based on a TOCFL A2 curriculum used for self-study.

---

## Acknowledgments

Vocabulary compiled from class materials by 學漢語的人 (Xue Hanyu De Ren).

加油！馬到成功 🐎
