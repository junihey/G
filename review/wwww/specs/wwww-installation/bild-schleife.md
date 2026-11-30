---
tags: [spec, wwww-installation, jitter, bild-schleife, kamera, beamer]
created: 2026-11-30
topic: 'Die Bild-Schleife von wwww -- Beamer, Wand, Kurokesu C3 und Jitter auf dem Mac mini: was das Bild zeigt, wie das Feedback rechnet, wie die Kamera Menschen erkennt und was vor dem Bau getestet wird'
verification: 'Im Gespraech am 2026-11-30 entwickelt. "Vom Nutzer" sind Entscheidungen aus diesem Gespraech und aus raw\20260810 info.md. Kette, Startwerte und Kamera-Regeln aus der Recherche zum Video-Feedback, seit 2026-11-30 in raw\, nicht nachgeprueft. Wandernde Schichten, zwei Schatten und der erste Test am Bildschirm am 2026-11-30 ergaenzt. Daten von C3 und ViewSonic aus den Handbuechern in katalog\dateien\geraete\. Objekte jit.vis.* aus den Referenzseiten des Pakets Vision in Documents\Max 9\Packages\Vision\docs\. Bild-Anteil, Schnitte als Messung, Speicherrechnung und Kollaps im Bild von Claude vorgeschlagen. Nichts gebaut, nichts gemessen, nichts gesehen.'
---

# Bild-Schleife — Beamer, Wand, Kamera und Jitter

Stand 2026-11-30. **Nichts davon ist gebaut.** Welche Variante es wird, entscheiden die Tests und die Technik, die du bekommst.

> [!abstract] Die Kamera filmt, was der Beamer zeigt, und Jitter gibt es verwandelt zurück
> Jeder Umlauf mischt das Kamerabild in das nächste Beamerbild. Knapp über der Verstärkung 1 entstehen Muster, darunter erlischt das Bild. Max weiß, was es projiziert. Was die Kamera darüber hinaus sieht, ist der Raum: Menschen, Schatten, Licht. Jedes schwarze Bild eines Schnitts misst den Raum neu.
>
> ```mermaid
> flowchart TD
>   S["Schichten:<br/>Fotos, Formen, Shade,<br/>Tiefe, Pixelation"] --> M[Mischung]
>   SP["Speicher:<br/>das letzte Bild"] --> M
>   M --> MAP["Mapping<br/>auf die Fläche"]
>   MAP --> B[Beamer]
>   B -->|Licht| W((Wand<br/>und Menschen))
>   W --> K[Kurokesu C3]
>   K --> E["Entzerrung,<br/>Raumlicht ab"]
>   E --> M
>   E --> BA["Bild-Anteil:<br/>Kamera minus<br/>gesendetes Bild"]
>   BA --> SCH[Schnitte, Klang]
> ```

^blick

**Was hier steht:** die Varianten des Aufbaus, die Schichten des Bilds, wie das Feedback rechnet, wie Kamera und Beamer eingestellt werden, wie die Kamera Menschen erkennt, und was vor dem Bau getestet wird.

**Was hier nicht steht:** wer mit wem spricht und welche Steuerströme zwischen Handy, Klang und Bild laufen. Das steht in `kommunikation.md`, „Alle Steuerströme“. Wie die Schnitte klingen, steht in `schnitte.md`. Der Granit-Atlas als Wanderung steht in `granit-projektion.md`.

