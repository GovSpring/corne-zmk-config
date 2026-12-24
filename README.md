# Corne Wireless ZMK Config (Voyager-Inspired + ZMK Studio)

Hardware target:
- **Board:** `nice!nano v2` (`nice_nano_v2`, ZMK `v0.3`)
- **Shield:** Standard 42-key Corne (`corne_left nice_oled` / `corne_right nice_oled`)
- **Displays:** SSD1306 OLED screens with **Bongo Cat** (left) + animated **Cat** (right) via `zmk-nice-oled`, auto-blanking on idle
- **Lighting:** WS2812 RGB underglow (starts off on boot; OLEDs stay on when RGB is off)
- **Live Remapping:** ZMK Studio enabled on the central (left) half

---

## Layout Summary

### Layer 0: Base (QWERTY)
```text
┌──────────┬───┬───┬───┬───┬───┐   ┌───┬───┬───┬───┬───┬─────┐
│ Esc      │ Q │ W │ E │ R │ T │   │ Y │ U │ I │ O │ P │ Del │
│ Ctrl/Tab │ A │ S │ D │ F │ G │   │ H │ J │ K │ L │ ; │  '  │
│ LShift   │ Z │ X │ C │ V │ B │   │ N │ M │ , │ . │ / │  —  │
└──────────┴───┴───┼───┼───┼───┤   ├───┼───┼───┴───┴───┴─────┘
                   │Win│Bsp│NAV│   │ENT│SPC│Alt│
                   └───┴───┴───┘   └───┴───┴───┘
```
* **Ctrl/Tab:** Tap for `Tab`, hold for `Left Ctrl`.
* **Left Middle Thumb (`Bsp`):** Tap for `Backspace` (double-tap & hold to repeat), hold for **Layer 1 (`Num Sym`)**.
* **Left Inner Thumb (`NAV`):** Hold for **Layer 2 (`Nav Fn`)** — makes right-hand arrows (`I/J/K/L`) super comfortable!
* **Right Thumbs:** Inner = `Enter`, Middle = `Space`, Outer = `Alt`.
* **`J`+`K` together (Mac):** Select the whole word at the cursor, or the next word if the cursor is at the end of one. Press again to move to the next word; hold `Shift` while pressing to add it to the selection instead.
* **`D`+`F` together (Mac):** Select the prior word (`Option+Shift+Left`). Repeat to add the word before it.
* **`K`+`L` together (Windows):** Select the prior word (`Ctrl+Shift+Left`). Repeat to add the word before it.
* **Bottom-right corner (`—`):** Left unmapped because that switch socket is empty.

### Layer 1: Num / Sym *(Hold Left Middle Thumb)*
```text
┌──────┬───┬───┬───┬───┬───┐   ┌───┬───┬───┬───┬───┬──────┐
│  `   │ 1 │ 2 │ 3 │ 4 │ 5 │   │ 6 │ 7 │ 8 │ 9 │ 0 │ Bksp │
│ Ctrl │ ! │ @ │ # │ $ │ % │   │ ^ │ & │ * │ - │ = │  \   │
│ Shft │ ~ │ | │ [ │ { │ ( │   │ ) │ } │ ] │ _ │ + │  —   │
└──────┴───┴───┼───┼───┼───┤   ├───┼───┼───┴───┴───┴──────┘
               │   │ ● │ADJ│   │   │   │   │
               └───┴───┴───┘   └───┴───┴───┘
```

### Layer 2: Nav / Fn *(Hold Left Inner Thumb)*
```text
┌──────┬─────┬─────┬─────┬─────┬─────┐   ┌──────┬──────┬──────┬──────┬──────┬──────┐
│ Esc  │ F1  │ F2  │ F3  │ F4  │ F5  │   │ PgUp │ Home │  Up  │ End  │ PrtSc│ Del  │
│ Ctrl │ F6  │ F7  │ F8  │ F9  │ F10 │   │ PgDn │ Left │ Down │ Rght │ Vol+ │ Mute │
│ Shft │ F11 │ F12 │ Br- │ Br+ │ Ins │   │ Caps │ Prev │ Play │ Next │ Vol- │  —   │
└──────┴─────┴─────┼─────┼─────┼─────┤   ├──────┼──────┼──────┴──────┴──────┴──────┘
                   │     │ ADJ │  ●  │   │      │      │      │
                   └─────┴─────┴─────┘   └──────┴──────┴──────┘
```

### Layer 3: Adjust *(Hold Left Middle + Left Inner Thumbs Together)*
```text
┌────────┬────────┬────────┬──────┬──────┬──────┐   ┌───┬───┬───┬───┬───┬────────┐
│ BT Clr │ BT 1   │ BT 2   │ BT 3 │ BT 4 │ BT 5 │   │   │   │   │   │   │ BTClrA │
│ USB/BT │ RGBTog │ RGBEff │ Hue+ │ Sat+ │ Bri+ │   │   │   │   │   │   │        │
│ Boot   │ Studio │ Reset  │ Hue- │ Sat- │ Bri- │   │   │   │   │   │   │   —    │
└────────┴────────┼────────┼──────┼──────┼──────┤   ├───┼───┼───┴───┴───┴────────┘
                  │        │  ●   │  ●   │      │   │   │   │   │
                  └────────┴──────┴──────┘      └───┴───┴───┘
```

---

## Flashing Instructions

1. Push this repo to GitHub — the **Actions** tab will automatically build `firmware.zip` (~2 minutes).
2. Download and unzip `firmware.zip`. It contains:
   - `corne_left_bongo_studio.uf2` → **Left half** (Bongo Cat + ZMK Studio)
   - `corne_right_bongo.uf2` → **Right half** (Animated Cat)
   - `settings_reset.uf2` → *(Only needed if the halves ever lose sync)*
3. Plug the **left half** into USB-C, double-tap its reset button so the `NICENANO` drive mounts, and copy `corne_left_bongo_studio.uf2` onto it. It will eject and reboot automatically.
4. Repeat for the **right half** using `corne_right_bongo.uf2`.

## Remapping Anytime Afterward

- **Live in browser (no reflashing):** Plug in the left half over USB, open https://zmk.studio, connect to `Corne`, and hold **Left Middle + Left Inner Thumbs + Z** (`Studio Unlock`) to edit keys live!
- **Full visual Oryx-style editor:** Open https://nickcoutsos.github.io/keymap-editor/ and point it at your GitHub repository to visually edit layers, combos, macros, and tap-hold rules.
