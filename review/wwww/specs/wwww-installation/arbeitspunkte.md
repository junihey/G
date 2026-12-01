---
tags: [spec, wwww-installation, fdn, bild-schleife, stabilitaet]
created: 2026-12-01
topic: 'Wie Teppich und Bild-Schleife in jedem Raum stabil laufen -- die Grenze messen, Arbeitspunkte im Abstand zu ihr, Gate, Limiter, Pegelregelung und ein Verlauf durch mehrere Arbeitspunkte'
verification: 'Der Auftrag kommt aus dem Kolloquium am 2026-12-01 (kolloquien.md, Ergebnis 4), Gate, Limiter und automatische Pegelregelung nennt der Nutzer selbst. Das Prinzip "Arbeitspunkt im Abstand zur gemessenen Grenze", die Werte und der Verlauf sind Vorschlaege von Claude vom selben Tag, vom Nutzer in der Change-Liste bestaetigt. Gemessen ist nur die Kurve der Verstaerkung mit dem Testvideo (zaehlen\wwww-ausstellung\REIHENFOLGE.md, bild 1.4). Nichts davon ist gebaut.'
---

# Arbeitspunkte — stabil in jedem Raum

Stand 2026-12-01. **Nichts davon ist gebaut.** Die Werte sind Startwerte für den Test.

> [!abstract] Ein Arbeitspunkt steht im Abstand zur gemessenen Grenze, nicht als fester Wert
> Teppich und Bild sind Schleifen. Knapp unter ihrer Grenze sind sie lebendig, darüber pfeift oder klebt alles. Wo die Grenze liegt, hängt vom Raum ab. Deshalb misst ein Einmess-Lauf sie in jedem Raum neu, und jeder Arbeitspunkt ist als Abstand zu ihr gespeichert. Wandert die Installation zwischen den Arbeitspunkten, entsteht ihr Verlauf.
>
> ```mermaid
> flowchart TD
>   R[neuer Raum] --> M["Einmess-Lauf:<br/>die Grenze finden"]
>   M --> G["Grenze<br/>Bild: g_krit<br/>Klang: Schwelle"]
>   G --> A1["Ruhe<br/>0,90 · g_krit"]
>   G --> A2["Symmetrie<br/>0,98 · g_krit"]
>   G --> A3["Kaleidoskop<br/>1,03 · g_krit"]
>   A1 --> V["Verlauf:<br/>Aktionen schieben,<br/>der Dropout setzt zurück"]
>   A2 --> V
>   A3 --> V
> ```

^blick

**Was hier steht:** das Prinzip, die Mechanismen für Klang und Bild, der Einmess-Lauf, die Arbeitspunkte und ihr Verlauf.

**Was hier nicht steht:** wie das FDN rechnet (`fdn.md`) und wie das Feedback rechnet (`bild-schleife.md`, „Wie das Feedback rechnet“). Die Reihenfolge des Baus steht in `zaehlen\wwww-ausstellung\REIHENFOLGE_MVP.md`.

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| `bild-schleife.md` | die Verstärkung als Grenze zwischen Erlöschen und Muster, `tanh`, die zwei Stufen gegen das Tageslicht, jeder Dropout als Messung, die Glättung |
| `fdn.md`, `teppich.md` | der verlustfreie Kern, der Limiter hinter der Auskopplung, die Lautheitskompensation, das Tor mit seiner Sperre, `d` vom Hall bis zum Rauschen |
| `kommunikation.md`, „Das Raummikrofon“ | der Raum-Anteil und seine Schwelle |
| `raum.md`, „Aktivierung“ | Die Raumlautstärke regelt nur den Pegel, mit Obergrenze. |
| `zaehlen\wwww-ausstellung\REIHENFOLGE.md`, bild 1.4 | gemessen mit dem Testvideo: Verstärkung 0,5 ergibt im Mittel etwa 0,016, 1 etwa 0,19, 1,5 etwa 0,80 |

