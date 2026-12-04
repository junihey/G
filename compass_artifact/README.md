# max-bausteine

> **Art:** Werkzeug · **Spec:** `wwww-installation`, `digital-twins` · **Stand:** zuletzt geändert 2026-11

Bausteine für Max, die man wie ein Objekt einsetzt: in gen~ für Klang, in Jitter für Bild, in v8 für Controller. Ein Unterordner pro Familie. Manche sind Nachbauten eines Vorbilds, manche eigene Ideen. Das steht in der Spalte „Vorbild“, nicht im Ordnernamen, denn eine Familie kann beides enthalten.

**Angelegt am 12. Oktober 2026** als `max-replikate`. Am 21. Oktober 2026 kam `jitter-bibliothek` als Familie `tiefe` dazu, mit ihrer Historie.

## Die Familien

| Familie | Plattform | Vorbild | Stand |
|---|---|---|---|
| [Rung Divisions](rung-divisions/README.md) | gen~ | Fancyyyyy Rung Divisions | Alle Ein- und Ausgänge laufen als gen~, Flip und Reset offen |
| [A-196 PLL](a-196/README.md) | gen~ | Doepfer A-196 | Drei Komparatoren, Tiefpass und VCO laufen als gen~, VCO noch exponentiell statt linear |
| [tiefe](tiefe/README.md) | Jitter | `tiefe.linien`: Stream „Live Patching“ · die anderen: eigen | Die Bausteine laden in Max ohne Fehler, geprüft nur mit der Ersatz-Tiefe |
| [feedback](feedback/README.md) | Jitter | eigen, nach der Recherche zum Video-Feedback und `virilio-kamera` | `feedback.kern` läuft in Max mit dem Testvideo, gemessen am 01.12.2026; mit der Kamera nicht gespielt |
| [Digital Twins](digital-twins/README.md) | Max, v8 | Faderfox EC4, Faderfox PC12, ROLI Lightpad Block, this.is.NOISE NMSVE | Alle vier funktionieren am Gerät, mit Looper, Federn und Presets |
| [Platz](platz/README.md) | Max, v8 | eigen, aus `platz-test` in `wwww-performance` | Laden, Überblenden und Platz-Regler laufen, gemessen und gehört |
| [vektorfiguren](vektorfiguren/README.md) | Jitter | Konstruktionsansicht aus einem TouchDesigner-Video | Editor mit drei Ebenen und Überblendung. Ein Werkzeug, kein Baustein, deshalb ohne Datenblatt. |
| [Hüllkurve](huellkurve/README.md) | gen~, Modul für `platz` | Joranalogue Contour 1, 4ms PEG | Folgen, Auslösen, Kreisen am Ping und gezeichnete Kurven laufen, lautlos gemessen |
| [Mixer](mixer/README.md) | gen~ `mischkern`, Modul für `platz` | Make Noise Jumbler, Joranalogue Morph 4, WMD Sequential Switch Matrix | 8 × 8 mit Rotate, Radiate, Morph und Szenen, Presets aus `mixer.json` der Anwendung, gemessen am 03.12.2026 |
| [Analyse](analyse/README.md) | Modul für `platz` | eigen | aus dem Mix-Patch, lädt ohne Fehler |
| [Merkmale](merkmale/README.md) | Modul für `platz` | eigen | aus dem Mix-Patch, lädt ohne Fehler |
| [Fahne](fahne/README.md) | Modul für `platz` | eigen | aus dem Mix-Patch, lädt ohne Fehler |
| [Raum](raum/README.md) | gen~, Modul für `platz` | DBAP | aus dem Mix-Patch, lädt ohne Fehler |
| [PM-Bank](pmbank/README.md) | gen~, Modul für `platz` | `Desktop\fft\resynth\pmoscbank.maxpat` | aus dem Mix-Patch, lädt ohne Fehler |
| [Phase Distortion](phasendistortion/README.md) | Modul für `platz` | Casio CZ, tonyobr | aus dem Mix-Patch, lädt ohne Fehler |
| [Doppelgänger](doppelgaenger/README.md) | gen~, Modul für `platz` | eigen | aus dem Mix-Patch, lädt ohne Fehler |
| [Zufallsweg](zufallsweg/README.md) | Modul für `platz` | `rwle3_tonyobr` | aus dem Mix-Patch, lädt ohne Fehler |
| [Modulation](modulation/README.md) | Max, v8, gen~ `mischkern` | eigen | rechnet mit dem Kern des Mixers, gemessen am 03.12.2026 |
| [Laguerre](laguerre/README.md) | gen~, Modul für `platz` | Patch `laguerre` im Katalog | Kern mit acht Ausgängen, Anleitung, Datenblatt und Hörproben, gemessen am 02.12.2026 |
| [Sidechain](sidechain/README.md) | gen~, Modul für `platz` | eigen | drei Bänder, Raster 8 × 8 im Preset, Vorrang und Auslöser, gemessen am 02.12.2026; ein Knacken beim Wandern einer Bandgrenze ist offen |
| [Sequencer](sequencer/README.md) | gen~, Modul für `platz` | eigen | vor, zurück und zufällig, Länge 1 bis 16, gemessen am 03.12.2026; mit dem Mixer zusammen nicht gemessen |
| [Treiber](treiber/README.md) | v8 | eigen | wählt beim Öffnen den Audio-Treiber nach Stichwort, geprüft mit MOTU, ES-8 offen. Ein Werkzeug, ohne Datenblatt. |
| [Pegel](pegel/README.md) | Max, v8 | eigen | ein Meter pro Kanal eines Bündels, gebaut am 26.11.2026 für den Mix-Patch. Ein Werkzeug, ohne Datenblatt. |
| [Oszi](oszi/README.md) | Max, v8, gen~ | eigen | eine Periode jedes Kanals stehend, alle vom selben Anfang, gemessen am 03.12.2026. Ein Werkzeug, ohne Datenblatt. |
| [Signalnetz](signalnetz/README.md) | Max, v8 | eigen | Plätze, Buchsen und Geräte einer Anwendung als Netz, mit Pegeln, Anteilen und `oszi` als Lupe, gemessen am 03.12.2026. Ein Werkzeug, ohne Datenblatt. |
| [Hörprobe](hoerprobe/README.md) | Max, v8 | eigen | baut beim Öffnen die Hörprobe-Presets einer Anwendung aus den Modulen ihrer Plätze, gebaut am 27.11.2026. Ein Werkzeug, ohne Datenblatt. |
| [Gleiten](gleiten/README.md) | Max, v8 | eigen | ein Schalter für das Gleiten der Platz-Regler in allen Plätzen, Zeit und Art, gebaut am 29.11.2026. Ein Werkzeug, ohne Datenblatt. |
| [Comfy](comfy/README.md) | Node, `node.script` | eigen, aus `sa3-medium` und `sa3-sfx-matrix` | Stable Audio 3 über ComfyUI, ein Klang oder eine Matrix, zusammengeführt am 27.11.2026. Ein Werkzeug, ohne Datenblatt. |
| [Wahl](wahl/README.md) | Max, v8 | eigen | wählt aus einem Bündel ein Signal, mit Menü und Preset, gebaut am 27.11.2026 für „Tor von“ im Rack-Patch. Ein Werkzeug, ohne Datenblatt. |
| [Gesang](gesang/README.md) | Node, `node.script`, Python, OpenUtau | eigen | singt einen Text Zeile für Zeile mit einer Stimme aus OpenUtau, ohne dessen Oberfläche; Notenliste zum Ändern, gebaut am 27.11.2026, erste Anwendung die Gedichte des Hefts 25920. Ein Werkzeug, ohne Datenblatt. |

