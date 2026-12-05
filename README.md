# Mosscode keyboard French (Français (AZERTY))

**English** · [Deutsch](README.de.md)

> [!WARNING]
> **Never tested on real hardware.** Mosscode has so far only run in the desktop simulator and in host tests. The drivers for the M5Stack PaperMono (e-paper, touch, LoRa, NFC, power) have not run on a real device yet; hardware bring-up starts in mid-December 2026. Flashing may fail or leave the device in a state that needs recovery. Use at your own risk.

Keyboard layout for the on-screen keyboard of [Mosscode](https://github.com/mosscode-os/mosscode), from Gate ABI 0.15 (OS 0.28.0). After installing from the store, "Français (AZERTY)" appears in the settings under "Keyboard"; tapping it switches it on. With several active layouts, the keyboard key at the bottom left cycles through them. If you pick the matching language, the OS switches the layout on by itself.

The key next to "1#" opens a separate layer for é, è, ê, ë, à, â, ç, ù, û, ü, ô, î, ï, œ, æ, « », € and °.

|  |
| --- |
| <img src="docs/images/settings-fr.png" width="240" alt="Settings with the layout Français (AZERTY) active"> |
| Settings with the layout "Français (AZERTY)" active |

Screenshot from the simulator, French UI.

The layout still needs to be proofread by native speakers. Corrections are welcome as pull requests.

## Contents

| File | Contents |
| --- | --- |
| `app.json` | package of kind `keyboard`, layout `fr-azerty` |
| `assets/layout.txt` | the keys per layer (format: `mosscode/components/mc_kbd/include/mc_kbd.h`) |
| `assets/font-*.bin` | extra fonts (IBM Plex, LVGL binary format) for œ and Œ |

## Building

```sh
./build.sh            # build/org.mosscode.kbd-fr-<version>.spore
./build.sh --fonts    # regenerate the fonts first
```

Needs the SDK and the OS `spore` tool, like the apps (`spore pack` checks `layout.txt`); `--fonts` needs the OS repo next to it and `npx` for `lv_font_conv`.

## License

MIT, see `LICENSE`. The fonts come from IBM Plex (SIL Open Font License 1.1, text in `assets/LICENSE-IBMPlex.txt`).