**Verwandt:** `kommunikation.md` (die drei Schleifen, die Steuerströme), `schnitte.md` (Schnitte in Klang und Bild), `granit-projektion.md` (die Fotos des Atlas als Übergänge), `raum.md` (die drei Bild-Prototypen, die Aktivierung), `aufbau.json` (Beamer V1, Kamera V2, Fläche V3, Bildschirm V4), `specs\wwww-threejs\steuerung.md` („Der Zwilling auf V4“), `specs\wwww-main\kette-entwurf.md` (die Historie am Rand).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| `raw\20260810 info.md`, deine erste Notiz | Feedback digital und analog mit der C3, Presets nach Themen, eine 3D-Fläche mit `jit.geom`, Mapping mit Voronoi, die Layer Voronoi · Konzept · Feedback, die Konzepte Shade und Pixelation |
| `raw\20261021 video-feedback recherche.md`, die Recherche zum Video-Feedback | das Modell der Schleife, die Kette, die Startwerte, Automatiken aus, Belichtung zum Takt des Beamers, Blink-Test, Homografie, photometrische Kalibrierung, Moiré; dazu Kaleidoskop, Keys, Turing-Muster, Verzerrung und Pixelraster-Fraktale als Möglichkeiten |
| `zaehlen\virilio-kamera` | ein laufender Jitter-Patch mit der C3: alles in einem `jit.gl.pix`, das Nachbild als Textur, die ins nächste Bild zurückläuft, `float16` statt 8 Bit, die Sperre gegen die virtuelle Kamera von OBS |
| `zaehlen\max-bausteine\tiefe` | `tiefe.linien`, `.licht`, `.nebel`, `.unschaerfe` auf Foto und Depth Map |
| `zaehlen\max-bausteine\vektorfiguren` | Flächen, Linien und Punkte von Hand über ein Foto gelegt, mit Überblendung zwischen zwei Ständen |
| `raw\jitter\jit.geom aus videoplane\`, vor allem `jit.geom.crop5.maxhelp` | ein Foto wird zu einem Körper, den man zuschneiden und drehen kann; siehe „Die Schichten des Bilds“ |
| Paket Vision in Max 9 | `jit.vis.body`, `jit.vis.bgsubtract`, `jit.vis.segment` |
| `zaehlen\sam3-osc` | Masken per Textprompt, nur offline |

**Was die Vorlagen falsch machten und die Bild-Schleife nicht:**

- Die Recherche empfiehlt, möglichst dunkel zu arbeiten. wwww hat keinen dunklen Raum (`raum.md`). Das Raumlicht wird deshalb gemessen und abgezogen, nicht vermieden.
- Die Recherche zieht für Interaktion zwei aufeinanderfolgende Kamerabilder voneinander ab. In einer Feedback-Schleife bewegt sich das Bild aber von selbst, der Unterschied wäre immer groß. Hier zählt der Bild-Anteil: das Kamerabild minus das Bild, das Max gesendet hat.
- `virilio-kamera` führt das Nachbild nur digital zurück, die Kamera sieht dort keinen Beamer. Hier laufen beide Schleifen zugleich: die digitale im Speicher und die optische durch den Raum.
- `schnitte.md` zählte die Pausen in Bildern bei 60 Bildern pro Sekunde. Die Bildrate ist nicht gemessen. Die Pausen stehen deshalb in Millisekunden.

---

## Vom Nutzer

| Was | Seit |
|---|---|
| Die Kurokesu C3 filmt das Bild des Beamers, wer dazwischen durchläuft, greift ein. | 2026-09-27 |
| Die Kamera startet den Klang, wenn jemand da ist. | 2026-11-02 |
| Die Variante entscheiden die Tests und die Technik, die du bekommst. Filmt die Kamera Beamer und Bildschirm zugleich, braucht der three.js-Zwilling einen zweiten Bildschirm. | 2026-11-30 |
| Die Schichten aus Fotos, Formen, Shade, Tiefe und Pixelation passen, sie werden weiter getestet. | 2026-11-30 |
| SAM 3 läuft nur offline, als Vorbereitung am PC, nie live. Es ist ein Zusatz, nicht Teil der ersten Fassung. | 2026-11-30 |
| Die Menschen werden erkannt, und die Bilder werden trotzdem voneinander abgezogen, weil auch Menschen im Feedback weiterlaufen. Die Masken von `jit.vis.bgsubtract` werden zu Schatten. | 2026-11-30 |
| Automatiken der Kamera aus, beide Stufen gegen das Tageslicht, Prüfung auf Flackern, sobald der Beamer da ist. | 2026-11-30 |
| Jedes schwarze Bild eines Schnitts ist eine Messung des Raums. | 2026-11-30 |
| Die mittleren Schichten wandern bei jedem Fang vom Raummikrofon. | 2026-11-30 |
| Der Kollaps bekommt im Bild nur Fangen und Halten. Halten ist ein Standbild, in das die Kamera im Takt des Atemzugs kurz hineinfängt, wenn jemand da ist. Ein digitaler Schatten bleibt zurück, getrennt vom physischen. | 2026-11-30 |

---

## Was eine Feedback-Schleife ist

Die Kamera filmt die Wand. Jitter verändert das Kamerabild ein wenig und schickt es an den Beamer. Der Beamer wirft es an die Wand, und die Kamera filmt es wieder. Jeder Umlauf wiederholt dieselbe Veränderung.

**Die Verstärkung entscheidet alles.** Sie ist das Produkt aus Helligkeit des Beamers, Reflexion der Wand, Blende und Belichtung der Kamera und dem Regler in Jitter.

| Verstärkung | Was passiert |
|---|---|
| unter 1 | Jedes Bild ist etwas dunkler als das vorige. Das Bild erlischt. |
| knapp über 1 | Kleine Unterschiede wachsen, bis eine Grenze sie stoppt. Hier entstehen Streifen, Spiralen, Flecken und Tunnel. |
| weit über 1 | Alles läuft in Weiß und bleibt dort kleben. |

**Es gibt zwei Gedächtnisse.** Das eine ist die Wand: Das letzte Bild steht dort noch, wenn die Kamera filmt. Das andere ist der Speicher in Jitter, ein `jit.gl.slab`, der das letzte Bild beimischt. Ihre Wirkung multipliziert sich.

**Ein Beispiel:** Jitter zoomt jedes Bild um 2 % heran und dreht es um 1°. Eine Hand im Licht wird dann zu einer Spirale, die nach außen wandert. Beim Zoom unter 1 entsteht der Tunnel aus Bildern im Bild.

## Die Varianten des Aufbaus

Entschieden wird nach den Tests (`raum.md`, „Die Abgrenzung des Bilds“).

| Variante | Was die Kamera filmt | Was es braucht |
|---|---|---|
| **Beamer allein** | die Projektion auf eine Wand, einen Big Bag oder in eine Ecke | Beamer V1, Fläche V3 |
| **Bildschirm allein** | den Bildschirm, wie bisher für V4 vorgeschlagen | einen eigenen Bildschirm, denn V4 zeigt den Zwilling |
| **Beamer und Bildschirm** | der Beamer projiziert auch über den Bildschirm, die Kamera filmt beides | **einen zweiten Bildschirm für den three.js-Zwilling** |
| **Schaukasten** | die Milchfolie eines Tetraeders, von innen projiziert | Tetraeder, Folie |

**Bei Beamer und Bildschirm** laufen zwei Schleifen in einem Kamerabild. Der Bildschirm leuchtet selbst, die Wand wirft nur zurück. Beide sind verschieden hell, und eine feste Belichtung muss zu beiden passen. Ob das geht, zeigt der Test.

## Die Schichten des Bilds

Was der Beamer zeigt, entsteht aus Schichten. Die Reihenfolge folgt deiner Notiz vom 10.08. und deiner Beschreibung vom 30.11. **Alles wird getestet.**

| Schicht | Was sie tut | Womit |
|---|---|---|
| 1 · Material | Fotos aus der Veröffentlichung „Herz Wasserstoff“ (`raw\herz wasserstoff\`) liegen als Textur auf einer 3D-Fläche. | `jit.geom`, Vorlage `raw\jitter\jit.geom aus videoplane\jit.geom.crop5.maxhelp` |
| 2 · Formen | In den Fotos werden Flächen angelegt oder Formen gefunden. | `vektorfiguren` von Hand; Masken von SAM 3, offline vorab gerechnet |
| 3 · Effekt der Formen | Die Formen werden verändert oder wechseln in einen Vordergrund. | Jitter |
| 4 · **Shade** | Im Vordergrund sind die Formen unsichtbar. Nur eine Lichtquelle wirft ihren Schatten auf das Bild. Die Schatten der Menschen kommen dazu, aus den Masken von `jit.vis.bgsubtract`. | `jit.gl.light` mit Schatten, ungeprüft |
| 5 · Tiefe | Linien, Licht, Nebel und Unschärfe nach der Depth Map | `max-bausteine\tiefe` |
| 6 · **Pixelation** | Das Bild zerfällt in Blöcke. | `jit.gl.pix` |
| 7 · Feedback | Das zurückgeführte Kamerabild mischt sich dazu. | siehe „Wie das Feedback rechnet“ |
| 8 · Mapping | Das ganze Bild wird auf die unebene Fläche verteilt, etwa in eine Ecke, als Zellen wie bei Voronoi. | ein verformbares Gitter, eine Entzerrung pro Ebene |
| Rand | die Historie ☉ ☽, außerhalb des Kamerabilds | `kette-entwurf.md` |

**Das Mapping steht in deiner Notiz als Layer 1, hier als letzter Schritt.** Technisch kommt es zuletzt: Erst wenn das Bild fertig ist, wird es auf die Form der Fläche verteilt.

### Schicht 1: wie ein Foto zum Körper wird

`jit.geom.crop5.maxhelp` zeigt den Weg in fünf Schritten:

1. Das Foto liegt auf einer Fläche, `jit.gl.videoplane @matrixoutput 1`.
2. Die Fläche wird zu Geometrie, `jit.geom.togeom`.
3. Die Geometrie wird zugeschnitten, `jit.geom.crop`.
4. Sie wird skaliert und gedreht, `jit.geom.xform`.
5. Sie wird als Netz gezeichnet, `jit.geom.tomesh` → `jit.gl.mesh`. Ein `jit.gl.node @capture 1` fängt das Ergebnis als Textur.

Das Foto ist danach kein flaches Bild mehr, sondern ein Körper. Man kann ihn beschneiden, im Raum drehen und von einem Licht beleuchten lassen. Darauf baut Shade auf.

### Die Schichten dürfen wandern

Vorgeschlagen am 2026-11-30. **Material bleibt unten, Mapping bleibt oben.** Material trägt alles andere. Mapping verteilt das fertige Bild auf die Fläche. Die Schichten dazwischen dürfen die Reihenfolge tauschen.

**Ein Beispiel, Tiefe und Pixelation:**

| Reihenfolge | Was man sieht |
|---|---|
| erst Tiefe, dann Pixelation | Nebel und Licht werden mitverpixelt. Das ganze Bild zerfällt in Blöcke. |
| erst Pixelation, dann Tiefe | Die Blöcke stehen, Nebel und Unschärfe legen sich weich darüber. In der Ferne verschwimmen die Blöcke. |

**Am stärksten wirkt die Lage des Feedbacks.** Liegt es unter der Pixelation, laufen die Pixelblöcke durch die Schleife. Laut Recherche entstehen dann eigene Fraktale aus dem Pixelraster, etwa Sierpinski-Dreiecke.

**Getauscht wird bei jedem Fang vom Raummikrofon,** vom Nutzer am 2026-11-30. Ein harter Tausch ließe das Bild springen. Der Fang ist der Atemzug, der längste Schnitt mit 3,33 s Schwarz, und darin sieht man den Sprung nicht. Danach wächst das Bild in der neuen Ordnung aus dem Raum. Der Fang gehört dem ganzen Raum und kommt selten: Die Ordnung des Bilds wechselt, wenn Menschen laut werden. Welche Schichten dabei tauschen, ist offen.

**Die Formen in den Fotos findet nicht `jit.vis.segment`.** Das Objekt ist auf Menschen trainiert: Person, Haut, Haare, Kleidung. In Fotos einer Publikation findet es kaum etwas. Die Formen kommen deshalb aus `vektorfiguren` oder aus SAM 3.

**SAM 3 nur offline.** Die Fotos stehen vorher fest. SAM 3 rechnet ihre Masken einmal auf dem PC, und sie liegen danach als Dateien neben den Fotos. Auf dem Mac mini kostet das nichts. Live bräuchte SAM 3 gut 5 GB Grafikspeicher, und der Mac mini steht schon bei 13,5 bis 14,5 von 16 GB (`kommunikation.md`, „Was wo läuft“).

**Der Granit-Atlas** läuft laut `granit-projektion.md` ebenfalls in der Projektion. Ob er eine Schicht im Material ist oder die ganze Projektion, ist dort offen.

## Wie das Feedback rechnet

Die Kette nach der Recherche:

1. **Kamera** liefert ein Bild, `jit.grab`.
2. **Entzerrung:** Die Kamera sieht die Fläche schräg. Eine Homografie verzerrt ihr Bild so, dass es Pixel für Pixel auf dem Beamerbild liegt.
3. **Raumlicht ab:** Der Wert aus dem letzten schwarzen Bild wird abgezogen, siehe „Tageslicht“.
4. **Farbe, Filter, Geometrie:** Farbton drehen, Unschärfe, Zoom, Drehung, Verschiebung.
5. **Mischung mit dem Speicher:** ein Teil neues Kamerabild, ein Teil letztes Bild.
6. **Weicher Begrenzer:** `tanh` statt hartem Abschneiden, sonst bleibt Weiß kleben.
7. **Schichten dazu, Mapping, Beamer.**

In Jitter: `jit.grab` → `jit.gl.pix` → leeres `jit.gl.slab` als Speicher → Ausgabe. Texturen in `float16`. Mit 8 Bit bleibt laut `virilio-kamera` ein Rest, der nie verschwindet.

**Startwerte aus der Recherche,** einer nach dem anderen über die Grenze schieben:

| Regler | Startwert | Was er tut |
|---|---|---|
| Nachleuchten | 0,85–0,95 | wie lange ein altes Bild nachwirkt |
| Zoom | 1,01–1,03 | über 1 strömt das Bild nach außen, unter 1 entsteht ein Tunnel |
| Drehung | 0,5–3° pro Bild | Spiralen |
| Farbton | 1–3° pro Bild | Farben wandern |
| Unschärfe | 1–3 Pixel | weiche Flecken; zu viel macht alles grau |
| Verstärkung | knapp um 1 | Grenze zwischen Erlöschen und Muster |

### Weitere Mittel aus der Recherche

Nicht gewählt, als Möglichkeiten festgehalten. Die Recherche empfiehlt, sie nacheinander dazuzunehmen und immer nur einen Regler über die Grenze zu schieben.

| Mittel | Was es tut | Was man sieht |
|---|---|---|
| **Kaleidoskop** | Das Bild wird in N Segmente geteilt, jedes zweite gespiegelt. | Die Schleife erzwingt Symmetrie, es entstehen stabile, mandalaartige Muster. Vorschlag: als Grundzustand, mit jeder Aktion verschiebt sich die Spiegelachse, mit den Streifen der Schnitte vervielfacht sie sich. So zeigt das Bild, was `aufbau.json` als Grundbedingung nennt: Symmetrie, die bricht, bis alles wie im Kaleidoskop zersplittert. |
| **Turing-Muster** | Unschärfe und Schärfen zugleich im Rücklauf, als Differenz zweier Unschärfen | Flecken und Streifen wie auf einem Tierfell. Zu viel Unschärfe macht alles grau. |
| **Keys** | Nur helle oder nur bestimmte Farben laufen zurück. | Teile des Bilds leben weiter, der Rest erlischt. |
| **Verzerrung** | Jedes Pixel wird um ein Rauschen oder um das Bild selbst verschoben. | Flüssiges, marmorartiges Fließen |
| **Pixelraster-Fraktale** | Digitaler Zoom ohne Glätten, das Zentrum zwischen den Pixeln verschoben | Sierpinski-Dreiecke, Koch-Schneeflocken |
| **Bewegung zurückführen** | Nur was sich ändert, läuft zurück. | Das Bild blüht bei Interaktion auf und erlischt in Ruhe. |

**Alle Regler werden geglättet,** etwa mit `jit.slide`. Ein Sprung im Zoom oder in der Verstärkung wirft die Schleife in einen ganz anderen Zustand.

**Sicherheit:** Höchstens drei Lichtblitze pro Sekunde, nach der Regel 2.3.1 der WCAG. Ein zeitlicher Glättungsfilter sichert das ab.

## Was die Regler bewegt

Vom Nutzer am 2026-11-30: Alle vorgeschlagenen Steuerströme bleiben, keiner wird gestrichen. Die vollständige Liste mit Herkunft und Stand steht in `kommunikation.md`, „Alle Steuerströme“. Hier steht dieselbe Liste vom Regler aus gesehen, für den, der am Patch baut.

| Regler im Bild | Quelle | Stand |
|---|---|---|
| Stärke des Feedbacks, die Verstärkung | Raum-Anteil des Raummikrofons; vorher die rohe Lautheit | neu; V |
| Nachleuchten | Nachhallzeit des Teppichs | neu |
| Zoom | Doppeltap als kurzer Stoß; Lauschen setzt ihn auf 1 | neu |
| Drehung | zwei Finger drehen, summiert; Lauschen setzt sie auf 0 | neu |
| Farbton, der pro Bild wandert | Klangmerkmal Helligkeit der Handys, gemittelt | neu |
| Größe der Pixelation | Klangmerkmal Rauschen der Handys, gemittelt | neu |
| Fokus-Tiefe in `tiefe.unschaerfe` | Hörweite, gemittelt | neu |
| Richtung der Lichtquelle in Shade | Blickrichtung der Handys, gemittelt | neu |
| Zahl der Segmente im Kaleidoskop | belegte der 12 Punkte | neu |
| Keim, ein Ring | Wischen, das Echolot | neu |
| Keim, ein Lichtimpuls | Antwort von SA3 auf ein ☉ | neu |
| Schwarz, ganz oder ein Streifen | jede Aktion, nach der Leiter | V, Versuch |
| Reihenfolge der Schichten | Fang vom Raummikrofon | F |
| Standbild mit Fängen der Kamera | Kollaps, Halten | F |
| Punkte im Bild | Positionen der Handys | V |
| Historie am Rand | ☉ und ☽ | F |

**Zusammengefasst, nicht einzeln.** Werte von den Handys gehen als Mittel oder Summe über alle Handys ins Bild. Das Bild gehört dem ganzen Raum.

**Wenn zwei Quellen denselben Regler wollen,** gewinnt das Lauschen. Ein Beispiel: Jemand dreht mit zwei Fingern, ein anderer lauscht. Die Drehung geht trotzdem auf 0, denn Lauschen heißt: Der Raum soll still werden. Vorschlag von Claude.

**Einer nach dem anderen.** Die Recherche rät, immer nur einen Regler über die Grenze zu schieben. Eine Schleife nahe der Verstärkung 1 ist empfindlich: Bewegen zehn Quellen zugleich ihre Regler, wird sie chaotisch, und keine Ursache ist mehr erkennbar. Alle Ströme werden mit `jit.slide` geglättet. Vorschlag für die erste Fassung: Raum-Anteil, Nachhallzeit und der Keim aus dem Echolot. Die anderen kommen einzeln dazu, jeder mit einem eigenen Test.

## Kamera und Beamer einstellen

### Automatiken aus

**Warum:** Die Kamera regelt Belichtung, Verstärkung und Weißabgleich sonst selbst. In der Schleife ist das eine zweite, versteckte Regelung. Wird das Feedback heller, blendet die Kamera ab. Wird es dunkler, hellt sie auf. Die Schleife kippt dann nicht dort, wo du sie eingestellt hast, sondern pulsiert langsam.

**Was aus muss:**

| Gerät | Einstellung | Wert |
|---|---|---|
| C3 | Belichtung | manuell, siehe „Belichtung und Takt“ |
| C3 | Verstärkung (Gain) | 0 |
| C3 | Weißabgleich | manuell, auf die Farbtemperatur des Beamers |
| C3 | Schärfung, Backlight-Kompensation, HDR/WDR | aus |
| C3 | Gamma | neutral |
| C3 | Anti-Flicker | aus, wenn die Belichtung manuell ist |
| Beamer | dynamischer Kontrast, Auto-Iris | aus |
| Beamer | Bildmodus | Standard oder Kino, nicht „Dynamisch“ |

**Wie:** Die C3 speichert ihre letzten Einstellungen in der Kamera selbst. Du stellst sie einmal ein, egal an welchem Rechner. Am PC geht das über OBS: Videoaufnahmegerät, „Video konfigurieren“, dort Belichtung und Weißabgleich von „Auto“ auf „Manuell“. Auf dem Mac ginge es über eine UVC-App wie CameraController. Die ist nicht geprüft.

**Zu prüfen:** ob die Werte nach dem Abstecken bleiben, und ob sie am Mac gelten.

### Belichtung und Takt

**Was der Beamer tut:** Ein DLP-Beamer wie der ViewSonic LS740HD zeigt jedes Bild als schnelle Folge von Rot, Grün und Blau, mehrmals hintereinander. Das Auge mischt die Farben. Bei 60 Hz dauert ein Beamerbild 16,7 ms.

**Was die Kamera tut:** Die C3-462 belichtet Zeile für Zeile, jede etwas später als die vorige, mit **Rolling Shutter**. Jede Zeile sammelt Licht für die eingestellte Belichtungszeit.

**Die Regel:** Die Belichtungszeit umfasst genau ein ganzes Beamerbild oder ein Vielfaches davon. Dann sammelt jede Zeile alle Farben gleich oft, und es gibt keine Streifen.

| Belichtung | bei 60 Hz | Ergebnis |
|---|---|---|
| 2 ms | ein Bruchteil eines Beamerbilds | Streifen: jede Zeile erwischt eine andere Farbe |
| 25 ms | 1,5 Beamerbilder | Streifen: ein halbes Bild zählt doppelt |
| 16,7 ms oder 33,3 ms | genau 1 oder 2 Beamerbilder | keine Streifen |

- **Wird das Bild zu hell,** schließt du die Blende oder setzt einen Graufilter davor. Die Belichtungszeit bleibt.
- **Kamera und Beamer laufen mit derselben Bildrate.** Wandern Streifen langsam, laufen die beiden Takte minimal auseinander. Ein zeitlicher Glättungsfilter dämpft das.
- **Die Einheit der Kamera** ist 100 µs: 16,7 ms ist der Wert 167, 33,3 ms der Wert 333.
- **Lampen im Ausstellungsraum** flackern am 50-Hz-Netz mit 100 Hz, also alle 10 ms. 16,7 ms passt nicht dazu, die Lampen würden im Bild pulsieren. Läuft der Beamer mit 50 Hz und belichtet die Kamera 20 ms, passt beides. Der LS740HD nimmt 23 bis 120 Hz an.
- **Ohne Farbrad** gibt es das Problem nicht: ein LCD- oder 3-Chip-Beamer. Oder eine Kamera mit Global Shutter, die C3-234.

### Der Beamer

Im Katalog liegt der ViewSonic LS740HD: Laser, 1-Chip-DMD, also DLP, 1920 × 1080, HDMI 1.4, 23 bis 120 Hz, Projektionsverhältnis 1,13 bis 1,47 (100 Zoll aus 2,50 m). Mit V1 ist er noch nicht verbunden. Die Absprache mit Uwe Gönnert über einen Tageslicht-Beamer steht aus (`aufbau.json`).

### Entzerrung und Farbe einmessen

- **Homografie:** Jitter projiziert ein Schachbrett, die Kamera findet die Ecken, daraus entsteht die Abbildung Kamera → Beamer. Danach heißt Zoom 1 wirklich „unverändert“. Die Recherche nennt OpenCV `findHomography`. Die Rechnung läuft einmal vorab, Jitter wendet sie nur an.
- **Photometrische Kalibrierung:** Jitter projiziert Grautöne von 0 bis 255, die Kamera misst, wie hell sie jeden sieht. Daraus entsteht eine Tabelle, die beide Kurven ausgleicht. Erst dann ist Verstärkung 1 wirklich 1, und erst dann lässt sich das gesendete Bild mit dem Kamerabild vergleichen.
- **Moiré:** Pixel des Beamers und Pixel der Kamera überlagern sich zu Wellenmustern. Minimal unscharf stellen oder 0,5–1 Pixel Unschärfe vor der Rechnung.

## Tageslicht ausgleichen

wwww hat keinen dunklen Raum. Das hat zwei Folgen.

- **Es hilft:** Nach einem Schnitt braucht die Schleife einen Keim, aus dem sie wieder wächst (`schnitte.md`). Das Raumlicht ist dieser Keim, immer.
- **Es schadet:** Raumlicht hebt jedes Schwarz an. Das Feedback läuft eher in Grau. Fensterlicht ändert sich über den Tag, also auch der Punkt, an dem die Schleife kippt.

**Zwei Stufen:**

1. **Einmal von Hand, beim Aufbau:** Blende oder Graufilter so einstellen, dass die Schleife bei Verstärkung 1 in Jitter knapp unter der Selbsterregung bleibt. Dann ist der Regler in Jitter ein feiner Regler um 1 herum.
2. **Laufend in Jitter:** Jitter zieht das gemessene Raumlicht vom Kamerabild ab und passt die Verstärkung langsam nach, über Minuten, mit festen Grenzen. Das ist dieselbe Arbeit wie die Automatik der Kamera, aber langsam und von dir bestimmt.

### Jeder Schnitt ist eine Messung

Bei jedem Schnitt zeigt der Beamer Schwarz, der Speicher wird geleert, und die Kamera filmt weiter: das Zurücksetzen aus `schnitte.md`. Die Kamera sieht in diesem Moment die Wand ohne Projektion: nur Raumlicht und Menschen. Pausierte sie, wie früher beim Vergessen, gäbe es nichts zu messen. Daraus kommen zwei Werte:

- **das Raumlicht,** für die zweite Stufe oben;
- **das Bild des leeren Raums,** gegen das der Bild-Anteil rechnet.

Die Schleife eicht sich so bei jeder Aktion neu, ohne eigenes Einmessen. **Ein Beispiel:** Am Nachmittag scheint Sonne auf die Wand. Beim nächsten Tap ist das Bild für ein Beamerbild schwarz, und die Kamera misst: Die Wand ist heller als am Morgen. Jitter senkt die Verstärkung ein Stück, und das Feedback läuft nicht in Weiß.

**Wenn lange niemand handelt,** gibt es keine Schnitte und keine Messung. Dann setzt Jitter selbst ein schwarzes Bild, etwa einmal pro Minute. Ob das auffällt, zeigt der Test.

## Menschen erkennen

**Das Problem:** Die Kamera soll den Klang starten, wenn jemand da ist. Sie filmt aber das Feedback, und das bewegt sich von selbst. Würde jede Veränderung zählen, startete die Installation sich selbst. Das widerspricht `raum.md`: Nur Interaktion öffnet den Klang.

Der Teppich liegt teilweise zwischen Kamera und Fläche. Wer darauf steht oder durchläuft, ist im Bild.

### `jit.vis.body` — ist jemand da?

`jit.vis.body` aus dem Paket Vision sucht Menschen, keine Bewegung. Es meldet bis zu 6 Personen mit je 19 Gelenkpunkten. Für die Regel genügt: mehr als 0 Personen heißt, jemand ist da.

- `@engine apple` nutzt das Vision-Framework von macOS.
- Es muss nicht 60-mal pro Sekunde laufen. Für „jemand ist da“ reichen etwa 5 Durchgänge.
- **Ein Risiko:** Das Feedback wirft das Bild der Menschen wieder an die Wand. Dann sieht die Kamera dort projizierte Menschen. Dagegen hilft der Bild-Anteil.

### Der Bild-Anteil — was der Raum dazutut

**Das Gegenstück zum Raum-Anteil des Mikrofons.** Beim Mikrofon weiß Max, was auf die Genelecs geht, und zählt nur, was darüber hinaus zu hören ist. Beim Bild weiß Max, was es an den Beamer geschickt hat.

**Die Rechnung:** Kamerabild, entzerrt und ohne Raumlicht, minus das gesendete Bild. Was übrig bleibt, ist der Raum: Menschen, ihre Schatten, Licht.

**Ein Beispiel:** Max projiziert eine rote Spirale. Die Kamera sieht die rote Spirale und einen dunklen Umriss darin. Nach dem Abziehen bleibt nur der Umriss. Der Bild-Anteil steigt, wenn jemand durchläuft. Er steigt nicht, wenn die Spirale sich dreht. Auch Menschen, die als Abbild im Feedback weiterlaufen, fallen weg, denn sie sind Teil des gesendeten Bilds.

**Warum nicht zwei Kamerabilder nacheinander:** Das wäre ein Differenzbild. Es misst jede Veränderung, auch die des Feedbacks selbst, und wäre deshalb immer groß.

**Zwei Bedingungen:**

- Kamerabild und gesendetes Bild liegen deckungsgleich: Homografie und photometrische Kalibrierung.
- Verglichen wird mit dem richtigen gesendeten Bild. Braucht ein Umlauf 5 Bilder, vergleicht Max mit dem Bild von vor 5 Bildern. Deshalb hängt der Bild-Anteil am Blink-Test.

**Wofür der Bild-Anteil gebraucht wird:**

1. **Die Kamera-Aktion in `schnitte.md`:** Steigt der Bild-Anteil über eine Schwelle, zählt das als eine Aktion, mit Hysterese wie bei der Feldgrenze. Sie löst einen Schnitt aus und zählt bei den Streifen mit.
2. **Die Gegenprobe zu `jit.vis.body`:** Meldet `jit.vis.body` eine Person, aber der Bild-Anteil bleibt klein, war es wahrscheinlich ein projizierter Mensch.

Der Bild-Anteil ist ein Durchgang in `jit.gl.pix` und kostet fast nichts.

### Die Masken für Shade

`jit.vis.bgsubtract` gibt eine Maske aus: 255, wo eine Person ist, 0 sonst. Diese Maske wird in Schicht 4 zum Schatten. Die Menschen im Raum erscheinen so als Schatten im Bild, neben den Schatten der Formen aus den Fotos.

**Die Maske wird entzerrt.** Sie kommt aus dem Kamerabild und braucht dieselbe Homografie wie das Feedback. Sonst liegt der Schatten im Bild neben dem Menschen.

**Vor dem Beamer gibt es zwei Schatten.** Der Mensch wirft einen echten Schatten, weil er im Licht steht. Die Maske erzeugt einen zweiten im Bild. Ohne Absicht liegen beide leicht versetzt. Das passt zu „man sieht sich doppelt“ (`aufbau.json`, Konzept), muss aber entschieden werden: beide decken sich, oder der digitale Schatten wird bewusst versetzt, als Abbild. Offen.

**Vor einem Bildschirm gibt es keinen echten Schatten.** Ein Bildschirm leuchtet selbst, ein Mensch davor verdeckt ihn nur. Dort gibt es nur den Schatten aus der Maske.

## Zeit im Kreis

Alles im Kreis kostet Zeit: Die Kamera belichtet, der USB-Bus überträgt, Jitter rechnet, der Beamer zeigt das Bild. Die Recherche schätzt 3 bis 6 Bilder, gemessen ist nichts.

- **Die Zeit formt das Bild.** Braucht ein Umlauf 83 ms, erscheint eine Hand nach 83 ms an der Wand, ihr Abbild im Abbild nach 166 ms. Bei 50 ms liefen Spiralen und Tunnel schneller.
- **Die Zeit trennt Klang und Bild.** Ein Tap schneidet den Klang sofort, das Schwarz im Bild kommt 83 ms später. Ob das noch ein Ereignis ist, zeigt erst ein Versuch (`schnitte.md`, „Gleichzeitigkeit“).
- **Die Last verändert die Zeit.** Fällt Jitter neben Magenta RT2 auf 40 statt 60 Bilder pro Sekunde, wird jede Bewegung im Feedback langsamer.

**Der Blink-Test:** Jitter schickt ein weißes Bild an den Beamer und zählt, nach wie vielen Kamerabildern die Helligkeit springt. Mehrmals wiederholen, den Mittelwert nehmen.

## Der Kollaps im Bild

Vom Nutzer am 2026-11-30: **Fangen und Halten** bekommen ein Gegenstück im Bild, die anderen Zustände nicht.

**Warum überhaupt:** Die Liste der Steuerströme zeigt, dass vom Klang zum Bild fast nichts läuft (`kommunikation.md`, „Alle Steuerströme“). Der Kollaps ist das größte Ereignis im Teppich (`fdn.md`, „Kollaps“; `teppich.md`, „Raum und Zeit“).

| Teppich | Bild | Stand |
|---|---|---|
| Fangen: das Tor ist kurz offen | der Atemzug-Schnitt, wie bei jedem Fang vom Raummikrofon: 3,33 s Schwarz, die Schichten tauschen | gewählt, nichts Neues zu bauen |
| Halten: Freeze, im Beispiel 4:00–4:40 | **Standbild mit kurzen Fängen der Kamera**, siehe unten | gewählt |
| Auflösen: `d` steigt | das Bild zerfließt | nicht gewählt |
| Zurückholen und Umfüllen in Netz A | gespeicherte Bilder rückwärts, Überblendung zurück ins Live-Bild | nicht gewählt; brauchte rund 190 MB für die Bilder |

### Halten: Standbild mit kurzen Fängen der Kamera

**Im Klang** ist beim Freeze der Eingang des Netzes zu, und nichts klingt ab. Der Raum kommt nur in kurzen Fängen durchs Tor hinein. **Im Bild** geschieht dasselbe mit der Kamera.

1. **Das Bild steht.** Der Speicher in Jitter wird nicht neu berechnet und gibt sein letztes Bild aus. Die Schichten wandern nicht, die Regler halten ihren Wert.
2. **Die Kamera ist zu,** sie wird nicht beigemischt. Sie filmt aber weiter, damit Bild-Anteil und `jit.vis.body` arbeiten.
3. **Im Takt des Atemzugs, alle 3,33 s, öffnet die Kamera kurz,** aber nur, wenn der Bild-Anteil zeigt, dass jemand vor der Wand ist. So bleibt bei jedem Fang etwas zurück, und ein leerer Raum hinterlässt keine leeren Abdrücke.
4. **Während des Fangs läuft die Schleife.** Was die Kamera sieht, geht in den Speicher. Danach steht das Bild wieder.

**Zwei Arten von Schatten.** Wer vor der Wand steht, wirft einen **physischen Schatten**: live, weich, er folgt dem Körper. Ein Fang nimmt diesen Schatten in die Schleife, und danach bleibt ein **digitaler Abdruck** stehen, dort, wo der Mensch beim Fang war.

**Ein Beispiel,** Umlaufzeit 83 ms, eine Besucherin geht langsam an der Wand entlang:

| Zeit | Kamera | Was an der Wand ist |
|---|---|---|
| 0–3,3 s | zu | Standbild. Ihr echter Schatten wandert darüber, rein physisch. |
| 3,33 s | kurz offen | Die Kamera sieht Standbild und Schatten, der Schatten geht in die Schleife. |
| danach | zu | Das Bild steht wieder, mit einem Abdruck ihres Schattens dort, wo sie vor einem Moment war. Ihr echter Schatten ist schon weiter. |
| 6,67 s | kurz offen | der zweite Abdruck, ein Stück weiter; der erste verblasst leicht |

Nach einer Weile zeigt die Wand eine Spur, wer vorbeigegangen ist. Zwischen Abdruck und echtem Schatten liegt der Weg der Person.

**Die Abdrücke sammeln sich.** Jeder Fang bekommt ein leichtes Nachleuchten unter 1, ältere Abdrücke verblassen mit jedem neuen. Sonst wird das Bild mit der Zeit dunkel und voll. Am Ende des Haltens setzt der nächste Schnitt ohnehin alles zurück.

**Die Masken aus `jit.vis.bgsubtract` frieren mit ein.** Sonst gäbe es eine dritte Art von Schatten, und die Trennung zwischen physisch und digital wäre nicht mehr klar.

**Wie lange ein Fang offen ist, entscheidet der Test.** Drei Längen aus der Leiter in `schnitte.md`:

| Länge | Was entstehen dürfte |
|---|---|
| ein Beamerbild, ein Klick | ein scharfer, einzelner Abdruck |
| 80 ms, ein Splitter | etwa ein Umlauf; der Abdruck verschmiert mit Zoom und Drehung |
| einige hundert Millisekunden | das Feedback beginnt zu wachsen, Spiralen aus dem Schatten |

Kurz heißt Abdruck, lang heißt Feedback. Was entsteht, hängt von der Umlaufzeit ab, die der Blink-Test misst.

## Was getestet wird

### Der erste Test: am Bildschirm, ohne Beamer

Vorgeschlagen am 2026-11-30. Er beantwortet mehrere Fragen auf einmal und braucht nur, was schon da ist.

**Aufbau am PC:** Max 9, die C3 auf einem Stativ, ein beliebiger zweiter Bildschirm. Das Jitter-Fenster läuft im Vollbild auf diesem Bildschirm. Die Kamera filmt den Bildschirm etwas größer als seinen Rand. Eine Person kann zwischen Kamera und Bildschirm treten.

**Ablauf:**

1. **Automatiken aus,** über OBS. Die C3 ab- und wieder anstecken, prüfen, ob die Werte bleiben.
2. **Den Stapel bauen:** ein Foto aus `raw\herz wasserstoff\` auf `jit.geom` nach `crop5`, Formen aus `vektorfiguren`, Shade, Tiefe, Pixelation. Für die Tiefe fehlt eine Depth Map, Depth Anything V2 ist nicht geladen. Vor einem Download wird seine Größe gemessen. Bis dahin reicht der Ersatz-Verlauf aus `tiefe.quelle`.
3. **Das Feedback dazu:** `jit.grab` → Entzerrung → Mischung mit dem Speicher, mit den Startwerten oben.
4. **Das Kamerabild an drei Stellen einmischen,** je 10 Minuten: A über allem, B unter Tiefe und Pixelation, C nur unter Pixelation.
5. **Eine Person tritt dazwischen.** `jit.vis.bgsubtract` macht ihre Maske, die in Shade als Schatten erscheint.
6. **Nebenbei messen:** der Blink-Test mit dem Bildschirm, und ein erster Bild-Anteil.

**Was er beantwortet:** ob die Schichten tragen; wo das Kamerabild hingehört; wie die Schatten aus den Masken wirken; ob die Automatik ausbleibt; eine erste Umlaufzeit, noch ohne die Verzögerung des Beamers; ob der Bild-Anteil den Menschen vom Feedback trennt.

**Was er nicht beantwortet:** Flackern mit DLP, Tageslicht auf einer Wand, echte Schatten. Ein Bildschirm leuchtet selbst, ein Mensch davor wirft keinen Schatten darauf.

### Alle Tests

| Test | Wann | Was er entscheidet |
|---|---|---|
| Flackern: weiße Fläche, Belichtung 2 ms, dann 16,7 und 33,3 ms, dann Beamer auf 50 Hz mit 20 ms | sobald der Beamer da ist | ob die Belichtung reicht oder ein anderer Beamer oder die C3-234 nötig ist |
| Automatik bleibt aus: C3 am PC einstellen, abstecken, am Mac anstecken | jetzt möglich | ob OBS am PC genügt |
| Blink-Test | sobald Kamera und Beamer stehen | Umlaufzeit, Vergleich für den Bild-Anteil |
| Grafikkarte: `jit.vis.body` und `jit.vis.bgsubtract` mit 5 Durchgängen pro Sekunde, neben dem Feedback | auf dem Mac mini | ob die Menschenerkennung neben Magenta RT2 passt |
| Last mit allem: der Test aus `handoffs\2026-10-16-wwww-prototyp-mac-last.md`, mit dem Feedback statt eines Testbilds | auf dem Mac mini | ob die Bildrate hält |
| projizierte Menschen: jemand läuft durch, das Feedback wiederholt ihn | mit Kamera und Beamer | ob die Gegenprobe mit dem Bild-Anteil nötig ist |
| die drei Bild-Prototypen und Beamer mit Bildschirm | nach der Technik | welche Variante |
| Shade: unsichtbares Objekt mit Schatten in `jit.gl.light` | jetzt möglich | ob Shade in Jitter so geht |
| Schichten mit einem Foto aus „Herz Wasserstoff“ | jetzt möglich | ob die Reihenfolge trägt |
| Halten mit Fängen: Standbild, Kamera alle 3,33 s kurz offen, je ein Beamerbild, 80 ms und einige hundert Millisekunden; eine Person geht vorbei | mit Kamera und Beamer, eine erste Probe am Bildschirm | wie lange ein Fang offen ist, ob die Abdrücke als Spur lesbar sind |

## Reihenfolge des Baus

Vom Nutzer am 2026-11-30, wie `fdn.md` für den Klang. **Erst läuft die Schleife allein stabil, dann kommt eins nach dem anderen dazu, und jeder Schritt hat einen Test.** Phase 0 bis 7 laufen am PC mit einem Bildschirm, der Beamer kommt in Phase 8.

**Wo die Patches liegen.** Phase 1 bis 3 werden ein eigener Baustein, die Familie `feedback` in `zaehlen\max-bausteine`, mit Datenblatt und Testpatch wie `tiefe`. Die Schleife hat dann eine feste Schnittstelle. `zaehlen\wwww-ausstellung\patch.maxpat` setzt nur noch zusammen, und den öffnet der Startdienst auf dem Mac mini. Die Tests am Bildschirm laufen gegen genau den Baustein, der auch auf den Mac mini geht. Bevor die Familie entsteht, gelten `max-bausteine\CLAUDE.md` und dort „Was ein Baustein sein soll“.

### Phase 0 · Vorbereiten

| # | Schritt | Fertig, wenn |
|---|---|---|
| 0.1 | C3 an den PC, in OBS Belichtung, Weißabgleich, Gain, Schärfe und HDR auf manuell oder aus | die Werte nach Ab- und Anstecken noch stehen |
| 0.2 | Stativ, zweiter Bildschirm, die Kamera filmt ihn etwas größer als seinen Rand | das Bild fest steht |
| 0.3 | ein Foto aus `raw\herz wasserstoff\` wählen und als Bild exportieren | es in `eingaben\` des Bausteins liegt |

### Phase 1 · Der Feedback-Kern, Baustein `feedback`

| # | Schritt | Fertig, wenn |
|---|---|---|
| 1.1 | `jit.grab` → `jit.gl.pix` → leeres `jit.gl.slab` als Speicher → Fenster im Vollbild, Texturen in `float16`; Vorlage `virilio-kamera` | das Kamerabild im Fenster erscheint |
| 1.2 | Regler Verstärkung, Nachleuchten, Zoom, Drehung, Farbton, Unschärfe, alle über `jit.slide` | eine Hand vor dem Bildschirm Spuren und Spiralen macht |
| 1.3 | weicher Begrenzer `tanh`, Taste zum Zurücksetzen | Weiß nicht kleben bleibt und die Taste das Bild leert |
| 1.4 | Startwerte einstellen, dann je einen Regler über die Grenze schieben | die Grenze zwischen Erlöschen und Muster bekannt ist |
| 1.5 | höchstens drei Blitze pro Sekunde, über einen zeitlichen Glättungsfilter | ein Flackertest darunter bleibt |

### Phase 2 · Einmessen, Baustein `feedback`

| # | Schritt | Fertig, wenn |
|---|---|---|
| 2.1 | Blink-Test | die Umlaufzeit in Bildern und ms feststeht |
| 2.2 | Entzerrung: Schachbrett, Homografie einmal rechnen, in Jitter anwenden | bei Zoom 1 und Drehung 0 das Bild stillsteht |
| 2.3 | Grautöne einmessen, daraus eine Tabelle | Verstärkung 1 ein gleichbleibendes Bild hält |
| 2.4 | gegen Moiré 0,5–1 Pixel Unschärfe vor der Rechnung | keine Wellenmuster bleiben |

### Phase 3 · Die Schichten einzeln, Baustein `feedback` mit `tiefe` und `vektorfiguren`

| # | Schritt | Fertig, wenn |
|---|---|---|
| 3.1 | Material: das Foto auf `jit.geom` nach `raw\jitter\jit.geom aus videoplane\jit.geom.crop5.maxhelp` | das Foto ein Körper ist, den man zuschneiden und drehen kann |
| 3.2 | Formen aus `vektorfiguren`; SAM-3-Masken nur offline, nur falls nötig | die Formen einzeln ansprechbar sind |
| 3.3 | Effekt der Formen, Wechsel in den Vordergrund | ein Regler sie bewegt |
| 3.4 | Shade: `jit.gl.light` mit Schatten, das Objekt unsichtbar | nur der Schatten bleibt; sonst Schatten als eigene Textur |
| 3.5 | Tiefe mit dem Ersatz-Verlauf; eine echte Depth Map erst nach gemessener Downloadgröße | Nebel und Unschärfe dem Verlauf folgen |
| 3.6 | Pixelation | ein Regler die Blockgröße ändert |
| 3.7 | das Kamerabild an drei Stellen einmischen, A, B, C, je 10 Minuten | die Lage des Feedbacks entschieden ist |
| 3.8 | Umschalter für die Reihenfolge der mittleren Schichten | ein Befehl Tiefe und Pixelation tauscht |
| 3.9 | Mapping als letzter Schritt, zuerst eine Entzerrung pro Fläche | das Bild auf eine schräge Fläche passt |
| 3.10 | Historie am Rand, außerhalb des Kamerabilds | sie nicht durch die Schleife läuft |

### Phase 4 · Menschen erkennen

| # | Schritt | Fertig, wenn |
|---|---|---|
| 4.1 | Bild-Anteil: Kamerabild minus gesendetes Bild von vor N Bildern, N aus dem Blink-Test | er bei Menschen steigt, beim Feedback nicht |
| 4.2 | `jit.vis.body`, etwa 5 Durchgänge pro Sekunde, Gegenprobe mit dem Bild-Anteil | „jemand ist da“ auch dann stimmt, wenn das Feedback Menschen wiederholt |
| 4.3 | `jit.vis.bgsubtract`: Maske entzerren, als Schatten in Shade | der digitale Schatten dort liegt, wo der Mensch steht |
| 4.4 | Last der Grafikkarte messen, mit Log | die Bildrate über dem Ziel bleibt |

### Phase 5 · Schnitte

| # | Schritt | Fertig, wenn |
|---|---|---|
| 5.1 | Zurücksetzen: Schwarz in ms, Speicher leeren, Kamera filmt weiter | das Bild aus dem Raum neu wächst |
| 5.2 | jedes Schwarz misst Raumlicht und das Bild des leeren Raums | beide Werte bei jedem Schnitt neu kommen |
| 5.3 | Leiter: ein Beamerbild, 80 ms, 3,33 s, zuerst über Testknöpfe | die drei Stufen unterscheidbar sind |
| 5.4 | Streifen: Aktionen der letzten 10 s zählen | vier Aktionen vier Streifen geben |
| 5.5 | Bild-Anteil als Kamera-Aktion, mit Hysterese | Durchlaufen schneidet, das Feedback nicht |
| 5.6 | Schichten tauschen beim Atemzug | der Tausch im Schwarz unsichtbar bleibt |
| 5.7 | ohne Aktion setzt Jitter selbst ein Schwarz, etwa einmal pro Minute | die Messung im leeren Raum weiterläuft |

### Phase 6 · Halten

| # | Schritt | Fertig, wenn |
|---|---|---|
| 6.1 | Standbild: Speicher, Regler und Masken frieren ein | das Bild steht und echte Schatten darüber laufen |
| 6.2 | Fänge alle 3,33 s, nur wenn der Bild-Anteil jemanden zeigt | ein digitaler Abdruck zurückbleibt |
| 6.3 | Test der Fanglänge: ein Beamerbild, 80 ms, einige hundert ms | eine Länge gewählt ist |
| 6.4 | Nachleuchten pro Fang | das Bild nicht volläuft |

### Phase 7 · Steuerströme

| # | Schritt | Fertig, wenn |
|---|---|---|
| 7.1 | OSC-Eingang mit den Adressen aus `kommunikation.md`, zuerst mit Testwerten | Werte ankommen |
| 7.2 | eine Reihe `[toggle]`, einer pro Strom aus „Was die Regler bewegt“ | jeder Strom einzeln schaltbar ist |
| 7.3 | erste Fassung: Raum-Anteil, Nachhallzeit, Echolot | alle drei zugleich laufen und die Schleife stabil bleibt |
| 7.4 | die übrigen Ströme einzeln dazu, je mit kurzem Test | jeder für sich sichtbar wirkt |
| 7.5 | „Lauschen gewinnt“ | Drehen und Lauschen zugleich auf 0 gehen |
| 7.6 | Halten an den Kollaps aus dem Klang-Patch koppeln | der Kollaps das Standbild auslöst |

### Phase 8 · Beamer und Wand

| # | Schritt | Fertig, wenn |
|---|---|---|
| 8.1 | Flackertest: 2 ms, 16,7 ms, 33,3 ms, dann 50 Hz mit 20 ms | keine Streifen; sonst anderer Beamer oder C3-234 |
| 8.2 | Beamer: dynamischer Kontrast und Auto-Iris aus | die Helligkeit fest bleibt |
| 8.3 | Objektiv der C3 nach Abstand und Fläche | die Fläche das Kamerabild füllt |
| 8.4 | Phase 2 an der Wand wiederholen | Umlaufzeit, Entzerrung und Grautöne für die Wand stehen |
| 8.5 | Tageslicht, Stufe 1: Blende oder Graufilter | Verstärkung 1 stabil steht |
| 8.6 | Tageslicht, Stufe 2: langsames Nachregeln aus den Schnitten | das Bild über Stunden gleich lebt |
| 8.7 | echter und digitaler Schatten: decken oder versetzen | entschieden |
| 8.8 | Variante wählen; Mapping mit Voronoi oder in die Ecke | die Variante steht |

### Phase 9 · Mac mini

| # | Schritt | Fertig, wenn |
|---|---|---|
| 9.1 | Patch nach `wwww-ausstellung`, über git auf den Mac (`specs\mac-mini\einrichtung.md`, Phase 7) | Max ihn als `exhib` öffnet |
| 9.2 | `jit.vis.*` mit `@engine apple`, Kamera am Mac | Bild und Erkennung laufen |
| 9.3 | Lasttest aus `handoffs\2026-10-16-wwww-prototyp-mac-last.md`, 30 Minuten neben RT2 | Bildrate und Klang halten |
| 9.4 | echte Handys statt Testwerten | eine Geste sichtbar wirkt |
| 9.5 | Neustart nach Stromausfall | der Patch ohne Zutun startet |

### Phase 10 · Vor Ort

| # | Schritt | Fertig, wenn |
|---|---|---|
| 10.1 | Aufstellung wählen, Fläche messen | Beamer, Kamera und Fläche stehen |
| 10.2 | Phase 2 und Stufe 1 gegen das Tageslicht wiederholen | die Schleife stabil läuft |
| 10.3 | Schwellen von Bild-Anteil und `jit.vis.body` | Vorbeigehen außerhalb nichts auslöst |
| 10.4 | einen Tag laufen lassen, mit Log | morgens, mittags und abends gleich gut |

## Was für den Bau gilt

- **Ohne Dämpfung läuft die Schleife in Weiß oder Schwarz.** Ein Nachleuchten unter 1 bleibt immer im Pfad, dazu ein weicher Begrenzer und eine Taste zum Zurücksetzen.
- **Die Historie liegt außerhalb des Kamerabilds.** Der Ausschnitt der Kamera ist fest.
- **SAM 3 läuft nie auf dem Mac mini.**
- **Keine Automatik regelt in der Schleife,** weder in der Kamera noch im Beamer.

## Was offen ist

- Welche Variante: Beamer, Bildschirm, beide, Schaukasten.
- Welcher Beamer, und ob er ein Farbrad hat.
- Welches Objektiv an der C3: Die Brennweite folgt aus Abstand und Größe der Fläche.
- Wo das Kamerabild in den Schichten dazukommt: über allem oder unter Tiefe und Pixelation.
- Welche Ströme die erste Fassung nimmt und in welcher Reihenfolge die anderen dazukommen.
- Ob der Granit-Atlas eine Schicht ist oder die ganze Projektion.
- Wie lange ein Fang beim Halten offen ist: ein Beamerbild, 80 ms oder einige hundert Millisekunden.
- Welche Schichten bei einem Fang tauschen: zufällig zwei, oder in einer festen Folge.
- Ob echter und digitaler Schatten sich decken oder versetzt sind.
- Ob das Kaleidoskop der Grundzustand des Feedbacks wird.
- Welcher Streifen bei mehreren Aktionen pausiert (`schnitte.md`, „Offen“). Mit dem Bild-Anteil weiß die Kamera, wo die Bewegung war.
