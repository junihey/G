---
tags: [spec, wwww-installation, interaktion, dropouts]
created: 2026-12-01
topic: 'Jede Handlung eines Besuchers von wwww, was sie in Handy, Teppich, Bild und Zwilling ausloest, welchen Dropout sie bekommt und wo sie im Perspektivwechsel liegt'
verification: 'Zusammengetragen von Claude am 2026-12-01 aus steuerung.md, welt.md, schnitte.md, bild-schleife.md, kommunikation.md, raum.md, teppich.md und aufbau.json; die Liste vom Nutzer am selben Tag bestaetigt. Dass jede Handlung einen Dropout bekommt, vom Nutzer am 2026-12-01. Die Zuordnung der Dropouts zu den Handlungen, die vorher keinen hatten, ist ein Vorschlag von Claude vom selben Tag, als Versuch wie die ganze Leiter. Nichts davon ist gebaut.'
---

# Interaktionen — was Besucher tun und was es auslöst

Stand 2026-12-01. **Nichts davon ist gebaut.** Die Dropouts sind ein Versuch wie die ganze Leiter in `schnitte.md`.

> [!abstract] Jede Handlung bekommt einen Dropout, an dem man den Algorithmus bemerkt
> Die Liste ordnet nach dem, was Besucher tun, nicht nach den Datenquellen. Jede Handlung bekommt eine Rückmeldung, einen Dropout, und seine Länge sagt, welche Handlung es war. Gesten, die andauern, schneiden in Rasten und nur auf dem eigenen Handy. Zustände wie Stillhalten haben keinen Dropout: Dass die Dropouts aufhören, ist ihre Rückmeldung.
>
> ```mermaid
> flowchart TD
>   H[Handlung] --> K{"Dauert sie<br/>an?"}
>   K -->|nein| L["Dropout in<br/>Handy, Teppich<br/>und Bild"]
>   K -->|ja| R["Rasten,<br/>nur Handy"]
>   L --> P["Schritt im<br/>Perspektivwechsel"]
>   R --> P
> ```

^blick

**Was hier steht:** jede Handlung mit ihren Wirkungen, ihrem Dropout, ihrem Schritt im Perspektivwechsel und ob sie zum MVP gehört.

**Was hier nicht steht:** wie eine Geste erkannt wird, das steht in `specs\wwww-handy\steuerung.md`. Die Datenströme nach Quelle stehen in `kommunikation.md`, „Alle Steuerströme“. Wie ein Dropout klingt und aussieht, steht in `schnitte.md`.

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| `specs\wwww-handy\steuerung.md`, `welt.md` | die Gesten am Handy, Werke, Schnatz, Mikroräume, Zwilling, Bewegungsbild, Schleier |
| `schnitte.md` | die Leiter, die Rasten für Fliegen und Gyro, die Helligkeit unter 2 ms |
| `kommunikation.md`, „Alle Steuerströme“ | was jede Handlung in Max und Jitter auslöst |
| `bild-schleife.md`, `raum.md`, `teppich.md` | Schatten, Aktivierung, Echo und Versinken |
| `specs\wwww-main\konzept.md`, „Der Perspektivwechsel“ | die vier Schritte |
| `aufbau.json` | Teppich, Blätter, Wackelbild und die anderen Objekte |

**Was die Vorlagen falsch machten:**

- **`schnitte.md` gab nur fünf Handlungen einen Schnitt.** Die übrigen Gesten am Handy hatten keine Rückmeldung. Der Nutzer will am 2026-12-01 für jede Handlung einen Dropout, als Moment, in dem man sich bewusst wird.
- **`kommunikation.md` ordnet nach Quellen.** Wer wissen will, was eine Geste bewirkt, muss dort sieben Tabellen lesen.

## Wie jede Handlung einen Dropout bekommt

Dropout ist ein anderer Name für einen Schnitt aus `schnitte.md`. Roads unterscheidet nur etwa fünf Längen, mehr Stufen kann die Leiter nicht haben. Drei Mittel geben trotzdem jeder Handlung eine eigene Rückmeldung:

