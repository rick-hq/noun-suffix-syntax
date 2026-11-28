# Noun Suffix Syntax (NSS) v1.1
**A lightweight standard for Inline Entity Tagging using Chrono-Descriptor suffixes.**

> **[Try the Live Interactive NSS Badge Viewer →](https://rick-hq.github.io/noun-suffix-syntax/demo.html)**
> 

> **[Copy the Universal AI Prompt (`AI-PROMPT.md`) →](AI-PROMPT.md)**
> 

Noun Suffix Syntax (NSS) attaches compact, machine-readable timeline and classification metadata directly onto major specific nouns (entities) inside running prose—eliminating parenthetical clutter while keeping text human-scannable and regex-parseable.

---

## 1. Core Pattern
`Entity•yearSTART~yearEND-hyphenated-descriptor•`

* **Wrapper:** Unicode bullet (`•`, U+2022) opens and closes the suffix tag.
* **No space** between the final word of the entity and the opening `•`.
* **No internal spaces** inside `•...•`; words in the descriptor are joined by single hyphens (`-`).
* **Descriptor rule:** 2–4 factual, concrete words (no generic fluff adjectives like *famous* or *iconic*).

### Examples
* **Single-year event:** `Apollo 11•1969-first-crewed-moon-landing•`
* **Closed historical span:** `Roman Empire•b27~476-Mediterranean-superpower•`
* **Ongoing entity / living person:** `Python•1991~-high-level-programming-language•`

---

## 2. Range Operator (`~`)
The tilde (`~`) strictly means **"to / through"**:
* `1939~1945` — Closed span from start year to end year.
* `1991~` — Open-ended span from start year to the ongoing present (or living person).
* *(Omitted)* — Single-year milestone (`1969`).

---

## 3. Prefix Codes (`f → [c/</>] → b`)
Prefixes attach directly to the start or end digits in a strict outer-to-inner order:

| Code | Meaning | Frequency | Example |
| :--- | :--- | :--- | :--- |
| **`f`** | **Fictional / Mythic** | Common | `Middle-earth•f-Tolkien-high-fantasy-realm•` |
| **`c`** | **Circa** (approximate) | Common | `Homer•cb800-epic-Greek-poet•` |
| **`b`** | **BCE** (Before Common Era) | Common | `Aristotle•b384~b322-Greek-polymath•` |
| **`<`** | **Before** (upper bound) | Rare edge case | `Beowulf•<1000-Old-English-epic-poem•` |
| **`>`** | **After** (lower bound) | Rare edge case | `Voynich Manuscript•>1404-encrypted-medieval-codex•` |

---

## 4. Deep-Time Scale Units (`ka`, `Ma`, `Ga`)
For prehistoric, geological, and cosmic timelines (`b10ka` and older):
* **`ka`** = Kilo-annum (1,000 years) — e.g., `Homo sapiens•b300ka~-modern-human-species•`
* **`Ma`** = Mega-annum (1,000,000 years) — e.g., `Tyrannosaurus rex•b68Ma~b66Ma-Late-Cretaceous-theropod•`
* **`Ga`** = Giga-annum (1,000,000,000 years) — e.g., `Earth•b4.54Ga~-terrestrial-inner-planet•`
* **Omit `c` by default** on scaled numbers (rounding already implies approximation).
* **Omit `b`** for future projections — e.g., `Red Giant Sun•5Ga-solar-expansion-phase•`.

---

## 5. HTML & Markdown Compatibility
Because NSS v1.1 wraps tags in Unicode bullets (`•...•`, U+2022) instead of angle brackets (`<...>`), raw NSS prose can be pasted directly into HTML, XML, and Markdown documents without colliding with markup tags—while keeping `<` and `>` completely free inside tags for rare before/after date bounds.

### Reference Regex
```regex
([A-Z0-9À-ÿ][A-Za-z0-9À-ÿ'’.-]*(?:\s+(?:of|the|and|in|on|for|de|van|von|[A-Z0-9À-ÿ][A-Za-z0-9À-ÿ'’.-]*)){0,7})•([a-zA-Z0-9.~?<>+-]+)-([a-zA-Z0-9-]+)•
```

---

## License
Released under **CC BY 4.0** — free to use, adapt, and build parsers or plugins upon with attribution.
