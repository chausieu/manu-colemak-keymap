# manu-colemak: ErgoDox EZ keymap

A Colemak keymap for the ErgoDox EZ with code-snippet macros and combos for Shopify Liquid, HTML/Bootstrap and git.

- Keymap source: `keyboards/ergodox_ez/keymaps/manu-colemak/` (`keymap.c`, `config.h`, `rules.mk`)
- Backup and history on GitHub: [chausieu/manu-colemak-keymap](https://github.com/chausieu/manu-colemak-keymap)
- Claude Code skill: `keyboards/ergodox_ez/.claude/skills/ergodox-keymap/SKILL.md`

## QMK version (pinned, do not update)

The keymap only builds on the QMK version below. Newer QMK renamed or removed names it uses (`KC_BSPACE`, `KC_LSHIFT`, `KC_SCOLON`, `RESET`, `fn_actions`, `biton32`, the `uint32_t layer_state_set_user` signature, and `COMBO_COUNT`), so **do not `git pull` or `qmk setup` this checkout**.

| Component | Version |
|---|---|
| qmk_firmware | tag `0.17.9`, commit `dccb8ff7d6e2d73f0592c30e9f8498dcbf17c9e1` (2022-08-13) |
| lib/lufa submodule | `549b97320d515bfca2f95c145a67bd13be968faa` |
| QMK CLI | 1.1.1 |
| Compiler | avr-gcc 8.5.0, from QMK MSYS (`C:\QMK_MSYS`) |
| Keyboard target | `ergodox_ez` (builds as `ergodox_ez/base`) |

Check before building. The first command must print `0.17.9`:

```
git -C C:\Users\SieuChau\qmk_firmware describe --tags
git -C C:\Users\SieuChau\qmk_firmware rev-parse HEAD
```

All other keyboards were deleted from this checkout to save space. `git status` shows them as deleted. That is expected; do not commit it in this checkout.

## Build

Open **QMK MSYS** and run:

```
qmk compile -kb ergodox_ez -km manu-colemak
```

The output is `.build/ergodox_ez_base_manu-colemak.hex`, and a copy is put in the `qmk_firmware` root. A good build ends with `The firmware size is fine` (about 79% used).

## Flash

1. Open the `.hex` in ZSA **Keymapp** (or Wally) and start flashing, or run `qmk flash -kb ergodox_ez -km manu-colemak`.
2. When it waits for the keyboard, press **RESET**: hold **Up arrow** (left half, bottom row, 3rd key) and press the **top-right key** of the right half. Or push a paperclip into the reset hole.

## Layers

| Layer | Reach it by | Contents |
|---|---|---|
| 0 | default | Colemak; hold-for-layer keys on the arrow keys, mod-tap keys on the thumbs |
| 1 | hold left-thumb Enter | Navigation (Home/End/arrows/PgUp/PgDn), Ctrl shortcuts, brackets |
| 2 | hold right-thumb Enter | Mouse movement and buttons, browser back/forward, volume, F13–F17 |
| 3 | hold Left arrow or Grave | F1–F12, numpad, Liquid/HTML macros |
| 4 | hold Z | Liquid `assign`/`append`/`render`, azcopy, Ctrl+Alt shortcuts |
| 5 | hold Right arrow | Tab switching; top-left key = MO(6) |
| 6 | hold Up arrow | RESET (top-right key), tab switching |
| 7 | (not reachable) | numpad |

Other features: one-key Alt-Tab (Alt held for 400 ms after the last tap), and LEDs that show Caps Lock and layers 1–3.

## Combos (press keys together)

| Keys | Output |
|---|---|
| H+I+A / H+I+C / H+I+P / H+I+U | `git add .` / `git commit -m ""` / `git push origin ` / `git pull` |
| H+E+I+P | `git push heroku ` |
| H+S+T | `localhost:` |
| L+P+R | Address bar: replaces `http://localhost:9299` with `https://premioinc.com` and keeps the path (see below) |
| P+R+M | `premioinc.com` |
| P+R+/ / P+A+/ | `/products/` / `/pages/` |
| C+L+E / C+L+X | `className=""` / `class=""` |
| S+T+Y | `style=` |
| I+T+A | YouTube thumbnail URL, cursor at the video ID |
| D+M+E | `'+DELETE_METAFIELD+` |
| S+I+G | signature |
| D+R+E / T+R+E / R+E+G / D+O+T | ° / ™ / ® / • |
| T+K+S / T+K+Y | `Thanks` / `Thank you` |
| D+N+E | `done` |
| D+I+R+N+E | PowerShell bulk rename |
| W+I+T / H+E+I | `width` / `height` |
| C+N+E / C+L+U | `container` / `container-fluid` |
| P+O+S+R | `position-relative` |
| R+.+C | `.row.align-items-center.justify-content-center.gy-3` + Tab |
| R+.+G | gradient button snippet |
| S+P+. | `section.container.py-5` |
| F+L+U | `\| file_img_url: "" ` with cursor inside the quotes |

`COMBO_COUNT` in `config.h` must equal the number of entries in `key_combos` (currently 33).

### L+P+R (localhost to premioinc.com)

It presses Ctrl+L, Home, selects 21 characters (`http://localhost:9299`), types `https://premioinc.com` and presses Enter. It needs these:

- Chrome/Edge: right-click the address bar and tick **Always show full URLs**. Otherwise `http://` is hidden and the wrong characters are selected.
- The URL must start with `http://localhost:9299` (the `shopify theme dev` default for this setup). For `https://`, change the 21 in `keymap.c` to 22.

## Notes

- **Liquid macros leave off the closing tag on purpose.** For example, `{% comment ` has no `%}`: Sublime Text adds the ending. Don't "fix" them.
- **No secrets in the keymap.** Every string in `keymap.c` ends up readable in the `.hex` and in this repo. The `AZCOPY` macro (layer 4) types the azcopy command and blob URL *without* a SAS token; add the `?sv=...&sig=...` part yourself, or use `azcopy login`. An older token is still in this repo's git history, so treat it as exposed and revoke it in Azure.
- Don't compile from Git Bash: running QMK MSYS's bash from it fails with `cygheap base mismatch`. Use the QMK MSYS window, or PowerShell: `$env:MSYSTEM='MINGW64'; & C:\QMK_MSYS\usr\bin\bash.exe -lc 'cd /c/Users/SieuChau/qmk_firmware && qmk compile -kb ergodox_ez -km manu-colemak'`.
