---
tags: [spec, wwww-main, zahlen, harmonik]
created: 2026-10-03
topic: 'Das Zahlensystem aus Atem und sieben Planeten -- eine Bewegung, gefaltet auf die Skala k, projiziert in Zahlenraeume mit Spielmodi, auf jeder Ebene und in jedem Medium von wwww'
verification: 'zusammengefasst aus raw\zahlen\ am 2026-10-03; am 2026-12-11 erweitert um Kreisbild, Planetenmodi, Zahlenraeume, Skala k, Spielmodi und Partitur, gebaut als Kern zaehlen\himmel; jede Zahl dort gegen ihre Quelle getestet (npm test, 36 Tests); das Modul himmel in Max gemessen'
---

# Zahlen — Atem, sieben Planeten und ihre Verhältnisse

Stand 2026-12-11. Gilt für jede Stelle von wwww, an der es Rhythmen, Verhältnisse oder Bewegungen gibt: Klang, Bild, Raum, Zeichnung, Text und Handlung, auf jeder Skala vom Sample bis zum Abend.

> [!abstract] Eine Bewegung, und jede Stelle sieht sie durch einen eigenen Zahlenraum
> Der Atem und die sieben Planeten laufen nach der Uhr, auf jedem Gerät gleich. Jede Stelle faltet diese Bewegung auf ihre Skala k und projiziert sie in einen Zahlenraum, in dem nur dessen Gesetze gelten; ein Spielmodus legt fest, welche Verhältnisse erlaubt sind. Mehrere Zahlenräume gelten zugleich, und eine Partitur lässt die Bewegung zwischen ihnen wählen.
>
> ```mermaid
> flowchart TD
>   U["Uhr"] --> B["Bewegung<br/>⟁ ♄ ♃ ♂ ☉ ♀ ☿ ☽"]
>   B -->|"Oktavfaltung"| K["Skala k<br/>Sample bis Abend"]
>   K --> R["Zahlenraum<br/>ℕ ℤ ℚ ℝ ℂ ℍ 𝕆"]
>   S["Spielmodus<br/>Teiler · Planetenmodi<br/>Matrizen"] --> R
>   P["Partitur"] -.->|"wählt"| R
>   R --> A["Anschluss<br/>je Medium"]
> ```

^blick

**Was hier steht:** das Zahlensystem, seine Quellen und wie eine Stelle es nutzt.

**Was hier nicht steht:** welche Stelle welchen Raum spielt. Das steht in der Partitur der Anwendung, etwa `zaehlen\wwww-performance\rack\himmel.partitur.json`.

