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

**Die Werkzeuge in `werkzeug\` prüfen und ordnen jeden Patch, ihre Anleitung steht in [werkzeug/README.md](werkzeug/README.md).** `python werkzeug\layout.py pruefen <datei.maxpat>` meldet, was vom Maß abweicht, `pruefen --alle` nimmt alle Patches hier und jede Anwendung in `zaehlen`. `layout.py namen` findet doppelte Dateinamen, `layout.py hoertest` Module ohne Hörtest. Der `pre-commit` ruft alle drei auf.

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

**Hier steht, was mehrere Familien betrifft oder eine neue bringt.** Was nur eine Familie betrifft, steht in deren README. Beginnt die Arbeit an einem Punkt in einer Familie, zieht er dorthin um und wird hier durchgestrichen, mit Datum und Ziel. Jeder Punkt hat eine feste Nummer. Ein erledigter Punkt wird eine durchgestrichene Zeile: Nummer, Titel, Datum, Commit. Sein Text fällt weg, er steht im Commit. Gelöscht wird die Zeile nie, sonst findet ein Handoff seine Nummer nicht mehr. Zieht ein Punkt in einen spezifischeren Ordner um, nimmt er seinen Text mit. Die Form folgt `zaehlen\wwww-performance\README.md`, „Was offen ist“.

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
