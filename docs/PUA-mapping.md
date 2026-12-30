# Baybayin Historical & Modernized PUA Encoding Specification (`U+E000–U+E03E`)

This document defines the standardized **Private Use Area (PUA)** character encoding scheme (`U+E000`–`U+E03E`) shared across the **`tgl-baybayin-xkb`** Linux keyboard layouts and historical Philippine woodcut/letterpress fonts (such as **deVera1593-Woodcut**).

---

## Why Go Full PUA for *B17+* (And Avoid Mixing Standard Unicode with PUA)?

While fonts built on this design also include standard Unicode Tagalog codepoints (`U+1700–U+171F`) for basic *B17* interchange, **modernized Baybayin (*B17+*) uses a self-contained 100% PUA encoding (`U+E000–U+E03E`)** for both base letters and combining marks.

### The Script-Run Splitting Problem in LibreOffice & HarfBuzz

Attempting a hybrid approach—placing base consonants in the official Unicode Tagalog block (`U+1700–U+171F`, which carries the `Tagalog` / `Tglg` script property) while placing custom diacritics and extensions in the Private Use Area (`U+E000–U+F8FF`, which carries the `Unknown` / `Zzzz` script property)—causes layout engines like **LibreOffice** to break OpenType shaping:

* **Broken Shaping Runs & Failed `GPOS` Lookups:** When LibreOffice encounters a `Tglg` base letter followed by a `Zzzz` PUA glyph, it sees two different Unicode script properties and splits the word into separate shaping runs before passing them to HarfBuzz. Because OpenType layout rules cannot span across separate runs, **LibreOffice fails to trigger kerning (`kern`) and mark-to-base (`mark`) positioning lookups** between the base character and the PUA glyph—causing combining marks to detach, misalign, or fall back to default spacing.

### How a 100% Self-Contained PUA Standard Fixes It

Committing to a unified PUA block (`U+E000–U+E03E`) for all base vowels, consonants, and combining marks in *B17+* solves these rendering issues cleanly:

1. **Single Unbroken Shaping Runs:** Every character in a word shares the exact same `Unknown` (`Zzzz`) script property, so LibreOffice and other layout engines pass the entire word together to **HarfBuzz** in a single run.
2. **Full OpenType Layout Power (`GPOS` & `GSUB`):** Inside that single run, all `GPOS` **mark-to-base anchors**, **pair kerning**, `GSUB` required ligatures (`.rlig`), contextual alternates, and custom mark stacking work reliably—without waiting for Unicode Consortium proposals or resorting to fragile Latin-diacritic hacks.
3. **Complete Five-Vowel & Phonetic Expressiveness (*B17+*):** Separates **A, E, I, O, U** into distinct standalone vowels (*patinig*) and distinct diacritics (*kudlit* for *i/u* vs. *tuldok* for *e/o*), adds modern consonants (*impit*, *cha*, *fa*, *ja*, *nya*, *sha*, *va*, *za*, and dedicated *ra*), supports both *krus-virama* and *pamudpod* vowel killers, and provides specialized archival punctuation (*bantas*).
4. **Zero Future Unicode Collisions:** Because `U+E000–U+F8FF` is permanently reserved for private use, no future Unicode standard update will ever overwrite or conflict with these assignments.

---

## PUA Character Mapping Table (`U+E000–U+E03E`)

### 1. *Patinig* (Independent Vowels)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `aa` | `U+E000` | `uniE000` | `U+1700` (`uni1700`) | `UE000` | Independent vowel **A** |
| `oo` | `U+E001` | `uniE001` | `U+1702` (`uni1702`) | `UE001` | Independent vowel **O** (split from U/O) |
| `uu` | `U+E002` | `uniE002` | — *(shares `U+1702`)* | `UE002` | Independent vowel **U** (disambiguated) |
| `ee` | `U+E003` | `uniE003` | — *(shares `U+1701`)* | `UE003` | Independent vowel **E** (disambiguated) |
| `ii` | `U+E004` | `uniE004` | `U+1701` (`uni1701`) | `UE004` | Independent vowel **I** (split from I/E) |