**Was die Vorlagen falsch machten:**

- **`bild-schleife.md` nennt feste Startwerte aus der Recherche.** In einem anderen Raum, bei anderem Licht, liegt die Grenze woanders, und dieselben Werte erlöschen oder kleben.
- **`raum.md` lässt die Raumlautstärke den Pegel regeln.** Die rohe Lautheit enthält die eigenen Genelecs. Wird der Ausgang lauter, wird der Raum lauter, und der Ausgang wird noch lauter: eine zweite Rückkopplung. Den Pegel darf nur der Raum-Anteil regeln.
- **`fdn.md` und `teppich.md` nennen den Limiter ohne Werte.** Die Frage aus dem Kolloquium, welcher Limiter gegen den Sprung um 22,5 dB schützt, bleibt dort offen.

## Das Prinzip

**Erst die Grenze messen, dann alles relativ zu ihr setzen.**

- **Bild:** `g_krit` ist die Verstärkung in Jitter, ab der die Schleife sich selbst erregt. Ein Arbeitspunkt heißt dann etwa „0,98 · g_krit“, nicht „0,98“.
- **Klang:** Die Grenze ist der Raum-Anteil, den die eigenen Genelecs im leeren Raum fälschlich erzeugen. Die Schwelle des Tors liegt 6 dB darüber.

Ein Preset speichert nur diese Verhältnisse. Im nächsten Raum misst der Einmess-Lauf die Grenze neu, und alle Arbeitspunkte stimmen wieder.

## Die Mechanismen

| Mechanismus | Wo | Was er tut | Startwert |
|---|---|---|---|
| **Tor am Mikrofon** (Gate) | vor dem FDN | öffnet für einen Atemzug, wenn der Raum-Anteil über der Schwelle liegt; schließt mit **Hysterese** 6 dB darunter; danach gesperrt, bis das letzte Echo verklungen ist | Schwelle aus dem Einmess-Lauf |
| **Limiter** pro Genelec | hinter der Auskopplung, nie im Kreis | fängt Spitzen ab, auch den Sprung um 22,5 dB aus `artefakte-digital.md` | True Peak −1 dBTP, Vorschau 5 ms, Rückkehr 100 ms |
| **Lautheitskompensation** | am Ausgang | hält den Teppich hörbar gleich, auch wenn die Nachhallzeit wächst | misst den Ausgang, nicht das Mikrofon; Zeitkonstante 10–30 s; ±6 dB |
| **Pegel nach dem Raum** | am Ausgang, nach der Kompensation | hebt den Pegel, wenn Menschen laut sind | nur aus dem Raum-Anteil; Obergrenze fest |
| **Energie des FDN** | im Netz | Steigt die Energie des Zustands über eine Grenze, wird die Dämpfung zugeschaltet. | Grenze aus dem Test FDN 1 |
| **Blende oder Graufilter** | an der Kamera | Stufe 1 gegen das Tageslicht, von Hand beim Aufbau | Verstärkung 1 bleibt knapp unter der Selbsterregung |
| **Nachregeln aus jedem Dropout** | in Jitter | Stufe 2: Jedes Schwarz misst das Raumlicht, die Verstärkung folgt über Minuten | höchstens 2 % pro Minute |
| **`tanh`** | im Feedback | weicher Begrenzer, damit Weiß nicht kleben bleibt | – |
| **Glättung** | an jedem Regler | `line` oder `jit.slide`, kein Sprung | 1–3 s |
| **Wächter** | Bild und Klang | Klebt das Bild länger als 10 s fast weiß, oder läuft die Energie des FDN davon, setzt die Installation selbst einen Atemzug-Dropout. | – |

**Der Wächter benutzt dieselbe Geste wie die Besucher.** Die Installation setzt sich mit einem Dropout zurück. Wer zuschaut, sieht keinen Fehler, sondern denselben Moment wie bei einem Fang.

## Der Einmess-Lauf