**Gebaut** als Kern `zaehlen\himmel`, mit dem Modul `himmel` in `max-bausteine` und dem Baustein `himmel` in `three-bausteine`. Jede Zahl steht nur im Kern. Die Quellen und ihre Zahlen stehen im Katalog: `katalog\zahlen\`, als Tabelle [[zahlen.base]].

---

## Woraus gebaut wird

| Quelle | Was übernommen ist |
|---|---|
| `heft-25920\src\matrizen.py`, Legende [[2_matrizen.html]] | die vier Matrizen Zahl, Raum, Bewegung, Zeit mit allen 64 Zellen; die Werte des Elements: n, d, T |
| `heft-25920\src\kreisbild.py`, Legende [[1_kreisbild.html]], [[platonisches-weltenjahr.html]] | die 70 Teiler von 25920, Dur auf 24, Moll auf 360; Atem, Leben, Weltenjahr als dieselbe Zahl |
| [[berechnungsgrundlagen.html]] und die vier `matrix_*.html` | die Herleitung jeder Matrix; der Atem in jeder Matrix |
| [[planetenmodi-2.html]] | die sieben Leitern nach Hamilton, die Auswahlregel, was zwingend und was gesetzt ist |
| [[primzahlen-harmonik-hall.html]] | Primzahl-Limit, teilerfremde Längen im Hall |
| [[zahlenraeume.md]], Auszug aus `raw\20260808 context infos.md` | die Zahlenräume ℕ bis 𝕆, ihre Operationen und Projektionen, die Rauschen auf jeder Ebene |

Die Quelldateien liegen als Kopien in `katalog\dateien\zahlen\`, die Originale bleiben in `raw\` und im Heft.

**Was die Vorlagen falsch machten.** Die HTML-Dateien vom 2026-10-03 rechnen die Zellen fast überall richtig, ihr Text oft nicht. Maßgeblich ist das Heft, `matrizen.py`; der Kern stimmt mit ihm auf 10⁻⁹. Die alten Namen: projektiv heißt im Heft Raum (dort mit δ = 1 + 2 cos(360°/n) statt DV = −1/δ, dieselben Verhältnisse), überlagert heißt Zahl, Geschwindigkeit heißt Bewegung, synodisch heißt Zeit.

| Datei | falsch | richtig |
|---|---|---|
| `matrix_projektiv.html` | 10 von 42 Zellen, etwa `M_Mars,Sonne` = 1,2361 | Dort steht der Kehrwert oder das Verhältnis zweier Nachbarn. `M_Mars,Sonne` ist 0,8090. |
| `matrix_projektiv.html`, `berechnungsgrundlagen.html` | `M_Jupiter,Mars` = Φ = 1,618 | `M_Jupiter,Mars` ist 0,618, und `M_Mars,Jupiter` ist Φ. |
| `matrix_projektiv.html` | Sonne zu Jupiter = 2 ist „dieselbe Oktave wie in der ersten Matrix“ | Dort ist Sonne zu Jupiter 8/9. Die 2 steht bei Mars zu Jupiter. |
| `matrix_ueberlagert.html` | Saturn zu Mond = 12 sind zwei Oktaven plus Quinte | Es sind drei Oktaven plus Quinte, denn 12 = 8 × 3/2. |
| `matrix_ueberlagert.html` | `M_Atem,Mond` = 5/3 | 3/5. Der Text vertauscht die Indizes. |
| `matrix_ueberlagert.html` | Die reellen Radien liegen zwischen 21 und 37 | zwischen 0 und 37, denn Jupiter hat 0 |
| `matrix_ueberlagert.html`, `berechnungsgrundlagen.html` | 1440 ist der einzige Teiler, der 25920 exakt teilt | Alle acht teilen exakt. Nur 1440 stammt nicht aus einer gerundeten Umlaufzeit. |
| `matrix_geschwindigkeit_v2.html` | 774.664 Atemzüge für einen Saturn-Grad sind rund 30 Jahre | Es sind 30 Tage, denn 774.664 / 25920 = 29,9. |
| `matrix_geschwindigkeit_v2.html` | Jupiter zu Mars weicht wegen der exzentrischen Marsbahn um 26 % ab | Die mittlere Umlaufzeit hängt nicht von der Exzentrizität ab. Die Abweichung liegt am klassischen Wert 5. |
| `matrix_synodisch_v3.html` | Lesebeispiel Atem/Jupiter = 276.532,4 Tage | 26.532,4 Tage, wie in der Tabelle |
| `matrix_synodisch_v3.html` | Der Faktor zwischen Atem- und Planetenfrequenz ist „bis 708.134 beim Mond“ | Beim Mond ist er am kleinsten. Bei Saturn ist er 279 Millionen. |
| `matrix_synodisch_v3.html` | „Terz-Äquivalenz (3:2)“ | 3:2 ist eine Quinte. |
| `berechnungsgrundlagen.html` | Ein Atemzug verhält sich zum Tag wie ein Grad Präzession zu 72 Jahren | Ein Atemzug verhält sich zum Tag wie ein Jahr zu 25920 Jahren. |
| `berechnungsgrundlagen.html` | Mars hat den kleinsten Radius der Planeten; −1/2 der Sonne ist der einzige glatte DV-Wert | Jupiter hat den kleineren Radius (0) und ebenfalls einen glatten DV-Wert (−1). |
| `berechnungsgrundlagen.html` | „Matrix 4: Saturn hat 774.664 Atemzüge pro Grad“ | Die Zahl stammt aus Matrix 3. |

## Die Basis: 25920

| Rechnung | Ergebnis |
|---|---|
| 18 Atemzüge pro Minute × 1440 Minuten | 25920 Atemzüge am Tag |
| 72 Jahre × 360 Tage | 25920 Tage in einem Leben |
| 72 Jahre je Grad × 360 Grad | 25920 Jahre Weltenjahr |
| 4 Pulsschläge je Atemzug | Puls zu Atem 4 : 1, eine Doppeloktave |

Ein Atemzug dauert 86400 s / 25920 = 3⅓ s. 18 pro Minute und 4:1 sind Richtwerte, keine Naturkonstanten.

**Die Indexmenge** ist überall gleich: der Atem ⟁ und die sieben Planeten der chaldäischen Reihe ♄ ♃ ♂ ☉ ♀ ☿ ☽. Acht Elemente, 28 Paare.

**Die Teiler.** 25920 = 2⁶ · 3⁴ · 5 hat 70 Teiler. Jedes Verhältnis zweier Teiler enthält nur Oktaven, Quinten und Terzen. Darum lassen sich Dur (auf 24) und Moll (auf 360) ganz aus Teilern bilden. Notiz: [[70 Teiler von 25920]], [[Dur auf 24]], [[Moll auf 360]].

## Vier Matrizen

| Matrix | Zelle `M_ij` | Diagonale | Wo sie bricht |
|---|---|---|---|
| I Zahl | `d_j / d_i`, Teiler von 25920 | Radius der Lemniskate, r² = 1440 · cos(360°/n) | Saturn: der Radius wird imaginär |
| II Raum | `δ_i / δ_j`, δ = 1 + 2 cos(360°/n) | −½ · ln δ | Saturn: δ = 0, die Zeile 0, die Spalte unendlich |
| III Bewegung | `T_i / T_j`, siderisch | Bogensekunden je Tag | der Atem hat keine Bahn, er geht als Atemzüge je Grad hinein |
| IV Zeit | synodische Periode, darunter die Umläufe dazwischen | Kulminationsintervall | der Atem ist zu schnell, ohne Oktavfaltung ist jede Schwebung gleich |

Jupiter (n = 4) ist die Mitte: Radius 0, Doppelverhältnis −1. Sonne zu Jupiter ist 8/9, Mars zu Jupiter 2. Das folgt aus kleinen ganzen Zahlen, nicht aus den Planeten. Notizen: [[Matrix Zahl]], [[Matrix Raum]], [[Matrix Bewegung]], [[Matrix Zeit]].

## Planetenmodi

Nach Hamilton (1953) hat jeder Planet eine Leiter aus der gleichen Teilung einer Saite. Die Determinanten 16 bis 28 sind die Obertöne 8 bis 14, verdoppelt. Zwingend ist die Rechnung, gesetzt sind der Ausschluss der 15 und die Planeten selbst. Die Leitern brauchen 7, 11 und 13, die Teiler von 25920 kennen nur 2, 3 und 5. Das ist kein Widerspruch, den man auflösen muss: Beide sind Spielmodi, zwischen denen man wählt oder mischt. Notiz: [[Spielmodus Planetenmodi]].

## Die Skala k

**Eine Skala ist eine Zahl: k = log₂(Dauer / Atemzug).** k sagt, wie oft man den Atemzug verdoppeln oder halbieren muss, um eine Dauer zu erreichen. Die Skala ist damit selbst eine Oktavfaltung, dieselbe Rechnung, die einen Planeten hörbar macht. Mars braucht 24 Halbierungen bis zum Atemzug.

| Dauer | k |
|---|---|
| ein Sample bei 48 kHz | −17,3 |
| eine Periode von 440 Hz | −10,5 |
| ein Bild bei 60 fps | −7,6 |
| ein Pulsschlag | −2 genau |
| **ein Atemzug** | **0** |
| eine Minute | 4,2 |
| ein Tag | 14,7 |
| das Weltenjahr | 37,8 |

**Jedes Medium benennt seine Feinheitsgrade auf diesem Lineal selbst.** Die Grenzen stehen im Kern in `medien.mjs`; zwei sind nicht gesetzt: Ton zu Takt bei 20 Hz (k −6,1) und die Zeile = ein Atemzug (k 0).

| Medium | Feinheitsgrade, fein nach grob |
|---|---|
| Klang | Sample · Ton · Takt · Form |
| Bild | Einzelbild · Bewegung · Einstellung · Szene |
| Raum | Zittern · Geste · Bahn · Lage |
| Zeichnung | Schritt · Strich · Figur · Blatt |
| Text | Zeichen · Silbe · Zeile · Strophe · Gedicht |
| Handlung | Tippen · Geste · Antwort · Besuch |

**Die Samplerate ist 48 kHz für alle Geräte.** Bei 44,1 kHz läge die feinste Skala 0,12 Oktaven anders, und zwei Ebenen liefen auf verschiedenen Rastern. Eine Bildrate legt der Kern nicht fest; er rechnet mit der Zeit selbst.

## Zahlenräume

**Ein Zahlenraum ist eine Projektion der ganzen Bewegung in eine Welt, in der nur seine Gesetze gelten.** Die Bewegung ändert dort ihren Charakter. Er gehört zu einer Stelle, einer Ebene und einem Bereich von k, nicht zu einer Ebene: Auf derselben Ebene kann die Form in ℚ laufen, der Takt in ℕ und das Sample in ℤ, zugleich.

Dasselbe Beispiel in allen sieben: Die Sonne läuft 1,88-mal so schnell wie Mars, auf der Skala des Atems 1,063.

| Raum | Gesetz | Was aus 1,063 wird |
|---|---|---|
| ℕ | nur zählen | 16 Schritte gegen 15: Puls |
| ℤ | dazu die Richtung | dasselbe, rückwärts, wenn Mars rückläufig ist |
| ℚ | nur Brüche | 16/15 genau, alles kehrt wieder |
| ℝ | stetig | 1,063, nie genau wiederkehrend |
| ℂ | Drehung in der Ebene | zwei Zeiger, die sich decken: eine Begegnung |
| ℍ | Drehung im Raum, die Reihenfolge zählt | Mars-dann-Sonne ist nicht Sonne-dann-Mars |
| 𝕆 | acht Einheiten, die Klammer zählt | der Atem als reelle Einheit, die Planeten e1 bis e7; die Fano-Ebene trägt die 28 Paare |

Dieselben Gesetze gelten auf jeder Skala. Auf der kleinsten sind es die DSP-Operationen aus [[zahlenraeume.md]]: Jitter in ℕ, Clipping in ℤ, Quantisierung in ℚ, Filter in ℝ, FFT-Phasen in ℂ, Dekorrelation in ℍ, turbulentes Rauschen in 𝕆. Zwischen zwei Skalen liegt eine Projektion; jede Stelle endet am Lautsprecher, am Pixel oder am Motor in ℝ, ℤ oder ℕ.

Was die Achse eines Körpers in ℍ ist und welcher Planet in 𝕆 auf welchem Punkt der Fano-Ebene sitzt, ist eine Setzung des Kerns. Notizen: [[Natuerliche Zahlen]] bis [[Oktonionen]].

## Spielmodi

**Ein Spielmodus ist ein Raster: welche Verhältnisse erlaubt sind.**

| Spielmodus | Woher | Raster |
|---|---|---|
| Teiler | Glöckler | 27 Verhältnisse 3^b · 5^c, 5-Limit |
| Planetenmodi | Hamilton | die Leiter jedes Planeten, bis 13-Limit |
| Matrizen | die vier Matrizen | kein Raster, gemessen |

Gemischt wird mit Gewichten, etwa 70 % Teiler und 30 % Planetenmodi: Jeder rastet für sich ein, dann mischt der Kern in Cent. Mars zu Sonne: Teiler 16/15 (112 Cent), Planetenmodi 14/13 (128 Cent), gemischt 117 Cent. Weitere Spielmodi kommen als eine Datei in `zaehlen\himmel\spielmodi\` und eine Notiz in `katalog\zahlen\` dazu.

## Die Partitur

**Du setzt pro Stelle, was erlaubt ist; die Bewegung wählt darunter.** Eine Stelle nennt Ebene, Medium und Feinheitsgrad, die erlaubten Zahlenräume und Spielmodi und eine Regel: fest, alle n Sekunden, bei jeder Begegnung zweier Planeten, oder nach der Richtung eines Planeten. Die Partitur liegt bei der Anwendung. Form und Beispiel: `zaehlen\himmel\README.md`.

## Primzahlen, zweimal und gegensätzlich

**In der Harmonik schaffen Primzahlen Übereinstimmung.** Ein Intervall ist ein Verhältnis ganzer Zahlen, die größte Primzahl darin heißt sein Limit. Die Quinte 3:2 liegt 2 Cent neben der Zwölfteilung, die Naturseptime 7:4 schon 31, 11:8 49 Cent.

**Im Hall verhindern Primzahlen Übereinstimmung.** Die Verzögerungen eines Feedback Delay Network müssen teilerfremd sein, sonst klingelt das Echo. Die Umlaufzeiten, gefaltet in 1500 bis 3000 Samples und auf Primzahlen gerundet, verschieben keine Länge um mehr als 6 Cent: So gelten beide Regeln zugleich. Notizen: [[Oktavfaltung]], [[Rundung auf Primzahlen]].

| Planet | gefaltet | Primzahl | Abweichung |
|---|---|---|---|
| ☉ Sonne | 1500,0 | 1499 | −1,2 Cent |
| ☽ Mond | 1795,2 | 1801 | +5,6 Cent |
| ♀ Venus | 1845,6 | 1847 | +1,4 Cent |
| ♃ Jupiter | 2224,1 | 2221 | −2,4 Cent |
| ♄ Saturn | 2761,6 | 2767 | +3,4 Cent |
| ♂ Mars | 2821,2 | 2819 | −1,4 Cent |
| ☿ Merkur | 2890,1 | 2887 | −1,9 Cent |

## Wo es anschließt

Jede Ebene nimmt den Kern über einen Anschluss in `zaehlen\himmel\anschluesse\`. Was eine Ebene davon spielt, entscheidet ihre Partitur.

| Ebene | Anschluss | Stand am 2026-12-11 |
|---|---|---|
| Rack, `wwww-performance` | `rack.mjs` und das Modul `himmel`: Takt, Reset und Data von Rung Divisions | im Rack-Patch, gemessen, gehört nichts |
| Handy, `wwww-handy` | `three.mjs` mit dem Baustein `Himmel.js`, `rnbo.mjs` für ein RNBO-Device | gegen Nachbauten geprüft, keine Seite |
| Beamer | `bild.mjs`: Farbton, Helligkeit, Drehung, Schnitt; als Nachrichten für Jitter | getestet in Node |
| Installation, `wwww-installation` | `hall.mjs`: 16 Leitungen auf Primzahlen, teilerfremd | getestet in Node |
| Gesang, OpenUtau | `gesang.mjs`: Zeilen für `.hand.tsv`, ein Vers ein Atemzug | getestet in Node; nur ganze Halbtöne |
| Plotter | `plotter.mjs`: Striche, Richtung, Drehung, Pfade | getestet in Node |
| Workshop, `wwww-workshop` | die Rechnung selbst und die Notizen im Katalog als Material | offen |