---

### 2. *Katinig* (Consonants)

#### Core & Historical Consonants (`U+E005–U+E014`)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `haha` | `U+E005` | `uniE005` | `U+1711` (`uni1711`) | `UE005` | **Ha** |
| `papa` | `U+E006` | `uniE006` | `U+1709` (`uni1709`) | `UE006` | **Pa** |
| `kaka` | `U+E007` | `uniE007` | `U+1703` (`uni1703`) | `UE007` | **Ka** |
| `sasa` | `U+E008` | `uniE008` | `U+1710` (`uni1710`) | `UE008` | **Sa** |
| `lala` | `U+E009` | `uniE009` | `U+170E` (`uni170E`) | `UE009` | **La** |
| `tata` | `U+E00A` | `uniE00A` | `U+1706` (`uni1706`) | `UE00A` | **Ta** |
| `nana` | `U+E00B` | `uniE00B` | `U+1708` (`uni1708`) | `UE00B` | **Na** |
| `baba` | `U+E00C` | `uniE00C` | `U+170A` (`uni170A`) | `UE00C` | **Ba** |
| `mama` | `U+E00D` | `uniE00D` | `U+170B` (`uni170B`) | `UE00D` | **Ma** |
| `gaga` | `U+E00E` | `uniE00E` | `U+1704` (`uni1704`) | `UE00E` | **Ga** |
| `dara` | `U+E00F` | `uniE00F` | `U+1707` (`uni1707`) | `UE00F` | **Da / Ra** (traditional unified form) |
| `ra` | `U+E010` | `uniE010` | `U+170D` (`uni170D`) | `UE010` | **Ra** (dedicated modern/archival form) |
| `yaya` | `U+E011` | `uniE011` | `U+170C` (`uni170C`) | `UE011` | **Ya** |
| `nganga` | `U+E012` | `uniE012` | `U+1705` (`uni1705`) | `UE012` | **Nga** |
| `wawa` | `U+E013` | `uniE013` | `U+170F` (`uni170F`) | `UE013` | **Wa** |
| `sambal_ra` | `U+E014` | `uniE014` | `U+171F` (`uni171F`) | `UE014` | **Archaic / Zambales Ra** |

#### Extended Modern & Phonetic Consonants (`U+E015–U+E01C`)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `impit` | `U+E015` | `uniE015` | — | `UE015` | Glottal stop consonant (*impit*) |
| `chacha` | `U+E016` | `uniE016` | — | `UE016` | **Cha** (`/tʃa/`) |
| `fafa` | `U+E017` | `uniE017` | — | `UE017` | **Fa** (`/fa/`) |
| `jaja` | `U+E018` | `uniE018` | — | `UE018` | **Ja** (`/dʒa/`) |
| `nyanya` | `U+E019` | `uniE019` | — | `UE019` | **Nya** (`/ɲa/`) |
| `shasha` | `U+E01A` | `uniE01A` | — | `UE01A` | **Sha** (`/ʃa/`) |
| `vava` | `U+E01B` | `uniE01B` | — | `UE01B` | **Va** (`/va/`) |
| `zaza` | `U+E01C` | `uniE01C` | — | `UE01C` | **Za** (`/za/`) |

#### Reserved Range (`U+E01D–U+E028`)

| Range | Font Glyph Names | XKB Keysyms | Status |
| :--- | :--- | :--- | :--- |
| `U+E01D` – `U+E028` (12 slots) | `uniE01D` – `uniE028` | `UE01D` – `UE028` | **Reserved** for future regional/historical consonant extensions |

---