**Neun Familien kamen am 20.11.2026 aus dem Mix-Patch** `zaehlen\wwww-performance\mix\`, dazu die Hüllkurve neu. Seit dem 02.12.2026 hat jede ein Datenblatt im Katalog. Ein Platz findet sie, weil `zaehlen\max-bausteine` mit Unterordnern im Suchpfad von Max steht, seit demselben Tag.

Im Katalog des Vaults (`Desktop\C\katalog\`) hat jeder Baustein den Typ `baustein`, und das Vorbild steht im Feld `vorbild`.

## Was ein Baustein sein soll

**Ein Baustein deckt seine Funktion vollständig ab, nicht den einen Fall, für den er entsteht.** Eine Hüllkurve kann folgen, auslösen und kreisen, auch wenn der Rack-Patch heute nur folgt. Ein Mixer legt jede Zeile auf jede Spalte, auch wenn ein Patch nur eine braucht. So wird ein Baustein in der nächsten Anwendung wieder genommen, statt eine zweite Fassung neben die erste zu stellen. Festgelegt vom Nutzer am 20.11.2026, als für den Rack-Patch eigene Module für Takt und Mischer geplant waren, obwohl `rung-divisions` und der Mixer schon da waren.

**Was eine Anwendung braucht, sind Daten, und die liegen bei der Anwendung.** Wege, Presets, Räume und gelernte Bereiche stehen in einer Datei neben dem obersten Patch, etwa `wwww-performance\mix\mixer.json`. Ein Modul findet sie über `anwendung.js` aus `platz\max\`: Es geht vom eigenen Patcher bis zum obersten und nimmt dessen Ordner. Der Weg führt durch `bpatcher` und `mcs.poly~`, gemessen am 20.11.2026.

| Gehört in den Baustein | Gehört zur Anwendung |
|---|---|
| jede Funktion, die das Vorbild hat, und was sich daraus allgemein ergibt | welche davon ein Patch heute nutzt |
| Regler mit dem ganzen Bereich | Startwerte nach dem Laden, als Nachricht `regler <n> <wert>` |
| Code, Feld, Hover-Texte | Presets, Wege, Räume, Namen von Zielen |

**Ein Modul liegt in `max-bausteine`, nie im Ordner eines Projekts.** In einem Projekt liegen nur Patches und ihre Daten. Bevor ein neues Modul entsteht, wird geprüft, ob eine Familie hier die Funktion schon hat oder um sie wachsen kann.

## Wie ein Familienordner aussieht

| Datei oder Ordner | Inhalt | In git |
|---|---|---|
| `README.md` | Für wer weiterbaut: Stand, was geprüft ist, was gelöst und was offen ist, was in `eingaben\` liegt | ja |
| `ANLEITUNG.md` | Für wer spielt: erste Schritte, pro Regler was du hörst und was er am Modul ist, drei Rezepte. Keine Zahlen aus dem Code, dafür ein Link aufs Datenblatt. | ja |
| `max\` | die eigenen Patches, `.maxpat` und `.gendsp` | ja |
| `<modul>.hoerprobe.json` | Für jedes Modul (`*.modul.maxpat`): Zustände zum Hören, je mit Name, Block, Platz-Reglern nach Nummer und Bedienfeld (`zustand`). Was man dabei hört, steht in der README, Abschnitt „Hörprobe“. Die Form beider steht unten in „Wie der Hörtest eines Moduls aussieht“. Der Baustein [Hörprobe](hoerprobe/README.md) lädt sie in jede Anwendung, in der das Modul läuft. Seit dem 27.11.2026, erstes Beispiel `phasendistortion`. | ja |
| `eingaben\` | Handbuch, Forenexporte, fremde Patches, Testbilder | nein |

**Jeder Dateiname kommt im Suchpfad nur einmal vor.** Max sucht zuerst im Ordner des Patches, dann im Suchpfad, und nimmt bei zwei gleichen Namen still die erste Datei. Darum heißt eine Hörprobe `<modul>.hoerprobe.json` und nicht `hoerprobe.json`.

`eingaben\` steht in `.gitignore`: Handbücher sind fremdes Material, ein Forenexport enthält Nachrichten anderer Leute. Nach einem Klon ist der Ordner leer. Die README der Familie sagt deshalb, was fehlt und woher es kam.

**Eine Zahl oder ein Name steht nur im Code.** Jede andere Stelle zeigt darauf oder wird daraus erzeugt. Zwei Kopien laufen auseinander.

| Datei | Frage | Wer schreibt |
|---|---|---|
| Code: `.gendsp`, oder `.maxpat` mit Tooltips und `jit.gl.pix` | Was ist es? Name, Bereich, Voreinstellung, ein Satz als Kommentar oder Tooltip | von Hand |
| Datenblatt im Katalog, `Desktop\C\katalog\bausteine\` | dieselbe Antwort, sichtbar in Obsidian | nur `node katalog\datenblatt.mjs` |
| `ANLEITUNG.md` | Wie klingt es, wie spiele ich es? | von Hand, ohne Zahlen aus dem Code |

Die README verweist auf beide, statt etwas daraus zu wiederholen. **Ausnahme:** `takt` in `rung-divisions` ist ein Hilfstakt für den Testpatch und das Modul `rung_divisions`. Er hat kein Datenblatt, seine Zahlen stehen deshalb in der Anleitung.

**Was die Anleitung verspricht, ist in Max geprüft.** Bei A-196 stand „tiefer Tiefpass gibt Portamento“ aus der Doepfer-Beschreibung in der Tabelle. Gemessen rastete PC2 bei `cutoff 2` gar nicht mehr ein.

**Der Hook `.githooks\commit-msg` hält das ein.** Ein Commit mit geändertem `max\` oder `werkzeug\` einer Familie braucht ihre README oder Anleitung, sonst die Zeile `Doku: unveraendert, <Grund>`. Danach läuft `node Desktop\C\katalog\netz.mjs --familien <die Familien im Commit>`; eine halbfertige andere Familie sperrt so keinen Commit, seit dem 03.12.2026. Er prüft, ob die Doku mit geändert wurde, nicht ob sie stimmt. Nach einem Klon einmal einschalten: `git config core.hooksPath .githooks`.

## Layout prüfen

**`werkzeug\layout.py` prüft jeden Patch auf ein einheitliches Bild.** `python werkzeug\layout.py pruefen <datei.maxpat>` meldet Objekte, die sich überlappen, Kommentare, deren Text über ihren Kasten läuft, Schrift- und Symbolgrößen, die vom Maß abweichen, und `bpatcher`, die ihren Inhalt abschneiden. Seit dem 22.11.2026 auch: ein Bedienelement ohne kurzen Namen daneben (höchstens 6 Wörter), ein Testpatch, Modul oder Anwendungspatch ohne `[r diagnose]`, und Kabel über 600 px, die über `send`/`receive` gehören. `pruefen --alle` nimmt alle Patches hier und jede Anwendung in `zaehlen`, dazu jedes Bedienfeld gegen das Fenster `feld` im Platz. **Eine Anwendung** ist ein Patch, neben dem `<name>.presets.json` mit Einträgen `platzN::modul` liegt; `werkzeug\anwendungen.py` findet sie, ohne ein Projekt beim Namen zu kennen (Regel 17 im Vault), am 27.11.2026 `mix` und `rack` in `wwww-performance`. **`python werkzeug\layout.py namen`** meldet einen Dateinamen, der in max-bausteine zweimal vorkommt, und eine Datei in einem Max-Projekt in `zaehlen`, die wie ein Baustein heißt und ihn deshalb verdeckt. Der `pre-commit` ruft es bei jedem Commit auf. **Seit dem 27.11.2026 außerdem:** `pruefen` meldet `pfad`, einen festen Pfad wie `C:/Users/…` in einem Patch (Regel 17 im Vault), und `hoerprobe`, eine Anwendung ohne den Baustein `hoerprobe`. `python werkzeug\layout.py hoertest` listet die Module ohne Hörtest; der `pre-commit` bricht ab, wenn ein Commit ein neues `*.modul.maxpat` ohne Hörtest bringt, und warnt für die alten. Ausgenommen sind `durch`, `leer` und `tiefpass`, Hilfsmodule für den Test des Platzes. **Zwei Hook-Ordner:** `.githooks\` mit allem, für max-bausteine und `wwww-performance`; `.githooks-namen\` nur mit der Namensprüfung, für die anderen Max-Projekte (am 27.11.2026 eingeschaltet in `sa3-medium`, `sa3-sfx-matrix`, `idraw`, `sam3-osc`, `wwww`, `wwww-ausstellung`, `maxmsp-mcp`). Ein neues Repo bekommt ihn nicht von selbst: `git config core.hooksPath C:/Users/nolte/Desktop/zaehlen/max-bausteine/.githooks-namen`. `bild <datei> <png> --ansicht praesentation` zeichnet einen Patch und färbt, was nicht passt, rot. Das Maß steht nur dort, in `MASS`. Die Textbreite ist geschätzt, aus Schriftgröße und Zeichenzahl. **Seit dem 29.11.2026:** `pruefen --ohne kabel <datei>` nennt ein zu langes Kabel nur als Hinweis und bricht deswegen nicht ab, für jede Art und mehrmals. Das braucht ein Arbeiter von cupola, dessen lange Kabel erst der `pre-commit` mit `kabel.py` repariert.

**`python werkzeug\vertrag.py <vertrag.json>`** prüft die Patches eines Projekts gegen seinen Vertrag, seit dem 29.11.2026. Der `pre-commit` ruft es bei jedem Commit auf, wenn das Repo eine `vertrag.json` trägt, auch ohne `.maxpat` im Commit. Was es nicht sieht: Module, die ein Platz zur Laufzeit lädt, Abstraktionen in eigenen Dateien und `; name …` in Nachrichtenboxen.

**Stand am 22.11.2026, erster Lauf:** 2259 Befunde in 52 Dateien: 932 Schriftgrößen, 840 Symbolgrößen, 377 Überlappungen, 105 Texte zu groß für ihren Kasten, 5 abgeschnittene Bedienfelder. Das Fenster `feld` im Platz ist 320 × 110 groß; Analyse, Hüllkurve, Mixer, Raum und Takt brauchen mehr, die Hüllkurve 321 × 310. Neu geordnet wird in Stufen, mit einem Bild vorweg; erst danach lässt der Hook einen Patch nur mit null Befunden durch. Der Plan steht in `C\handoffs\2026-11-20-wwww-performance-aufbau.md`.

**Ordnen mit `werkzeug\ordnen.py` und `ordnen_anwendung.py`.** `ordnen_anwendung.py` ordnet jede Anwendung: alle Plätze in einer Reihe, rechts daneben der Baustein `hoerprobe` und jede `wahl`. Liegt neben dem Patch eine `<name>.ordnung.json`, ordnet es nach ihr: Titel der Plätze, Reihen in Bau- und Spielansicht, feste Bedienfelder, was rechts und unter einem Platz steht. Seit dem 27.11.2026 hat der Mix-Patch so eine Datei; vorher stand sein Rezept im Werkzeug. Geprüft an einer Kopie: Die Spielansicht ist mit dem alten Rezept Byte für Byte gleich, und ein ganzer Lauf setzt jedes Objekt an dieselbe Stelle. Das erste setzt Platz, jedes Bedienfeld und den Modulations-Mixer nach dem Maß: 4 × 4 Platz-Regler mit Namen, das Bedienfeld nur mit dem, was kein Platz-Regler ist, die Bauansicht auseinandergezogen, bis nichts überlappt. Das zweite ordnet einen Patch, der Plätze benutzt: Bauansicht in Reihen, Titel in einer Zeile mit dem ganzen Satz als Hover-Text, und eine Spielansicht (Präsentation) nur mit dem, was man spielt. Ein neues Bedienfeld bekommt dort eine Beschreibung. Stand am 22.11.2026: Platz, alle Bedienfelder, Modulations-Mixer, Mix- und Rack-Patch ohne Befund. Offen, Stufe 3b: Twins, Testpatches, die inneren Modul-Patches.

**Lange Kabel ersetzt `werkzeug\kabel.py`** durch `send`/`receive`: `python werkzeug\kabel.py <datei.maxpat>`, mit `--probe` nur die Liste. Das `[s]` steht unter dem Ausgang, das `[r]` über dem Eingang, an der nächsten freien Stelle. Ein Signal geht über `send~`, ein Bündel über `mc.send~` mit der Kanalzahl aus `mc.pack~`, `mcs.matrix~` oder dem Kommentar „<n> Signale“ eines Ein- oder Ausgangs; fehlt sie, bleibt das Kabel. Im Modul, Bedienfeld, Platz und Modulations-Mixer beginnt der Name mit `#0`, sonst mit dem Patchnamen. **Stand am 23.11.2026, Stufe 3b-1:** 222 Kabel ersetzt in Platz, Bedienfeldern, Modulations-Mixer, fünf Modulen, Mix- und Rack-Patch und `rung_divisions_test`; der Diagnose-Block steckt in allen Modulen und Testpatches außer `a196_test`, Twins, `tiefe` und `vektorfiguren`. `pruefen --alle`: 4497 Befunde in 32 Dateien, davon 337 Kabel, alle in Twins, Preset-Editor, `tiefe` und `vektorfiguren`. Nach einem Neustart von Max gemessen: `send~`, `mc.send~` mit 8 und 16 Kanälen und die Diagnose von Mixer, Analyse, Merkmale und Phase Distortion tragen, siehe `wwww-performance\mix\README.md`. `leer.modul` und `durch.modul` haben `[r diagnose]`, aber ihr Tor bleibt leer: Sie stehen in jeder unbenutzten Hälfte eines Platzes, und jede Nachricht stünde sonst doppelt in der Konsole. Neu geordnet am 23.11.2026, nach Bildern, die der Nutzer gesehen hat: `rung_divisions_test` (Regler und Name rücken als Paar, 8 px dazwischen), `mixer.modul` (`route 1 2 3 4 5 6 7 8` so breit wie die acht Spalten, die Kabel laufen senkrecht), `merkmale.modul` und `tiefpass.modul`, alle ohne Befund. `pruefen --alle`: 4305 Befunde in 28 Dateien. **Twins seit dem 23.11.2026 nach dem Maß** (Stufe 3b-2): `digital-twins\werkzeug\gen_patches.py` erzeugt alle Ansichten ohne Befund, Looper und Federn im eigenen Fenster; `spreizen(p, namen_mitnehmen=True)` in `ordnen.py` hält jeden Namen an seinem Bedienelement. `pruefen --alle`: 359 Befunde in 20 Dateien. **Stufe 3b-3 am 23.11.2026:** `tiefe`, `vektorfiguren`, `a-196` und die Reste in Modulen und Testpatches geordnet, Namen an 21 Reglern, die Diagnose nach der neuen Regel. Seitdem meldet `pruefen --alle` **0 Befunde** in allen Patches hier und in `wwww-performance`. Offen außerhalb von `tiefe`, `vektorfiguren` und `a-196`: in `platz_test` und `huellkurve_test` Knöpfe in 24 statt 22 px, und ihr `bpatcher` schneidet den Platz ab.

