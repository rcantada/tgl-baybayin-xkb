# Fast Layout Switching in KDE Plasma (Filipino ↔ Baybayin)

Transcribing 16th–19th century Philippine texts—such as the 1593 *Doctrina Christiana*—frequently requires switching back and forth between Spanish-colonial Latin (`Filipino`) and `Baybayin` (`Tagalog (QWERTY, B17 Baybayin)` or `Tagalog (QWERTY, B17atbp Baybayin)`) within the same sentence.

Clicking the tiny system tray layout icon breaks typing flow. Instead, you can configure **KDE Plasma's "Spare layouts" feature** to toggle instantly between your two primary transcription layouts using a single physical key—while keeping `English (US)` and other layouts safely parked out of the main toggle loop.

---

## Step-by-Step Setup (Ubuntu / Kubuntu KDE Plasma)

1. Open **System Settings** → **Input Devices** → **Keyboard**.
2. Switch to the **Layouts** tab.
3. Under **Shortcuts for Switching Layout**, click the **Main shortcuts** field and assign a dedicated single-key toggle:
   - **Recommended key:** **`Scroll Lock`** (or the **`Menu`** key).
   - **Hardware LED bonus:** Using **`Scroll Lock`** turns on your keyboard's physical Scroll Lock indicator light whenever you toggle into the secondary layout, giving you immediate visual confirmation of your active script without looking at the screen.
4. At the bottom of the **Layouts** tab, check **Spare layouts** so your remaining layouts (such as `English (US)`) remain accessible via the panel widget without cluttering your quick-toggle rotation.
5. In the layout list, drag and reorder your two active transcription layouts to the **very top** (positions 1 and 2):
   1. `Filipino` *(modified 16th–19th c. Latin transcription layout)*
   2. `Tagalog (QWERTY, B17 Baybayin)` or `Tagalog (QWERTY, B17atbp Baybayin)`
6. Set **Main layout count** to **`2`**.
7. Click **Apply** to save your changes.

> **⚠️ WARNING — Do Not Click "Configure layouts":**
> Avoid clicking the **"Configure layouts"** reset/reconfigure trigger once your custom variants are arranged, as it can wipe your custom-ordered variant list and force you to add them again from scratch.

---

## How It Works in Practice

* **1-Tap Toggling:** Pressing **`Scroll Lock`** (or your chosen shortcut) now switches cleanly back and forth between **Filipino (Latin)** and **Tagalog (Baybayin)** in a single keystroke.
* **Keeping English (US) in the Loop (Optional):** If you prefer to include `English (US)` in your keyboard toggle cycle, move it into the top 3 positions and increase **Main layout count** to **`3`**. Keep in mind that a 3-layout rotation requires pressing the shortcut twice to cycle past English during rapid bilingual transcription.
* **Accessing Spare Layouts:** Any layout below the **Main layout count** cutoff stays in your spare pool—you can still select it anytime by clicking the keyboard layout indicator in your KDE panel.
