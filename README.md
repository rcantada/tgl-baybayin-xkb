# Tagalog & Baybayin Historical Transcription XKB Layouts (`tgl-baybayin-xkb`)

Custom X Keyboard Extension (XKB) layout variants for Linux (Ubuntu / Kubuntu KDE Plasma) built for 16th–19th century Philippine archival transcriptions, *Doctrina Christiana* (1593) Baybayin texts, modernized Baybayin (*B17+*), and a reformed digraph-free Latin Tagalog orthography.

This repository extends the upstream Philippine (`ph`) XKB symbols and rules files and serves as the shared input method for historical Philippine woodcut and letterpress typefaces (such as **deVera1593-Woodcut**).

---

## Compatibility & Important Warnings

> **Tested Environment:** This modification was built and tested specifically on **Ubuntu 24.04.5 LTS** (and targets Ubuntu 22.04+). Compatibility with other Linux distributions or desktop environments has not been tested.

> **Warning — Modified Base `Filipino` (`basic`) Layout:** Inside `xkb/symbols/ph`, even the default `basic` (`Filipino`) layout has been **heavily modified**—with existing Unicode mappings swapped around to support transcribing 16th–19th century Spanish-colonial Philippine documents (historical diacritics and archival transcription marks). Do not overwrite `/usr/share/X11/xkb/symbols/ph` without backing up your original file first, especially if you rely on the stock Ubuntu Filipino layout.

> **System Updates:** Ubuntu package updates to `xkb-data` will overwrite modified files inside `/usr/share/X11/xkb/`. Keep a local copy of this repository so you can re-apply the changes after OS updates.

---

## Included Layout Variants

In addition to exposing the modified base `Filipino` layout explicitly in the XKB rules, this mod adds three Tagalog (`tgl`) variants registered in `base.lst`, `base.xml`, `evdev.lst`, and `evdev.xml`:

| Variant ID | Display Name in System Settings | Language Tag | Purpose & Orthography |
| :--- | :--- | :--- | :--- |
| `basic` *(modified)* | **Filipino** | `fil` | Stock `ph` layout with swapped Unicode slots tailored for transcribing **16th–19th century Spanish-colonial Philippine Latin documents** (historical diacritics and transcription marks). |
| `qwerty-tgl-latin` | **Tagalog (QWERTY, Latin)** | `tgl` | Experimental reformed modification of Lope K. Santos' *Abakada* that avoids consonant digraphs and double consonants using single glyphs (`nga` → `ꬼ`/`Ŋ`, `sh` → `š`/`Š`, `cha` → `č`/`Č`) and `ᐞ` (Canadian Syllabics glottal stop) in place of the question-mark glottal (`ʔ`). |
| `qwerty-tgl-b17` | **Tagalog (QWERTY, B17 Baybayin)** | `tgl` | Traditional 17-character *Baybayin* (*B17*) as documented in the 1593 *Doctrina Christiana* and early printed works. |
| `qwerty-tgl-b17atbp` | **Tagalog (QWERTY, B17atbp Baybayin)** | `tgl` | Modernized *Baybayin* (**B17+** / *at iba pa*) supporting reformed orthography extensions (five-vowels, loan word consonants, etc.). |

---

## Visual Keymap Charts

### Filipino (Modified 16th–19th c. Latin Transcription)
![Filipino Keyboard Map](docs/keymap-filipino.png)

### Tagalog (QWERTY, Latin; Experimental)
![Tagalog Latin Keyboard Map](docs/keymap-tgl-latin.png)

### Tagalog (QWERTY, B17 Baybayin)
![Tagalog B17 Baybayin Keyboard Map](docs/keymap-tgl-B17.png)

### Tagalog (QWERTY, B17atbp Baybayin)
![Tagalog B17atbp Baybayin Keyboard Map](docs/keymap-tgl-B17atbp.png)

*(See [`docs/PUA-mapping.md`](docs/PUA-mapping.md) for the full `U+E000–U+E03E` codepoint specification used by the `B17atbp` layout, and [`docs/HOWTO-KDE-FAST-SWITCHING.md`](docs/HOWTO-KDE-FAST-SWITCHING.md) for single-key layout toggling in KDE Plasma.)*