## Was jeder Testpatch trägt

Die Liste gilt für jeden Patch hier und in jedem Projekt, das diese Bausteine nutzt; was nur ein Testpatch braucht, sagt die Zeile. „Hook“ heißt: Vor jedem Commit laufen `.githooks\pre-commit` (`kabel.py`, dann `layout.py` über die Patches im Commit; ein Befund bricht ab) und `.githooks\commit-msg` (Doku zum Code, `netz.mjs`). `netz.mjs` prüft nur Patches in `max-bausteine`. Ein anderes Projekt schaltet die Hooks ein mit `git config core.hooksPath C:/Users/nolte/Desktop/zaehlen/max-bausteine/.githooks`. Festgelegt am 23.11.2026.

| Was | Geprüft von | Warum |
|---|---|---|
| Kopfzeile mit Verweis auf `../ANLEITUNG.md` und `../README.md` | `netz.mjs` | Wer den Patch öffnet, findet die Erklärung. |
| Neben jedem Regler ein Kommentar mit höchstens sechs Wörtern | `layout.py`, Hook | Lesbar, ohne etwas anzuklicken |
| An jedem Regler das Attribut `hint` mit dem Satz aus der Anleitung | `netz.mjs` | Max zeigt ihn als Tooltip, wenn die Maus darüber steht. |
| Unten eine Kommentarbox „Erste Schritte“ mit denselben Schritten wie die Anleitung, in Kurzform | `netz.mjs` | Der erste hörbare Lauf ohne Dokument daneben |
| Ein Scripting-Name (`varname`) an jedem Objekt | `netz.mjs` | Ohne ihn erreicht der MCP-Server `maxmsp` das Objekt nicht. Bei A-196 musste der Test deshalb eine zweite Kette nachbauen. |
| Eine Diagnose, verteilt: **Der Testpatch** trägt nur den Schalter „Diagnose“ mit `[s diagnose]`. **Jeder Baustein** meldet sich selbst: `[r diagnose]` öffnet ein `[gate]` vor `[print <name>]`, gefüttert mit dem, was an seinem Eingang ankommt, dazu höchstens einmal pro Sekunde die wichtigsten Werte, etwa `pegel`. Ein Baustein ist jedes Modul (`*.modul.maxpat`) und jede Abstraktion (Punkt im Namen, etwa `tiefe.linien`, `twin.map`), kein Bedienfeld. Kommt am Eingang ein Bild an, hält `[route jit_matrix]` es zurück. `layout.py` prüft beides (`diagnose_art`). Festgelegt am 23.11.2026. | `layout.py`, Hook | Der Test liest den Zustand selbst aus der Konsole, statt den Nutzer zu fragen. Meldet sich der Baustein selbst, tut er es in jedem Patch, der ihn nutzt, und der Testpatch bleibt übersichtlich: Ein `prepend` hinter jedem Regler hätte im Figur-Editor 62 Objekte gekostet. Ohne Diagnose schweigt der Patch, und die Konsole bleibt lesbar. |
| Ein ganzer Satz zu jedem Ein- und Ausgang: in gen~ als Kommentar `// in1 Name: Satz`, in einem Jitter-Baustein als Tooltip `Bild (textur): Satz`. Dazu ein Satz hinter jedem `Param` (`Param f0(220); // Satz`). | `datenblatt.mjs` | `node katalog\datenblatt.mjs` im Vault macht daraus die Tabelle im Datenblatt und prüft die Anleitung gegen den Code. Fehlt ein Kommentar, meldet es ihn. |
| Das Maß: Schrift 12, Drehregler 40, Zahl, Menü und Knopf 22 hoch, Rasterzelle 24, mindestens 8 px zwischen zwei Objekten, nichts überlappt, jeder Text passt in seinen Kasten. Die Zahlen stehen nur in `MASS` in `werkzeug\layout.py`. | `layout.py`, Hook | Ein Patch sieht aus wie der andere. Was `layout.py bild` rot zeichnet, ist ein Fehler, keine Geschmacksfrage. |
| Kein Kabel länger als 600 px. Was weiter muss, geht über `send`/`receive`, ein Signal über `send~`, ein Bündel über `mc.send~`; in einem Baustein mit `#0` davor. | `kabel.py` ersetzt, `layout.py` prüft, Hook | Ein Kabel quer durch den Patch lässt sich nicht verfolgen. |
| Ein `bpatcher` zeigt seinen ganzen Inhalt, außer dem Ausschnitt, den `MASS` ausdrücklich erlaubt. | `layout.py`, Hook | Ein abgeschnittenes Bedienfeld versteckt Regler. |
| Kein Objekt schickt über einen `send`-Namen an sich selbst. | `layout.py`, Hook; `kabel.py` baut keine mehr | Am 23.11.2026 hatte `kabel.py` drei solche Schleifen gebaut, weil zwei Gruppen denselben Namen bekamen. Eine davon (`alle_senden` im Zufallsweg) ließ Max beim Laden des Mix-Patches dreimal abstürzen, eine andere schickte den Limiter auf OUT 4 an sich selbst zurück. |
| Kein fester Pfad wie `C:/Users/…`. Ein Bild oder eine Datei aus max-bausteine findet Max über den Suchpfad; eine Datei der Anwendung `anwendung.js` mit `datei <name>`. | `layout.py`, Hook | Auf dem Mac mini und nach einem Umzug läuft ein Patch mit festem Pfad ins Leere. Regel 17 im Vault. |
| Eine Anwendung trägt den Baustein `hoerprobe`. | `layout.py`, Hook; `hoerprobe.py` setzt ihn | Sonst fehlen dort die Hörproben ihrer Module. |
| Ein `tc.preset` bekommt die Antworten seines `pattrstorage`: ein Kabel vom Ausgang des Speichers, direkt oder über `substitute read readfile`. Und sein Attribut `pattrstorage` nennt den Speicher beim Namen, den er im Patcher hat. | `layout.py`, Hook | Ohne beides kennt das Feld die Liste der Presets nicht, und ein Klick tut nichts. Gefunden am 27.11.2026: die Antwort im Baustein `hoerprobe`, der Name im Rack-Patch (`sax` statt `rack`). |
| Trägt ein Projekt eine `vertrag.json`, halten seine Patches sie ein: Namen mit dem Präfix ihres Patches oder aus „gemeinsam“, `udpsend` und `udpreceive` nur mit Eintrag und Port, MIDI nur in dem Patch, der es darf. Das Format steht im Vault in `C\.claude\cupola\README.md`, „Vertrag“. | `vertrag.py`, Hook | Zwei Patches in getrennten Instanzen hängen nur über UDP und Kabel zusammen. Ändert jemand einen Port beim Aufräumen, bleibt der andere Patch sonst erst in der Probe stumm. |

