---
name: ergodox-keymap
description: Edit, build, check and flash the manu-colemak ErgoDox EZ QMK keymap (combos, SEND_STRING macros, layers) on the pinned QMK 0.17.9 checkout, and sync it to the chausieu/manu-colemak-keymap repo. Use when adding or removing a combo or macro, changing a key, compiling or checking a .hex, or flashing the keyboard.
---

# ErgoDox EZ manu-colemak keymap

## Where things are

| What | Path |
|---|---|
| Build copy (edit this one) | `C:\Users\SieuChau\qmk_firmware\keyboards\ergodox_ez\keymaps\manu-colemak\` (`keymap.c`, `config.h`, `rules.mk`) |
| Git repo (backup, push here) | `C:\Users\SieuChau\Documents\Projects\manu-colemak-keymap` → github.com/chausieu/manu-colemak-keymap |
| Firmware output | `C:\Users\SieuChau\qmk_firmware\.build\ergodox_ez_base_manu-colemak.hex` (and a copy in the qmk_firmware root) |
| Readme | `keyboards\ergodox_ez\README-manu-colemak.md` |

`qmk_firmware` is a clone of the official qmk/qmk_firmware repo. Never commit or push there; all other keyboards were deleted from it on purpose.

## 1. Check the QMK version first (every time)

The keymap only compiles on this exact version. Run the check and **stop and tell the user** if anything differs. Never `git pull`, `git checkout` another ref, `qmk setup` or update submodules to "fix" it.

| Component | Expected |
|---|---|
| `git -C C:/Users/SieuChau/qmk_firmware describe --tags` | `0.17.9` |
| `git -C C:/Users/SieuChau/qmk_firmware rev-parse HEAD` | `dccb8ff7d6e2d73f0592c30e9f8498dcbf17c9e1` |
| `lib/lufa` (`git submodule status lib/lufa`) | `549b97320d515bfca2f95c145a67bd13be968faa` |
| `qmk --version` (QMK MSYS) | `1.1.1` |
| `avr-gcc --version` (QMK MSYS) | `8.5.0` |

Use the old keycode names this version has (`KC_BSPACE`, `KC_LSHIFT`, `KC_SCOLON`, `KC_PGDOWN`, `RESET`, `KC_TRANSPARENT`). Don't "modernize" them: on 0.17.9 the new names may not exist.

## 2. Edit the keymap

**Add a combo + macro.** Make 4 edits in `keymap.c`, then 1 in `config.h`:
1. Add a new name at the end of `enum custom_keycodes` (put a comma after the previous last entry).
2. Add `const uint16_t PROGMEM <name>_combo[] = {KC_A, KC_B, KC_C, COMBO_END};` after the other combo arrays.
3. Add `COMBO(<name>_combo, <KEYCODE>)` to `key_combos[]` (watch the commas).
4. Add a `case <KEYCODE>: if (record->event.pressed) { SEND_STRING("..."); } break;` in `process_record_user`.
5. Increase `COMBO_COUNT` in `config.h`. It **must equal** the number of entries in `key_combos[]`.

**Remove a macro.** Delete its enum entry, its `case`, its `*_combo[]` array and `COMBO(...)` line if it has them, and replace every use on a layer with `KC_TRANSPARENT`. Lower `COMBO_COUNT` if a `COMBO(...)` line was removed. Then grep for the name: nothing may remain.

Before choosing combo keys, grep the `*_combo[]` arrays so the new key set isn't already taken.

Rules:
- **Liquid macros leave off the closing `%}` on purpose** (Sublime Text completes it), e.g. `SEND_STRING("{% comment ");`. Never "fix" them, and don't report them as bugs.
- `keymap.c` may have LF or CRLF line endings; keep whatever it has. Don't rewrite the whole file with a script that changes line endings.
- **Never put a password, token or key in a macro.** Every `SEND_STRING` is readable in the `.hex` and gets pushed to GitHub. The `AZCOPY` macro deliberately has no SAS token; don't add one back. If the user asks for one, explain why and suggest they paste it after the macro types.

## 3. Build

Compile from **PowerShell** through QMK MSYS. From Git Bash, QMK MSYS's bash crashes with `cygheap base mismatch`:

```powershell
$env:MSYSTEM='MINGW64'; & C:\QMK_MSYS\usr\bin\bash.exe -lc 'cd /c/Users/SieuChau/qmk_firmware && qmk compile -kb ergodox_ez -km manu-colemak 2>&1 | tail -6'
```

- Success ends with `The firmware size is fine - N/32256`. Report the percentage. Over 32256 bytes will not fit.
- Avoid `"` and `|` inside a `grep -E` pattern in that one-liner: PowerShell mangles the quotes. For anything more complex, write a `.sh` file to the scratchpad and run `bash.exe -l <file>`.
- The 8-line "Welcome to QMK MSYS!" banner is normal.

## 4. Check a .hex

To confirm which build a `.hex` is: compare its SHA-256 (`Get-FileHash`) with `.build\ergodox_ez_base_manu-colemak.hex`. To see what's inside, run `avr-objcopy -I ihex -O binary in.hex out.bin` in QMK MSYS, then search the binary for macro strings (for example `localhost:` or `premioinc.com`). If `avr-objcopy` succeeds, the hex checksums are valid.

## 5. Flash

Tell the user to open the `.hex` in ZSA Keymapp (or run `qmk flash -kb ergodox_ez -km manu-colemak`), then press RESET: hold **Up arrow** (left half, bottom row, 3rd key) and tap the **top-right key** of the right half (layer 6). A paperclip in the reset hole also works. You can't flash for them.

## 6. Sync to the repo

After a successful build, check that the firmware has no secret (for example, search the binary for `sig=`). Then copy `keymap.c`, `config.h`, `rules.mk` and the new `.hex` (as `ergodox_ez_base_manu-colemak.hex`) into `C:\Users\SieuChau\Documents\Projects\manu-colemak-keymap`. Also copy `README-manu-colemak.md` as `README.md` and this skill to `.claude/skills/ergodox-keymap/SKILL.md`, if they changed. Commit and push only when the user asks.