---


## Repository Structure

The `xkb/` folder mirrors the system directory structure under `/usr/share/X11/xkb/`:

```text
tgl-baybayin-xkb/
├── README.md                  # Setup instructions, warnings, & variant reference
├── LICENSE                    # MIT/X11 License for custom layout variants
├── COPYING                    # Upstream xkeyboard-config provenance & license notices
│
└── xkb/                       # Mirrors /usr/share/X11/xkb/
    ├── rules/
    │   ├── base.lst
    │   ├── base.xml
    │   ├── evdev.lst
    │   └── evdev.xml
    └── symbols/
        └── ph                 # Modified Philippine symbols file (basic + qwerty-tgl-* variants)
```

---

## Installation Instructions (Ubuntu 22.04 / 24.04.5 LTS)

All installation commands modify system directories and require `sudo`.

### 1. Back Up Your Original System Files

Before replacing anything, back up your stock `ph` symbols and XKB rules files:

```bash
mkdir -p ~/xkb-backup/rules ~/xkb-backup/symbols
cp /usr/share/X11/xkb/symbols/ph ~/xkb-backup/symbols/
cp /usr/share/X11/xkb/rules/{base.lst,base.xml,evdev.lst,evdev.xml} ~/xkb-backup/rules/
```

### 2. Copy the Modified Files into `/usr/share/X11/xkb/`

From the root directory of this repository, copy the `symbols` and `rules` files to their system locations:

```bash
sudo cp xkb/symbols/ph /usr/share/X11/xkb/symbols/
sudo cp xkb/rules/{base.lst,base.xml,evdev.lst,evdev.xml} /usr/share/X11/xkb/rules/
```

### 3. Set Ownership (`root:root`) and Permissions (`644`)

Ensure the copied rules and symbols files are owned by `root:root` and have standard `644` (`-rw-r--r--`) read permissions:

```bash
sudo chown root:root /usr/share/X11/xkb/symbols/ph
sudo chown root:root /usr/share/X11/xkb/rules/{base.lst,base.xml,evdev.lst,evdev.xml}

sudo chmod 644 /usr/share/X11/xkb/symbols/ph
sudo chmod 644 /usr/share/X11/xkb/rules/{base.lst,base.xml,evdev.lst,evdev.xml}
```

### 4. Clear Cached Keymaps and Reconfigure `xkb-data`

Remove stale compiled `.xkm` keymap caches and trigger `dpkg-reconfigure` so Ubuntu registers the updated rules:

```bash
sudo rm -f /var/lib/xkb/*.xkm
sudo dpkg-reconfigure xkb-data
```

*(Note: After running `dpkg-reconfigure xkb-data`, verify that your custom files in `/usr/share/X11/xkb/` were not reset to package defaults. If they were overwritten, re-run Steps 2 and 3, then reboot or log out and back in.)*

### 5. Enable the Layout in System Settings (KDE Plasma / GNOME)

1. Open **System Settings** > **Keyboard** (Input Devices).
2. Add a new keyboard layout and search for **Tagalog** or **Filipino**.
3. Select the variant(s) you need:
   - `Filipino` *(modified 16th–19th c. Latin transcription layout)*
   - `Tagalog (QWERTY, Latin)` *(reformed digraph-free Abakada)*
   - `Tagalog (QWERTY, B17 Baybayin)`
   - `Tagalog (QWERTY, B17atbp Baybayin)`
4. Apply your changes and switch layouts using your desktop shortcut (e.g., `Super + Space`).

---

## Credits & Licensing

- **Custom Variants (`qwerty-tgl-latin`, `qwerty-tgl-b17`, `qwerty-tgl-b17atbp`):** Licensed under the **MIT/X11 License** (see `LICENSE`).
- **Upstream Base Files:** Derived from [`xkeyboard-config`](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config), extending the *Philippines National Keyboard Layout* originally contributed by **JC John Sese Cuneta** and the **Ubuntu Philippines LoCo Team**. All original headers are preserved in `xkb/symbols/ph`, and upstream license terms are included in `COPYING`.