## Wie der Hörtest eines Moduls aussieht

Jedes Modul trägt in seiner README einen Abschnitt `## Hörprobe` und daneben `<modul>.hoerprobe.json`. Vorbilder sind `phasendistortion\README.md` und `huellkurve\README.md`. Wie der Baustein die Hörproben lädt, abruft und misst, steht in [Hörprobe](hoerprobe/README.md), „Wie er prüft“.

**Der Abschnitt in der README, in dieser Reihenfolge:**

| Teil | Was darin steht |
|---|---|
| `### Zum Durchklicken` | eine Tabelle mit Nr., Hörprobe, Schalter, Was du hören solltest, Geprüft. Der Nutzer klickt zur Anregung durch; die Blöcke darunter sind für die Suche nach dem Grund, wenn ihm etwas auffällt. |
| `### A Vorbereitung` | Treiber, Audio, Hörweg und Pegel, in nummerierten Schritten. Der Hörweg ist eine Anwendung oder der Testton im Testpatch. Ein Steuermodul (Zufallsweg, Merkmale, Analyse, Mixer, Hüllkurve) hört man über ein Klangmodul oder einen Testton; die Vorbereitung nennt welches. |
| `### B`, `### C` … | ein Block pro Gruppe von Reglern: nummerierte Schritte, zu jedem Schritt, worauf du hörst |
| Presets | eine Tabelle mit Preset, Stand der Regler, Was du hören solltest, Geprüft. Hat das Modul keine eigenen, die Knöpfe seines Testpatches. |