- **Die Helligkeit unterteilt den Klick.** Unter 2 ms hört man keine Länge, aber eine Klangfarbe (`schnitte.md`, „Warum der harte Schnitt die Klangfarbe trägt“). 0,25 ms klingt hell wie „tsk“, 1 ms wie Klopfen, 2 ms dumpf wie „tock“.
- **Gesten, die andauern, schneiden in Rasten.** Wie die Ratsche beim Gyro: ein Klick pro Stufe, nur auf dem eigenen Handy. Gingen sie auf die Genelecs, fände bei zehn Besuchern niemand seinen eigenen (`schnitte.md`, „Fliegen und Gyro“).
- **Zustände haben keinen Dropout.** Stillhalten, Lauschen und Stehen sind keine Handlungen. Ihre Rückmeldung ist, dass die Dropouts aufhören und die Schatten sich decken. Das ist der Schritt Erkennen.

**Der Atemzug, 3,33 s, gehört dem Raum.** Nur ein Fang vom Raummikrofon und eine Erinnerung ✶ bekommen ihn.

## Die Liste

**Spalten:**

- **Dropout:** die Stufe der Leiter. *Alle* heißt Handy, Teppich und Bild zugleich, *Handy* nur das eigene Handy.
- **Schritt:** E Erkennen, D Doppelgänger, N Nicht ich, I Neues Ich.
- **MVP:** ● im Kern, ○ später (`zaehlen\wwww-ausstellung\REIHENFOLGE_MVP.md`).

### Mit dem Körper

| Handlung | Was sie auslöst | Dropout | Schritt | MVP |
|---|---|---|---|---|
| Schuhe ausziehen, „barfuß“ lesen, den Teppich betreten | Die Kamera meldet, dass jemand da ist, und öffnet den Klang. Ab jetzt zählt das Mikrofon. | Splitter, 80 ms, alle | Schwelle | ● |
| vor der Projektion stehen | Zustand: echter und digitaler Schatten decken sich. | keiner | E | ● |
| sich bewegen, durchgehen | Der digitale Schatten folgt einen Atemzug später. Ein Segment mehr im Kaleidoskop. `d` im FDN und Streuung auf den Handys, beides V. | Splitter, alle | D | ● |
| stehen bleiben | Zustand: Der digitale Schatten holt auf. | keiner | E | ● |
| den Raum verlassen | Zustand: Die Tore schließen, der Klang verklingt in höchstens 60 s. Etwa einmal pro Minute setzt Jitter selbst ein Schwarz und misst den leeren Raum. | keiner; das Schwarz misst nur | I | ● |
| um den Versandkarton `O18` gehen | Das Wackelbild wechselt zwischen Vogelauge und Haferkern. | der Wechsel selbst, ohne Strom | D | ○ |
| das Heft `O3` lesen, die Vogelmaske `O19` tragen | nichts im System | keiner | – | ○ |

### Mit der Stimme

| Handlung | Was sie auslöst | Dropout | Schritt | MVP |
|---|---|---|---|---|
| sprechen, lachen, über der Schwelle | Ein Fang von 3,33 s geht durchs Tor ins FDN und erklingt einen Atemzug später als Echo, dann versinkt er. Das ganze Bild wird schwarz, die Schichten tauschen. Der Raum-Anteil steuert die Stärke des Feedbacks (neu). | Atemzug, 3,33 s, alle | alle vier | ● |
| derselbe Fang, transkribiert | Alle 240 s entsteht ein ☽. Er setzt das Ziel von V4 und steht in der Historie. | keiner eigener | D | ○ |
| der Raum ist laut | Zustand: nur der Pegel, mit Obergrenze | keiner | – | ● |

### Am Handy: das feste M1 und die Besucher-Handys M2

