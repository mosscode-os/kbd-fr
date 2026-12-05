# Mosscode-Tastatur Französisch (Français (AZERTY))

[English](README.md) · **Deutsch**

> [!WARNING]
> **Noch nie auf echter Hardware getestet.** Mosscode lief bisher nur im Simulator auf dem PC und in Host-Tests. Die Treiber für das M5Stack PaperMono (E-Paper, Touch, LoRa, NFC, Energie) liefen noch auf keinem echten Gerät; die Inbetriebnahme beginnt Mitte Dezember 2026. Flashen kann fehlschlagen oder das Gerät in einen Zustand bringen, der eine Wiederherstellung braucht. Nutzung auf eigene Gefahr.

Tastaturlayout für die Bildschirmtastatur von [Mosscode](https://github.com/mosscode-os/mosscode), ab Gate-ABI 0.15 (OS 0.28.0). Nach der Installation aus dem Store steht „Français (AZERTY)“ in den Einstellungen unter „Tastatur“; Antippen schaltet es an. Mit mehreren aktiven Layouts wechselt die Tastaturtaste unten links zwischen ihnen. Wählt man die passende Sprache, schaltet das OS das Layout selbst ein.

Die Taste neben „1#“ öffnet eine eigene Ebene für é, è, ê, ë, à, â, ç, ù, û, ü, ô, î, ï, œ, æ, « », € und °.

|  |
| --- |
| <img src="docs/images/settings-fr.png" width="240" alt="Einstellungen mit aktivem Layout Français (AZERTY)"> |
| Einstellungen mit aktivem Layout „Français (AZERTY)“ |

Screenshot aus dem Simulator, Oberfläche auf Französisch.

Das Layout soll noch von Muttersprachlern gegengelesen werden. Korrekturen sind als Pull Request willkommen.

## Inhalt

| Datei | Inhalt |
| --- | --- |
| `app.json` | Paket der Art `keyboard`, Layout `fr-azerty` |
| `assets/layout.txt` | die Tasten je Ebene (Format: `mosscode/components/mc_kbd/include/mc_kbd.h`) |
| `assets/font-*.bin` | Zusatzschriften (IBM Plex, LVGL-Binärformat) für œ und Œ |

## Bauen

```sh
./build.sh            # build/org.mosscode.kbd-fr-<version>.spore
./build.sh --fonts    # vorher die Schriften neu erzeugen
```

Braucht das SDK und das `spore`-Werkzeug des OS wie die Apps (`spore pack` prüft `layout.txt`); `--fonts` braucht das OS-Repo daneben und `npx` für `lv_font_conv`.

## Lizenz

MIT, siehe `LICENSE`. Die Schriften stammen aus IBM Plex (SIL Open Font License 1.1, Text in `assets/LICENSE-IBMPlex.txt`).