**„Geprüft“ hält Datum und Messung,** etwa „28.11.2026, Pegel: Morph 0 bis 1 zwischen −22 und −25 dB“. Hat der Nutzer einen Block gehört, steht dort „vom Nutzer gehört am …“.

**Die `<modul>.hoerprobe.json`** hält pro Block einen Zustand: `name`, `block`, `was`, `regler` nach Nummer und `zustand`, das Bedienfeld. **`zustand` steht in jeder Hörprobe:** Nur ein Abruf mit Zustand senkt den Platz (`platz\README.md`, „Senke beim Preset und Gleiten“), ohne ihn kann es beim Abruf springen. Die Datei nennt einen `pruefton` für Eingang 0 des Platzes, damit jeder Lauf von `pruefen` denselben Ton hört; dazu, wo nötig, `messkanal`, `ausgang` und `vergleich`. Die Form aller Felder steht in [Hörprobe](hoerprobe/README.md), „Wie er prüft“. Stimmt der erste Lauf, wird er mit `hoerprobe_auswerten.py --als-referenz` zur `<modul>.hoerprobe-referenz.json`, ins Git.

**Wie ein Hörtest entsteht,** aus den Läufen für `phasendistortion` und `huellkurve`:

1. Lesen: diesen Abschnitt, den Code (`gen~`, Skripte, Bedienfeld und sein Zustand), die Anleitung, den Testpatch.
2. Den Hörweg wählen: eine Anwendung, oder der Testton im Testpatch; dann bekommt der Testpatch den Baustein `hoerprobe` (`werkzeug\hoerprobe.py <testpatch>`).
3. Zeiten und Werte aus der Umrechnung im Code rechnen, nicht schätzen.
4. README-Abschnitt und `<modul>.hoerprobe.json` schreiben, jede Hörprobe mit allen Platz-Reglern.
5. In Max prüfen, mit Audio am MOTU, wie in [hoerprobe\ANLEITUNG.md](hoerprobe/ANLEITUNG.md), „Prüfen“. Von Hand bleibt, was der Lauf nicht kann: ein Regler, der sich dreht (Morph-Sweep), und ein Weg vom Bedienfeld; dort die Nachricht im Feld auslösen, nicht nur das `gen~`. Das Ergebnis kommt unter „Geprüft“.
6. `python werkzeug\layout.py hoertest`, Commit.
7. Dem Nutzer die Tabelle zum Durchklicken nennen, als Anregung. Meldet er etwas Negatives, kommt es unter „Was offen ist“. Dann den Ausgang aufnehmen (`record~`, dann `write`) und messen, bevor eine Ursache feststeht.

## Fallen in Max

Gefunden in den Läufen für die Hörtests.

**Eine `function` meldet nur Mausänderungen.** Nach dem Setzen von Punkten `listdump` schicken.

**`textbutton` und `live.text` schicken im Modus „Button“ nur `bang`.** Für Drücken und Loslassen ein `ubutton`.

**Ein Ton als Auslöser geht zweimal pro Schwingung durch 0.** Eine Schwelle braucht einen geglätteten Spitzenwert.

## Was die gen~-Familien brauchen