Er läuft beim Aufbau und auf Knopfdruck, nie während Besucher da sind. Jeder Schritt schreibt eine Zeile mit Zeitstempel in ein Log im Projekt.

**Bild:**

1. Stufe 1: Blende oder Graufilter von Hand, bis bei Verstärkung 1 nichts klebt.
2. Die Verstärkung in Jitter startet bei 0,8 und steigt alle 2 s um 0,02.
3. Nach jedem Schritt ein kurzer Lichtimpuls als Keim. Klingt er ab, ist die Schleife stabil. Wächst er, ist `g_krit` erreicht.
4. Sofort ein Dropout, die Verstärkung zurück auf 0,8. `g_krit` wird gespeichert.

**Klang:**

1. Im leeren Raum spielt der Teppich in drei Pegeln, je 30 s.
2. FluCoMa misst den Raum-Anteil. Ohne Menschen müsste er null sein, was übrig bleibt, ist der Fehler.
3. Die Schwelle des Tors liegt 6 dB über dem größten Fehler.
4. Dann einmal laut sprechen: Das Tor muss genau einmal fangen.

## Die Arbeitspunkte

| Arbeitspunkt | Bild | Klang | Wann |
|---|---|---|---|
| **Ruhe** | 0,90 · g_krit: Das Bild erlischt bis auf das Raumlicht. | Die Tore sind zu, der Teppich verklingt. | niemand da |
| **Symmetrie** | 0,98 · g_krit, Kaleidoskop mit 2 Segmenten: ein stehendes, gespiegeltes Muster | `d` niedrig: klare Echos wie ein Hall | eine Person, wenig Aktion |
| **Kaleidoskop** | 1,03 · g_krit, mehr Segmente: Muster wachsen, `tanh` hält sie | `d` hoch: Die Echos zerfließen zu Rauschen | viele Aktionen in 10 s |
| **Halten** | Standbild mit Fängen der Kamera | Freeze | nicht im MVP, gehört zum Kollaps |

**Der Verlauf.** Aktionen schieben die Installation von Ruhe über Symmetrie zum Kaleidoskop. Ein Atemzug-Dropout setzt sie auf Symmetrie zurück. So läuft im Bild und im Klang dieselbe Reihe wie in `specs\wwww-main\konzept.md`: Symmetrie, Bruch, Kaleidoskop, Nigredo, neu. Über einen Tag entsteht daraus ein Verlauf, der dem Raum folgt, nicht einem Zeitplan.

**Einer nach dem anderen.** Zwischen zwei Arbeitspunkten gleiten die Regler über die Glättung. Nie gehen zwei Regler zugleich über die Grenze (`bild-schleife.md`, „Was die Regler bewegt“).

## Was für den Bau gilt

- **Presets speichern Verhältnisse,** `0,98 · g_krit`, nie absolute Verstärkungen.
- **Der Raum-Anteil regelt den Pegel, die rohe Lautheit nie.**
- **Der Limiter steht hinter der Auskopplung** (`fdn.md`).
- **Der Wächter setzt einen Dropout, er schaltet nichts ab.**
- **Der Einmess-Lauf schreibt ein Log** mit einer Zeile pro Schritt.

## Was offen ist

- **Ob der Lichtimpuls bei Tageslicht als Kriterium trägt.** Bei hellem Raum ist der Keim schwach.
- **Die Zeitkonstanten:** ob 10–30 s für die Kompensation und 2 % pro Minute für das Nachregeln zum Raum passen.
- **Ob eine Frequenzverschiebung von wenigen Hz im Weg der Fänge nötig ist.** Sie hilft gegen Pfeifen, wenn das Tor trotz Sperre sein eigenes Echo fängt. Erst nötig, wenn der Test das zeigt.
- **Die Obergrenze des Pegels in dB am Teppich.** Hängt an der Antwort auf die Frage „Wie laut darf es werden?“ aus `specs\wwww-main\kolloquien.md`.
