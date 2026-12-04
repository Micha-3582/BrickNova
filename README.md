# Brick Nova

Ein Retro-Arcade-Ausbrecherspiel für den Browser: Ball, Schläger, Steinwände – mit Chiptune-Soundtrack, der komplett im Browser erzeugt wird.

Eine einzige Datei (`index.html`), keine Abhängigkeiten, kein Build-Schritt.

## Spielen

`index.html` im Browser öffnen – oder lokal ausliefern:

```bash
python -m http.server 8823
```

und `http://localhost:8823` aufrufen.

| Taste | Funktion |
|---|---|
| Maus / Touch / ← → (A/D) | Schläger bewegen |
| Klick / Leertaste | Ball starten, Laser feuern |
| P / Esc | Pause |
| M / N | Musik / Effekte an/aus |

## Was drinsteckt

- **Sanfter Einstieg:** Level 1 startet langsam, das Tempo steigt mit Spielzeit, Treffern und Level. Nach einem Ballverlust gibt es wieder etwas nach.
- **Präzise Physik:** Der Abprallwinkel ergibt sich nur aus dem Treffpunkt am Schläger (Mitte senkrecht, Rand bis 62°). Feste Teilschritte verhindern, dass der Ball durch Steine tunnelt.
- **Levelübergang:** Die Spielschleife hält an, „GESCHAFFT!“ mit Bonus, Feuerwerk und Fanfare, danach fällt das neue Level ins Bild und das Spiel startet sauber neu.
- **Musik und Klang:** Eigene Melodie mit Rechteckwellen, Bass, Akkorden und Rauschschlagzeug über die Web Audio API. Alle Effekte sind auf die Tonart abgestimmt. Der Ton startet erst mit dem Start-Knopf.
- **8 Level**, danach endlos mit härteren Steinen. Farbige, harte und unzerstörbare Steine.
- **Extras:** Breit, Multi, Zeitlupe, Laser, Feuerball, Extraleben.
- Rekord wird im Browser gespeichert.

## Technik

HTML5 Canvas, Vanilla JavaScript, Web Audio API. Schriften: Press Start 2P und Chakra Petch (Google Fonts, SIL Open Font License).

## Lizenz

Copyright (C) 2026 Michael Arthen

Brick Nova ist freie Software: Du kannst sie unter den Bedingungen der GNU General Public License, Version 3, weitergeben und/oder verändern. Den vollständigen Text findest du in [LICENSE](LICENSE).