Das Max-Paket **go** (*Generating Sound & Organizing Time*, Graham Wakefield und Gregory Taylor, Version 1.0.1) liegt in `Documents\Max 9\Packages\GeneratingSoundAndOrganizingTime\`. Es liefert die `go.*`-Bausteine für gen~, etwa `go.ramp.div` und `go.bit.rotate`. Die ZIP-Datei liegt im Vault unter `data\archive\go_book_package.zip`.

## Was offen ist

**Hier steht, was mehrere Familien betrifft oder eine neue bringt.** Was nur eine Familie betrifft, steht in deren README. Beginnt die Arbeit an einem Punkt in einer Familie, zieht er dorthin um und wird hier durchgestrichen, mit Datum und Ziel. Jeder Punkt hat eine feste Nummer; ein erledigter wird durchgestrichen, mit Datum und Commit, nicht gelöscht. Die Form folgt `zaehlen\wwww-performance\README.md`, „Was offen ist“.

**In welcher Reihenfolge die Punkte drankommen, steht in der Reihenfolge des Termins, der sie braucht,** heute `zaehlen\wwww-performance\REIHENFOLGE.md`, mit dem Weg: Session, cupola oder Probe. Ein Baustein hat keinen eigenen Termin und deshalb keine eigene Reihenfolge (`C\CLAUDE.md`, Regel 15). Bis zum 30.11.2026 lag die Datei hier.

Die Punkte P1 bis P6 sind mit dem Nutzer am 30.11.2026 ausgearbeitet, P7 und P8 am 03.12.2026. Was dort **entschieden** heißt, gilt; was **offen** oder **zu prüfen** heißt, ist es noch. Die Seite der Anwendung steht in `zaehlen\wwww-performance\README.md`, P15 bis P18.

| # | Was | Neue Familie oder betroffen |
|---|---|---|
| P1 | Eine Hülle für jede Anwendung, mit Wahl des Controllers | neu `anwendung`; `digital-twins`, `platz`, `hoerprobe`, `gleiten` |
| P2 | Ein zweiter Ausgang am Platz für Steuersignale | `platz`, jedes Modul, `werkzeug\` |
| ~~P3~~ | ~~Sidechain, mit Multiband-Kompressor auf der Diagonale~~ umgezogen nach `sidechain`, erledigt am 03.12.2026, `b638e0d`; der Druck über den zweiten Ausgang wartet dort auf P2 | ~~neu `sidechain`~~; `raum`, `modulation` |
| ~~P4~~ | ~~Ein gemeinsamer Kern für Mixer und Modulations-Mixer: Morph, Rotate, Radiate, Szenen~~ umgezogen nach `mixer` und `modulation`, erledigt am 03.12.2026, `0ae8cc5` | `mixer`, `modulation` |
| ~~P5~~ | ~~Ein Sequencer als Steuermodul~~ umgezogen nach `sequencer`, erledigt am 03.12.2026, `6240c16` | ~~`rung-divisions` oder `zufallsweg`, sonst neu~~ |
| ~~P6~~ | ~~Laguerre als Steuermodul~~ umgezogen nach `laguerre`, erledigt am 02.12.2026, `e30511c` | ~~neu~~ |
| ~~P7~~ | ~~Ein Signalnetz: Pegel und Anteile jedes Wegs, in einem eigenen Fenster~~ umgezogen nach `signalnetz`, gebaut am 03.12.2026, gemessen in Max, das Bild im Testpatch vom Nutzer als lesbar gesehen | ~~neu `signalnetz`~~; `mixer`, `platz` |
| ~~P8~~ | ~~Ein Oszilloskop, das eine Periode stehend zeigt, als Lupe des Signalnetzes~~ umgezogen nach `oszi`, erledigt am 03.12.2026, gemessen in Max | ~~neu `oszi`~~; `signalnetz`, `huellkurve` |

### P1 Eine Hülle für jede Anwendung, mit Wahl des Controllers

**Was der Nutzer will.** Mix- und Rack-Patch in `wwww-performance` haben dieselbe Form: die Zeilen 0 bis 5, Plätze, Mixer-Zeile, den Ausgang mit Limiter, `dac~`, Audio an/aus und Aufnahme, rechts `hoerprobe`, `wahl` und `gleiten`, dazu `<name>.ordnung.json`, `<name>.presets.json` und `vertrag.json`. Daraus soll eine Hülle werden, mit der jede neue Spec ihren Patch beginnt. Wächst ein Kind um etwas Allgemeines, wächst die Hülle mit. Zur Hülle gehört die Wahl des Controllers: derselbe Patch, dieselben Presets, auf Knopfdruck ein anderes Gerät (EC4, PC12, Lightpad, NMSVE).

**Entschieden: Abstraktionen für das Gleiche, Daten für das Verschiedene, ein Skript nur für die Geburt.**

- Was in jedem Kind gleich ist, wird eine Abstraktion in der neuen Familie `anwendung`, etwa `[anwendung.ausgang mix]`, `[anwendung.controller mix]`. Eine Verbesserung kommt beim nächsten Öffnen in jedes Kind, und nichts, was im Kind von Hand gebaut ist, wird überschrieben.
- In einer Abstraktion steht kein Name eines Kindes. Was im Mix-Patch `mix_` heißt, wird ein Argument.
- Was sich unterscheidet, bleibt Daten neben dem Patch: `ordnung.json`, die Plätze, die Presets.
- Ein Generator, der jedes Kind neu schreibt, ist verworfen: Er überschriebe, was in Max von Hand gebaut ist.
- Ein Skript `neu` kopiert eine Vorlage (die Zeilen 0 bis 5 mit allen Kästen) für eine neue Spec und legt leere `ordnung.json` und `presets.json` daneben. Es nennt kein Projekt beim Namen (Regel 17 im Vault).
- Wird in einem Kind etwas Allgemeines gebaut, zieht es in eine Abstraktion um. Ist es eine neue Abstraktion, bekommt jedes Kind einen Kasten dazu; das ist der eine Schritt, der nicht von selbst geht.

**Entschieden: der Weg dorthin.**

1. Eine Tabelle: jedes Teil aus Mix- und Rack-Patch, ob es in beiden steckt, mit Empfehlung.
2. Der Nutzer entscheidet pro Zeile: Hülle, Kind oder offen.
3. Aus den Zeilen „Hülle“ entstehen die Abstraktionen. Mix und Rack tauschen ihre Objekte gegen die Kästen und laufen danach wie vorher, geprüft mit `layout.py pruefen` und `vertrag.py`.
4. Dann `[anwendung.controller]` und die Regeln für Presets unten.
5. Dann Vorlage und `neu`.

**Entschieden: wie die Wahl des Controllers geht.**

- Jedes Gerät hat seinen eigenen Twin und seine eigene `<gerät>.ziele.csv` neben dem Patch. Alle zeigen auf dieselben Ziele `platzN::reglerK`. Beim Wechsel wird keine CSV umgeschrieben: `[anwendung.controller]` nimmt den einen Twin heraus und setzt den anderen ein.
- Der neue Twin folgt den Plätzen über seine Listener (README der Twins, „Projektliste“, „Ein Pfad bindet in beide Richtungen“). Ein Abfragen nach dem Abruf braucht es nicht.
- Für den PC12 bleibt `sync` an: Das Gerät fängt einen Wert selbst, aber nur, wenn es ihn kennt.

**Entschieden: In einer Anwendung mit Plätzen schreibt beim Abruf der Platz zuletzt.**

- Heute stehen die belegten Regler zweimal im Preset, als `platzN::reglerK` und in `ec4::werte`, und beim Abruf schreiben beide in einer Reihenfolge, die niemand festgelegt hat.
- Der `pattrstorage` legt die Reihenfolge mit `priority` fest: der Twin zuerst, der Platz danach. Beim Spielen kostet das nichts.
- Warum der Platz: Nur er macht ein Preset unabhängig vom Gerät. Gewönne der Twin, hinge der Klang davon ab, welches Gerät beim letzten Speichern steckte.
- Was bleibt, wie es ist: `werte` bleibt im Preset. Der Morph am EC4 (`recall ec4::werte a b x`) braucht es. Zufall und Makros ändern Regler direkt und berühren den Abruf nicht. Projekte ohne Plätze (pano, efau) haben `werte` als einzigen Speicher. Dort ändert sich nichts.
- Ein eigener Vorschlag vom 30.11.2026, `werte` ganz aus dem Preset zu nehmen, ist verworfen: Morph, Preset-Editor und „ein geänderter Bereich gilt auch für alte Presets“ hängen daran, und das Nachziehen nach dem Abruf leisten die Listener schon.
- Der Preis: In einer Anwendung mit Plätzen gilt „ein geänderter Bereich gilt auch für alte Presets“ nicht mehr. Ein Preset klingt dort so, wie es gespeichert wurde, auch nach einer Änderung in der CSV.

**Entschieden: Der Preset-Editor ändert in einer Anwendung mit Plätzen `platzN::reglerK` statt `<twin>::werte`.** Sonst überschriebe der Platz die Änderung beim Abruf. Der Editor liest Einträge schon über `getstoredvalue`.

**Offen:** Der Morph am EC4 blendet heute über `ec4::werte`. Ein Preset, das ohne den EC4 gespeichert wurde, hat kein `ec4::werte` und nimmt am Morph nicht teil. Lösung wäre, dass der Morph in einer Anwendung mit Plätzen zwischen den Werten der Plätze blendet. Vorher messen, was eine Blende pro Schritt kostet: rund 100 Werte statt 45.

**Offen:** Die Looper der Twins (`ec4::loop_1` …) sind Gesten auf einem Gerät, nicht Werte eines Platzes. Was mit ihnen beim Wechsel geschieht, ist nicht besprochen.

**Zu prüfen in Max, vor dem Bau:**

- Was der `pattrstorage` mit `ec4::werte` tut, wenn ein Preset ohne den EC4 neu gespeichert wird: verschwindet der Eintrag oder bleibt er liegen?
- Ob ein Abruf einen Eintrag ohne Gegenstück im Patch still übergeht.
- Ob `priority` auch für einen Eintrag in einem `bpatcher` greift.

### P2 Ein zweiter Ausgang am Platz für Steuersignale

**Entschieden am 30.11.2026, statt eines Wegs über `mc.send~`.** Heute hat ein Platz ein Bündel mit 8 Signalen hinein und eins heraus, dazu den dritten Eingang für Modulation. Ein reines Steuermodul wie `merkmale` nutzt den einen Ausgang ganz; ein Modul, das Klang macht, kann keine Steuersignale zeigen.

- Jeder Platz bekommt einen zweiten Ausgang mit 8 Signalen für Steuersignale. Beim Wechsel des Moduls blendet er über wie der Klang.
- Ein Modul darf einen zweiten Ausgang haben. Ohne ihn kommt dort 0 heraus; kein altes Modul muss angefasst werden.
- In jeder Anwendung bekommt jeder Platz den Ausgang dazu. Bestehende Kabel bleiben, weil er rechts dazukommt.
- `ordnen_anwendung.py` und `layout.py` stellen und prüfen das zweite `mc.unpack~` unter jedem Platz.
- Warum: Mehr Steuersignale im Ganzen. Phase Distortion kann ihre Hüllkurve zeigen, Raum die Position jeder Stimme, PM-Bank Tonhöhe und Lautstärke, Sidechain seinen Druck. Alles geht in den Modulations-Mixer und von dort auf jeden Platz. Mehr Steuersignale gibt es aber erst, wenn ein Modul seinen zweiten Ausgang füllt.
- Rechenleistung: 8 Signale mehr pro Platz, meist 0. Gemessen wird es trotzdem.
- Für `signalnetz` und `oszi` (P7, P8): Mit dem zweiten Ausgang bekommt jeder Platz-Knoten im Signalnetz eine zweite Reihe Buchsen, Klang oben, Steuersignale unten. Die Lupe hört dann am zweiten Ausgang. Bis dahin hört sie am ersten, wo die reinen Steuermodule ihre Signale schon heute haben. Einen Ausgang, der nur 0 führt, zeichnet das Signalnetz blass.

### P3 Sidechain, mit Multiband-Kompressor auf der Diagonale

**Was der Nutzer will.** Viele Stimmen in denselben Bändern werden Matsch. Ein Modul soll jeder ihren Platz geben, sehr allgemein und vielseitig einstellbar, und der Raum soll mitspielen.

**Entschieden:**

- **Eine neue Familie `sidechain`**, ein Modul im Platz. Es steht vor einem Mixer, in Zeile 3 einer Anwendung. Der Mixer selbst ändert sich dafür nicht.
- **Kein Messen vorweg.** Die Stimmen ändern sich zu sehr; das Modul wird stattdessen so allgemein, dass es sich einstellen lässt.
- **8 Signale hinein, 8 heraus, in derselben Reihenfolge.**
- **Ein Raster 8 × 8:** wie stark Kanal j auf Kanal i drückt. Es liegt als Daten bei der Anwendung, wie die Wege in `mixer.json`, und als Zustand im Preset.
- **Die Diagonale:** Ein Kanal kann sich selbst drücken. Damit ist das Modul auch ein Multiband-Kompressor, ohne Mehrarbeit.
- **Drei Bänder** mit zwei verschiebbaren Grenzen. Ein Kanal wird nur dort leiser, wo der drückende Kanal gerade Energie hat (dynamischer EQ).
- **Im `gen~`:** pro Kanal ein Hüllkurvenfolger und eine Teilung in drei Bänder.
- **Die Platz-Regler:** Anstieg, Abfall, Schwelle, Tiefe, zwei Bandgrenzen, drei Gewichte der Bänder, „Vorrang“.
- **„Vorrang“** füllt das Raster aus einer Reihenfolge: Jeder Kanal drückt alle unter ihm.
- **Ein Auslöser aus einem anderen Bündel** kommt über einen Namen, der als Daten bei der Anwendung steht, etwa `mix_in1`. So hört ein Sidechain vor dem einen Mixer eine Stimme, die im anderen liegt.
- **Der Druck**, 8 Signale von 0 bis 1, wie stark jeder Kanal gerade gedrückt wird, geht über den zweiten Ausgang des Platzes (P2). Von dort in den Modulations-Mixer und weiter auf jeden Platz, etwa den Raum auf „weiter weg“ oder einen Hall auf „mehr“. Das Modul weiß nichts vom Raum.
- **Fertig ist es** mit allem aus `CLAUDE.md` dieses Repos: Anleitung, Hover-Texte, README, Datenblatt, Hörprobe.

**Zu beachten, keine Grenze des Baus:** Eine Stimme, die über ein Gerät zurückkommt, kann eine Schleife bilden. Das Saxophon geht ins Rack; drückt das Rack auf IN 7 das Saxophon, pumpt es. Eine solche Einstellung meidet man.

**Korrigiert am 30.11.2026:** Ein Signal hinter dem Mixer ist keine Grenze. Der Hall ist der Platz „Fahne“ vor dem Mixer, und was zurückkommt, kommt wie jeder Eingang herein.

**Vor dem Bau prüfen:** ob eine Familie darum wachsen kann (Abschnitt „Was ein Baustein sein soll“); `huellkurve` kann folgen.

### P4 Ein gemeinsamer Kern für Mixer und Modulations-Mixer

**Was der Nutzer will.** Den Mixer verbessern, nach drei Vorbildern, deren Handbücher in `Desktop\E in C importieren\OEß Äther O Niere\Neuer Ordner (2)\repros\` liegen: `jumbler-manual.pdf` (Make Noise Jumbler: Rotate, Radiate), `morph-4-user-manual.pdf` (Joranalogue Morph 4) und `manual-wmd-sequential-matrix-switch.pdf` (WMD Sequential Switch Matrix). Auch für Merkmale und Panner bedenken.

**Entschieden: ein Kern in `gen~` für `mixer` und den Modulations-Mixer in `modulation`.**

- Er ersetzt `matrix~`, das jeden Weg als Nachricht bekommt. Mit Modulation alle 20 ms wären das 64 Nachrichten, 3200 pro Sekunde; im `gen~` sind es 64 Multiplikationen pro Sample, und jeder Regler lässt sich ohne Stufen modulieren.
- Die Fenster rechnet der Kern nur neu, wenn sich ein Regler ändert.
- Der Preis: Der laufende Mixer bekommt einen neuen Kern. Danach dieselbe Messung wie am 20.11.2026: `sig~ 0.5` in Zeile 2 des Mixers Eingänge, Platz-Regler 2 auf 0,794, 0,5006 auf OUT 1 bis 3.

**Entschieden: eine Fensterfunktion, zweimal genutzt.** Die Funktion bekommt Abstand und Breite: Lautstärke = 1 − Abstand ÷ Breite, nie unter 0, ein Dreieck.

| Einsatz | Achse | Lage | Breite | Entscheidet |
|---|---|---|---|---|
| Morph (Morph 4) | über die Zeilen, die Eingänge | Morph | pro Zeile eigene Position und Breite, als Daten im Feld | welche Stimme klingt; außerhalb des Fensters ist sie still |
| Rotate und Radiate (Jumbler) | über die Spalten, die Ausgänge | Rotate | Radiate, für alle gleich | wohin jede Stimme geht; sie bleibt hörbar, nur woanders |

- Pro Weg: Lautstärke der Zeile aus Morph × Lautstärke der Spalte aus Rotate und Radiate × Wert im Raster.
- Auf einen einzelnen Ausgang geschaut, sind beide gleich: Rotate wandert wie der Scanner des Morph 4 über die Stimmen, Radiate ist die Breite. Am ganzen Raster unterscheiden sie sich, deshalb beide.
- **Der Rand ist einstellbar:** „aus“ wie beim Jumbler, wo an den Enden von Rotate alles still ist, oder „ringsum“, dann wandert eine Stimme von OUT 8 auf OUT 1.

**Entschieden: Szenen nach der Sequential Switch Matrix.** Bis zu 16 Raster als Szenen in `mixer.json`. Ein Regler wählt die Szene; ein Zwischenwert blendet zwischen zwei Szenen. Das WMD schaltet hart, das Blenden ist eine Erweiterung. Ein zweiter Regler setzt die Länge, die Obergrenze wie „Top“ am WMD.

**Entschieden: die Platz-Regler des Mixers.** 1 bis 8 bleiben die Pegel der Zeilen. 9 Rotate, 10 Radiate, 11 Morph, 12 Tiefe des Morph (0 heißt aus), 13 Szene, 14 Länge. 15 und 16 bleiben frei.

**Entschieden: Merkmale und Raum.** Merkmale bleibt, wie es ist; welches Merkmal wohin geht, entscheidet der Modulations-Mixer, und der hat den Kern. Raum bekommt nichts davon: Rotate entspricht seiner geplanten Bahn „Kreis“ für alle Stimmen zugleich, Radiate seiner „Weite“, beide geplant in `zaehlen\wwww-performance\mix\README.md`, P27. Dort wird verwiesen, nicht kopiert.

~~**Offen:** Die Handbücher gehören nach `mixer\eingaben\`.~~ Erledigt am 03.12.2026, `0ae8cc5`; die README des Mixers nennt sie.

### P5 Ein Sequencer als Steuermodul

**Entschieden:** Der Sequencer gehört nicht in den Mixer. Ein Steuermodul geht bei jedem Puls einen Schritt weiter, vor, zurück oder zufällig, mit einer Länge, und gibt die Nummer als Signal aus.

- Über den Modulations-Mixer fährt es den Regler „Szene“ des Mixers (P4).
- Dasselbe Modul schaltet Presets einer Anwendung weiter, für `wwww-performance` P16.
- Den Puls gibt, wer will: `rung_divisions`, die Hüllkurve, eine Taste, der Puls von Laguerre (P6).

**Vor dem Bau prüfen:** ob `rung-divisions` oder `zufallsweg` darum wachsen kann, statt einer neuen Familie.

### P6 Laguerre als Steuermodul

**Entschieden: eine neue Familie, ein `gen~`.** Vorlage ist `C\katalog\patches\laguerre.md`. Im Rack braucht der Patch vier Disting-Algorithmen zugleich (Verhältnis, Subtraktion, Logarithmus, Quadrat), ein Disting rechnet nur einen; im `gen~` ist das kein Problem. `modulation` mischt nur, `zufallsweg` geht zufällig, keine Familie rechnet Geometrie.

- Ein Oszillator gibt die Quadratur I und J. Ein Regler stellt die Phase zwischen beiden: 90° ist ein Kreis, sonst eine Ellipse.
- Zwei Richtungen u und u′ kommen als Regler oder über Modulation.
- Daraus das Doppelverhältnis DV(u, u′, I, J) und sein Logarithmus. Läuft u an I oder J vorbei, springt er gegen unendlich: die Singularitäten. Ein Regler begrenzt sie weich.

| Ausgang | Signal |
|---|---|
| 1 | ω, der Winkel aus der Laguerre-Formel |
| 2 | der Logarithmus des Doppelverhältnisses, weich begrenzt |
| 3, 4 | I und J |
| 5 | Energie I² + J² |
| 6 | Momentanfrequenz |
| 7 | Spirale: ω mal eine abfallende Kurve, neu ausgelöst an jeder Singularität |
| 8 | ein Puls an jeder Singularität |

- Im Mix-Patch gehen die Ausgänge in den Modulations-Mixer, im Rack-Patch über den Mixer auf das ES-8, zum PM-Eingang des Generate 3 und zum Phaser A-101-3.
- `gen~` rechnet mit Audiorate; die Signale taugen auch als Klang.
- Der Puls an Ausgang 8 kann den Sequencer (P5) weiterschalten: Dann bestimmt die Geometrie, wann Degradation in Synthese kippt (`wwww-performance` P16).

### P7 Ein Signalnetz: Pegel und Anteile jedes Wegs

**Entschieden am 03.12.2026 mit dem Nutzer.** Ein Werkzeug wie `pegel`: Es hört nur mit und ändert keinen Signalweg. Ein eigener Patch in einem eigenen Fenster, neben den Patches der Anwendung. Es zeigt, wo Signal fließt, wie laut, und aus welchen Quellen sich ein Pegel zusammensetzt. Damit lassen sich einzelne Signalwege lernen.

| Knoten | Pegel |
|---|---|
| Buchsen am Rechner: jedes Audio-Interface mit seinen Ein- und Ausgängen | gemessen |
| Plätze der Anwendung, jeder Kanal ihres Ausgangs | gemessen |
| Geräte außerhalb von Max, etwa im Rack | nicht gemessen, nur der Weg nach den gesteckten Kabeln |

- **Kabel außerhalb von Max** kommen aus dem Abschnitt „## Kabel“ einer Aufbau-Notiz im Katalog, `Desktop\C\katalog\aufbau\<aufbau>.md`, in der Form `Gerät: Buchse -> Gerät: Buchse | art`. Aus derselben Liste zeichnet `katalog\patch-canvas.mjs` das Canvas; gelesen wird die Liste, nicht das Canvas. Welche Notiz, steht als Daten bei der Anwendung. Ein `filewatch` lädt neu, sobald die Datei gespeichert wird.
- **Wege in Max** kommen aus der `mixer.json` der Anwendung und den aktuellen Rastern der Mixer (`zustand`).
- **Anteile:** Pro Ausgang eines Mixers wird jede Zeile einzeln gemessen und mit ihrer Verstärkung multipliziert. Der Anteil ist ihre Leistung an der Summe. Genau bei unabhängigen Quellen, eine Näherung, wenn zwei Zeilen dasselbe Signal tragen, etwa eine Stimme und ihr Hall. Ein Klick auf einen Ausgang zeigt die Anteile als Balken.
- **Leuchten:** Ein Kabel leuchtet so hell, wie Pegel darauf liegt. Ein Gerät ohne Messung leuchtet, wenn ein Kabel in es hinein leuchtet. So zeigt sich ein Weg durchs Rack von selbst, ohne Liste.
- **Zeichnen** mit `v8ui` und `mgraphics`, 15 Bilder pro Sekunde. Kein `jweb`, also kein Browser in Max.
- **Mehrere Max-Instanzen:** Das Fenster läuft in einer. Jede andere Instanz der Anwendung schickt ihre Pegel per UDP als Liste, 15-mal pro Sekunde. Port und Form stehen im Vertrag der Anwendung.
- **Die Lupe:** Ein Klick auf einen Knoten mit Steuersignal öffnet `oszi` (P8) für genau diesen Knoten, im selben Fenster.
- **Signalweg-Presets gehören der Anwendung,** nicht dem Baustein: ein eigener Speicher, der wie der Speicher des ganzen Patches alles stellt, sodass nur ein Weg klingt. Das Signalnetz zeigt den Weg, weil es zeigt, was Pegel trägt. Für `wwww-performance` steht das in P18 dort.

**Vor dem Bau prüfen:** ob `pegel` die Messung hergibt, statt eine zweite daneben zu stellen. `pegel` misst die Spitze mit `peakamp~`, für die Anteile braucht es die Leistung.

### P8 Ein Oszilloskop, das stillsteht

**Entschieden am 03.12.2026 mit dem Nutzer.** `scope~` läuft durch; für Steuersignale soll die Form einer Periode zu bewerten sein. Ein Werkzeug, für sich als `bpatcher` und als Lupe im Signalnetz (P7).

- **Eine Periode, stehend:** ein `gen~` mit Trigger. Steigt die Referenz über eine Schwelle, beginnt die Aufnahme; die nächste Überschreitung beendet sie. Die Periode wird auf 512 Punkte gebracht, gleich ob 1 ms oder 30 s lang, und ersetzt das Bild erst, wenn sie fertig ist. Bei gleicher Form bleibt das Bild ruhig.
- **Phasenversatz:** Alle acht Kanäle hängen am selben Trigger. Die Referenz ist wählbar: der Kanal selbst, ein anderer Kanal oder ein Puls, etwa der Puls der Hüllkurve. So zeigt die Ansicht `alle`, um wie viel ein Kanal später steigt.
- **Ansicht:** Reiter `1` bis `8` für einen Kanal groß, `alle` übereinander auf einer Zeitachse. Dazu **Halten** und **Einzelschuss** für Kurven ohne Periode, etwa eine Hüllkurve, die folgt.
- **Eingang:** ein Bündel mit 8 Kanälen, also ein Platz-Ausgang. Bis P2 gebaut ist, der erste Ausgang; dort liegen die Signale der reinen Steuermodule `huellkurve`, `merkmale`, `laguerre`, `sequencer` und `modulation`. Mit P2 der zweite.
- **Aus einer anderen Max-Instanz:** Dort nimmt die Instanz die Periode selbst auf und schickt sie fertig, 512 Zahlen pro Kanal, einmal pro Periode, über denselben UDP-Weg wie die Pegel. Die Wellenform geht nicht als Audio über das Netz.
- **Zeichnen** mit `v8ui` aus dem Buffer, wie im Signalnetz.