### 3. *Pangudlit* (Dependent Vowel Diacritics)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `kudlit-i` | `U+E030` | `uniE030` | — *(replaces `U+1712`)* | `UE030` | Upper **kudlit** mark for vowel **/i/** |
| `kudlit-u` | `U+E031` | `uniE031` | — *(replaces `U+1713`)* | `UE031` | Lower **kudlit** mark for vowel **/u/** |
| `tuldok-e` | `U+E032` | `uniE032` | — *(disambiguated)* | `UE032` | Upper **tuldok** (dot) mark for vowel **/e/** |
| `tuldok-o` | `U+E033` | `uniE033` | — *(disambiguated)* | `UE033` | Lower **tuldok** (dot) mark for vowel **/o/** |

---

### 4. *Pamatay* (Virama / Vowel Suppressors)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `krus_virama` | `U+E034` | `uniE034` | — *(cf. `U+1714`)* | `UE034` | Spanish-colonial cross-shaped vowel killer (*krus-kudlit*) |
| `pamudpod` | `U+E035` | `uniE035` | — *(cf. `U+1715`)* | `UE035` | Slash/hook vowel killer (*pamudpod*) |

---

### 5. *Bantas* (Punctuation, Stress & Archival Marks)

| Glyph Name (URI) | PUA Codepoint | Font Glyph Name | Standard Unicode Equivalent | XKB Keysym | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `diin` | `U+E036` | `uniE036` | — | `UE036` | Stress / accent mark (*diin*) |
| `duwi` | `U+E037` | `uniE037` | — | `UE037` | Syllable or word doubler / repeater mark (*duwi*) |
| `danda1` | `U+E038` | `uniE038` | — *(cf. `U+1735`)* | `UE038` | Single vertical bar punctuation (*bantas* / comma-equivalent) |
| `danda2` | `U+E039` | `uniE039` | — *(cf. `U+1736`)* | `UE039` | Double vertical bar punctuation (period / section stop) |
| `pananong` | `U+E03A` | `uniE03A` | — | `UE03A` | Baybayin question mark (*pananong*) |
| `padamdam` | `U+E03B` | `uniE03B` | — | `UE03B` | Baybayin exclamation mark (*padamdam*) |
| `simula` | `U+E03C` | `uniE03C` | `U+204C` (`uni204C`) | `UE03C` | Opening text/section bullet (*simula*, black leftwards bullet) |
| `dulo` | `U+E03D` | `uniE03D` | — | `UE03D` | Closing text/section mark (*dulo*) |
| `gitling3` | `U+E03E` | `uniE03E` | — | `UE03E` | Triple-bar hyphen / word-break connector (*gitling3*) |

---

### 6. Unencoded Required Ligatures (`.rlig`)

To support double- and triple-stacked vowel diacritics without overlapping glyphs, the font defines eight **unencoded** OpenType Required Ligatures (`rlig` feature) triggered automatically when `kudlit` or `tuldok` marks are typed consecutively:

| Ligature Glyph Name | Encoding | Trigger Sequence | Visual Result |
| :--- | :--- | :--- | :--- |
| `kudlit2_i.rlig` | Unencoded | `kudlit-i` + `kudlit-i` | Double upper *kudlit* (`i`) |
| `kudlit3_i.rlig` | Unencoded | `kudlit-i` + `kudlit-i` + `kudlit-i` | Triple upper *kudlit* (`i`) |
| `kudlit2_u.rlig` | Unencoded | `kudlit-u` + `kudlit-u` | Double lower *kudlit* (`u`) |
| `kudlit3_u.rlig` | Unencoded | `kudlit-u` + `kudlit-u` + `kudlit-u` | Triple lower *kudlit* (`u`) |
| `tuldok2_e.rlig` | Unencoded | `tuldok-e` + `tuldok-e` | Double upper *tuldok* (`e`) |
| `tuldok3_e.rlig` | Unencoded | `tuldok-e` + `tuldok-e` + `tuldok-e` | Triple upper *tuldok* (`e`) |
| `tuldok2_o.rlig` | Unencoded | `tuldok-o` + `tuldok-o` | Double lower *tuldok* (`o`) |
| `tuldok3_o.rlig` | Unencoded | `tuldok-o` + `tuldok-o` + `tuldok-o` | Triple lower *tuldok* (`o`) |
