# I Ching Oracle

A free, browser-based oracle for the **I Ching** (易經, *Yijing*) — the ancient Chinese *Book of Changes*. Ask a sincere question, cast one of the 64 hexagrams, and read its traditional counsel.

**Live app:** <https://radius.center/iching/>

## What this is

The I Ching Oracle is a tool for reflection. You ask a sincere question, the app casts one of the 64 hexagrams of the *Book of Changes*, and you read its traditional counsel. It does not predict the future or make decisions for you — it offers an ancient perspective to think with, and the choice stays yours.

## How to use it

1. **Ask one real question.** Type it into the box on the main page. Open questions work best — *"How should I approach this move?"*, *"What should I understand about this relationship?"* — though a plain *"Should I…?"* is fine too. One question per cast.
2. **Cast the hexagram.** Tap **Submit**. The app draws one of the 64 hexagrams at random — the traditional act of casting, with no answer favored over another.
3. **Read the judgment first.** The short italic passage is the classical answer to your question. The explanation beneath it describes the situation the hexagram pictures and the attitude it asks of you.
4. **Reflect — and don't repeat yourself.** Sit with the reading before casting again. The traditional etiquette is not to re-ask the same question hoping for a better answer. Use **Reset** to clear the page for a new question.

> Your question is free text and stays in your browser — the cast itself is unaffected by what you type. Think of the question as a way of focusing your own attention on what you really want to know.

## Reading your result

Every reading has the same four parts:

- **The hexagram image.** Six lines stacked from bottom to top. A solid line is *yang*; a broken line is *yin*. The bottom line is the first.
- **The number and name.** E.g. "Hexagram 11 · 泰 · Peace" — its place in the classic King Wen sequence, the Chinese name, the pinyin reading and the usual English title.
- **The judgment.** The brief classical answer to your question — the core of the reading.
- **The explanation.** The commentary: the image behind the hexagram, the situation it describes and the counsel that follows from it.

```
▬▬▬▬▬▬▬▬▬   ← sixth (top)
▬▬▬   ▬▬▬
▬▬▬▬▬▬▬▬▬
▬▬▬   ▬▬▬
▬▬▬▬▬▬▬▬▬
▬▬▬   ▬▬▬   ← first (bottom)
```

Solid = yang, broken = yin. Counted from the bottom line upward, the lines form a six-bit pattern — the hexagram above reads `1 0 1 0 1 0`.

## Background

The I Ching or *Yijing* (Chinese: 易經), usually translated *Book of Changes* or *Classic of Changes*, is an ancient Chinese divination text and among the oldest of the Chinese classics. As a divination text, it is used for a Chinese form of cleromancy.

Each of the 64 possible sets corresponds to a hexagram, which can be looked up in the I Ching. The hexagrams are arranged in an order known as the King Wen sequence. *Hexa* in hexagram means six, which refers to the six lines that form a hexagram. Each line can be solid (yang / male) or broken (yin / female), so there are 2⁶ = 64 possible combinations. Each hexagram has its own particular meaning in divination, and so do its lines. They represent yin and yang, the basic polarities of Chinese cosmology and philosophy.

The hexagrams have their own symbolic meanings, but these stem from the two trigrams of which each consists. A trigram is a combination of three lines that can either be whole or broken in two, giving eight possible trigrams (2 × 2 × 2). Each trigram represents a basic natural force, and the meaning of a hexagram is decided by which two trigrams are paired in it, one above the other.

### A little history

The book grew out of divination practices of the Zhou dynasty, roughly three thousand years ago. Tradition credits King Wen with arranging the hexagrams in the sequence we still use and the Duke of Zhou with the short line texts; later Confucian scholars added the commentaries known as the *Ten Wings*. What began as a manual for reading cracked oracle bones and stalks gradually became a book of wisdom studied for its philosophy as much as for its divination.

### About the readings

The judgments and explanations follow the classic Richard Wilhelm translation, rendered into English by Cary F. Baynes — the version that has served as the standard Western I Ching for generations. The text is reproduced as an aid to reflection; treat it as counsel to weigh, not a verdict.

## Features

- **All 64 hexagrams**, each with its King Wen number, Chinese name, pinyin, English title, judgment and explanation.
- **One-tap casting** — the traditional random draw, no favorites.
- **Dark and light themes**, remembered between visits via `localStorage`.
- **Mobile-friendly** — enlarged toggle, help button and action buttons on small screens.
- **Help & Guide page** (`help.html`) with a searchable reference to every hexagram by number, name or pinyin.
- **No dependencies, no build step** — plain HTML, CSS and JavaScript.

## Files

| File | Purpose |
| --- | --- |
| `iching.html` | The oracle application |
| `index.html` | Redirect to `iching.html` |
| `help.html` | Help & guide plus the searchable 64-hexagram reference |
| `*.png` | Hexagram glyphs (`01 Creative.png` … `64 … .png`) |
| `favicon.ico` | Site icon |
| `help_files/` | Assets from the old Word-exported help page (now unused) |
| `DEMO.html` | Early prototype, kept for reference |

## Deployment

The site is static and hosted at [radius.center](https://radius.center). Copy the files above to the `/iching/` directory of the web server — there is nothing to build or install.

## License

Released under the [MIT License](LICENSE).

The interpretations follow the Richard Wilhelm translation (English by Cary F. Baynes) and are reproduced as an aid to reflection.