| Handlung | Was sie auslöst | Dropout | Schritt | MVP |
|---|---|---|---|---|
| „Eintreten“ | startet Audio und legt fest, was geradeaus heißt | Klick, 1 ms, nur Handy: der erste Dropout | Schwelle | ● |
| halten, also fliegen | Der Standpunkt wählt die Felder. Das Bild flimmert. V4 folgt einen Atemzug später. | Rasten: die Wegmarken, Handy | D | ● |
| über eine Feldgrenze fliegen | wie Fliegen | Bruch, 20 ms, alle | – | ○ |
| tippen ins Leere | ein kurzer Schub | Klick, hell, 0,25 ms, Handy | – | ● |
| Doppeltap | Fokusflug zu einem Punkt; im Bild ein kurzer Zoom-Stoß (neu) | zwei helle Klicks, Handy | – | ○ |
| wischen, das Echolot | Ein Feld klingt kurz aus der Ferne, einen Atemzug nach dem Wischen; im Bild ein Keim als Ring (neu) | Pop, 4 ms, alle | – | ● |
| nach unten oder oben wischen | legt ein Lesezeichen ab oder nimmt es weg | Pop, Handy | – | ○ |
| zwei Finger ziehen oder drehen | Parameter 1 bis 3; Drehen dreht auch das Bild (neu) | Rasten: ein Klick pro Zehntel, Handy | – | ○ |
| Pinch, die Hörweite | gewichtet die Felder, wählt im Teppich das Echo `k`; im Bild die Fokus-Tiefe (neu) | Rasten, Handy; Bruch, alle, wenn `k` wechselt | E bis D | ○ |
| still halten ab 0,4 s, das Lauschen | Zustand: Nur das Feld im Blick bleibt hörbar. Das Bild beruhigt sich, der Schleier wächst, V4 ist gleich M1. Zoom auf 1, Drehung auf 0. | keiner; die anderen Felder fallen hart weg | **E** | ● |
| M1 loslassen | V4 läuft auf sein Ziel davon. | Bruch, alle | N | ● |
| umschauen mit dem Gyro | Blickrichtung; im Bild die Richtung des Lichts für Shade (neu) | Rasten: die Ratsche, Handy | – | ● |
| schütteln | Streuung | Splitter, alle | – | ○ |
| ein Werk antippen | Die Erweiterung verschwindet, übrig bleiben Scan und Galerie-Schild. | Klick, 1 ms, alle | N, Autorschaft | ● |
| ein Werk halten, loslassen | Boost | Splitter, alle | – | ○ |
| den Schnatz antippen | sein Klang, gefärbt vom Ort | Klick, dumpf, 2 ms, Handy | – | ○ |
| in einen Mikroraum fliegen, zurück | frühe Reflexionen, die Hörweite wird eng | Bruch, alle | – | ○ |
| ein ☉ schreiben und senden | SA3 antwortet, RT2 bekommt Stil-Vorgaben, ein Hash geht in die Kette; im Bild ein Lichtimpuls | Pop, alle | – | ○ |
| eine Erinnerung ✶ kaufen | Sie läuft im gewählten Atemzug wieder. | Atemzug, alle, wenn sie wiederläuft | I | ○ |
| QR scannen, WLAN wählen | betritt eines der drei offenen Netze | keiner, das liegt außerhalb der Seite; der erste ist „Eintreten“ | – | ○ |

Die Liste hat 30 Zeilen, 15 davon im Kern. Mit dem Echolot, seit 2026-12-02 im Kern, kommen alle fünf Längen der Leiter im MVP vor: Klick, Pop, Bruch, Splitter, Atemzug.

## Was offen ist

- **Ob die Helligkeit unter 2 ms unterscheidbar ist.** Der Blindtest der Leiter in `schnitte.md`, „Zu testen“, prüft auch die drei Klicks.
- **Ob zehn Rasten pro Parameter zu viele sind.** Bei schnellem Ziehen kämen sie wie die Wegmarken zu einem Ton zusammen.
- **Ob ein Bruch bei jedem Wechsel von `k` stört**, wenn jemand die Hörweite hin und her zieht. Die Hysterese der Feldgrenze würde helfen.
