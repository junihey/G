---
tags: [spec, wwww-installation, fdn, gen]
created: 2026-09-28
updated: 2026-12-30
topic: 'Das FDN auf dem Installationsrechner -- was entschieden, was vorgeschlagen und was offen ist; die Erklaerungen stehen in learning\max-msp\fdn-1 bis fdn-7'
verification: 'Entscheidungen vom Nutzer im Gespraech am 2026-09-28 und 2026-09-29, die Faenge vom Raummikrofon am 2026-10-15; zwei Netze, Netz A mit Fehlern und Limiter am 2026-11-29 vom Nutzer festgelegt, von Claude vorgeschlagen; dass ein Fehler rueckwaerts mit 1/g waechst, gerechnet, nicht gemessen; dass es weniger Bits in der Installation nur in Netz A gibt, am 2026-12-30 vom Nutzer festgelegt, von Claude vorgeschlagen; Vorschlaege aus denselben Sitzungen, nicht bestaetigt; nichts gebaut. Quellen und was davon gelesen ist: Tabelle am Ende.'
---

# FDN — das Netz auf dem Installationsrechner

Stand 2026-12-30. **Nichts davon ist gebaut.**

> [!abstract] Ein Netz in `gen~`, viele Varianten
> Das FDN läuft auf dem Installationsrechner in Max, mit 16 Leitungen auf dem Hadamard-Weg. Alle Winkel des Butterfly sind `d` · 45°, ein einziger Regler führt also vom Hall bis zum Rauschen. Das Netz trägt den Teppich aus `teppich.md`. Beim Kollaps läuft eine Kopie, Netz A, mit Fehlern zurück und klingt auf einem vierten Lautsprecher. Der Aufbau im Bild ist ein Vorschlag.
>
> ```mermaid
> flowchart TD
>   Q[Stimmen<br/>siehe teppich.md] --> TOR[Tor]
>   TOR --> DIF[Diffusor<br/>0–4 Schritte]
>   DIF --> SUM((+))
>   SUM --> DL
>   subgraph KERN ["Kern: verlustfrei"]
>     DL[16 Leitungen] --> AP[Allpässe]
>     AP --> VZ[Vorzeichen]
>     VZ --> M[Butterfly]
>   end
>   M --> D[Dämpfung]
>   D --> SUM
>   DL --> C[Auskopplung]
>   C --> LIM[Limiter] --> G[drei Genelec]
>   LIM -.->|Kollaps: Kopie| A[Netz A<br/>mit Fehlern]
>   A --> V[vierter<br/>Lautsprecher]
> ```

^blick

**Was hier steht:** was für wwww entschieden, vorgeschlagen und offen ist.

**Was hier nicht steht:** wie ein FDN funktioniert. Das erklären sieben Learning-Dateien. Verweise wie „Teil 3 §5“ zeigen auf ihre Abschnitte.

| Teil | Datei | Worum es geht |
|---|---|---|
| 1 | `learning\max-msp\fdn-1-schleife-und-matrix.md` | Leitungen, Matrix, warum orthogonal, Nachhallzeit |
| 2 | `learning\max-msp\fdn-2-allpass-und-diffusion.md` | Allpässe, Diffusor nach Signalsmith, frühe Reflexionen |
| 3 | `learning\max-msp\fdn-3-drehen-statt-ueberblenden.md` | der Hadamard-Weg, der Regler `d`, frequenzabhängige Drehung |
| 4 | `learning\max-msp\fdn-4-freeze-und-rueckwaerts.md` | Freeze, Rückwärtslauf, Senke, Integer-Netz |
| 5 | `learning\max-msp\fdn-5-netze-bauen.md` | Topologien, Stellschrauben, Varianten |
| 6 | `learning\max-msp\fdn-6-rauschen-aus-der-schleife.md` | Rauschen, Verschlucken, einmal klar |
| 7 | `learning\max-msp\fdn-7-bau-in-gen.md` | der Bau in `gen~`, Messen |

**Verwandt:** `teppich.md` (wozu das Netz dient), `kommunikation.md` (Handys, Mikrofon, Genelec), `modelle.md` (welches Modell wo rechnet), `learning\max-msp\noise-invertierbarkeit.md` (die Quelle für Rauschen und Umkehrbarkeit), `specs\wwww-main\morphing.md` (eine PCHIP-Kurve für `d`; ein Vorschlag).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| `gen~.gigaverb.maxpat` in `C:\Program Files\Cycling '74\Max 9\examples\gen\` | der Aufbau eines FDN in `gen~`: Leitungen, Hadamard-Matrix, Tiefpass und Gain pro Leitung (Teil 1 §9) |
| Signalsmith, „Let's Write A Reverb“ (Geraint Luff, 2021) | Diffusor, frühe Reflexionen, Modulation, Shelf |
| `learning\max-msp\noise-invertierbarkeit.md` | welche Rechnung umkehrbar ist und wie stark eine Umkehrung Fehler verstärkt |
| `learning\max-msp\fdn-1` bis `fdn-7` | die Erklärungen hinter jeder Entscheidung hier |

Was davon gelesen ist, steht in der Tabelle „Quellen“ am Ende.

**Was die Vorlagen nicht konnten und dieses Netz kann:**

- `gen~.gigaverb` mischt mit einer festen Hadamard-Matrix mal 0,5. Sie hat keinen Regler und keinen Rückwärtslauf (Teil 1 §9). Hier sind alle Winkel `d` · 45°, und das Netz läuft zurück.
- Signalsmith setzt einen festen Householder in die Schleife. Einen Weg vom Hall zum Rauschen hat sein Hall nicht. Hier führt der Regler `d` diesen Weg.

---

## Festgelegt

| Was | Wie | Erklärt in |
|---|---|---|
| ein FDN auf dem Installationsrechner | in Max, in einem `gen~` | Teil 7 §1 |
| ein Bau, viele Varianten | jede Variante ist eine Einstellung desselben Patches | Teil 5 §4 |
| **der Hadamard-Weg** | die Matrix ist ein Butterfly aus Drehungen; alle Winkel sind `d` · 45° | Teil 3 §4–5 |
| **16 Leitungen** | im Betrieb 4, 8 oder 16 | Teil 3 §4 |
| Zweck | ein Rauschteppich, siehe `teppich.md` | — |
| **zwei Netze**, seit 2026-11-29 | Netz B spielt auf den drei Genelec und läuft immer vorwärts. Im Halten kopiert Max seine 16 Leitungen in Netz A. Netz A läuft zurück, auf dem vierten Lautsprecher. | `teppich.md`, „Raum und Zeit“ |
| **Fehler in Netz A**, seit 2026-11-29 | nur beim Zurücklaufen, nur in den Teppich-Leitungen 4 bis 15, nur in den letzten Sekunden vor dem Ziel. Netz A hat einen Limiter im Kreis. | unten, „Die Fehler in Netz A“ |

### Die Fehler in Netz A

Festgelegt am 2026-11-29. Ein Fehler heißt: Der Schritt zurück passt nicht genau zum Schritt vorwärts. Alle Bausteine aus der Tabelle werden getestet, jeder mit Schalter und Stärke `ε`.

| Baustein | Der Fehler | Was man hören soll | Erklärt in |
|---|---|---|---|
| Butterfly | zurück mit `−θ + ε` statt `−θ` | Von jeder Antwort bleibt ein Rest im Rauschen. | Teil 3 §4 |
| Allpässe | Koeffizient `a + ε` statt `a` | gläsern, verwaschen | Teil 2 §3 |
| bewegte Delaylängen mit Interpolation | jedes Lesen zwischen zwei Samples ist eine Näherung | dumpfer, wie aus der Ferne | Teil 4 §13 |
| Quantisierung | weniger Bits | körnig, leise Details fehlen | `noise-invertierbarkeit.md` |
| Clipping ohne Residuum | das Abgeschnittene wird nicht aufgehoben | Laute Stellen kommen falsch zurück. | Teil 4 §9 |
| freier Zufall statt Hash bei den Vorzeichen | das Vorzeichenmuster stimmt rückwärts nicht | Der Rücklauf findet nicht zurück, es bleibt Rauschen. | Teil 4 §11 |

**Weniger Bits gibt es in der Installation nur hier**, festgelegt am 2026-12-30. Sie heißen falsche Erinnerung. Die Echos in Netz B bekommen stattdessen Aliasing, das heißt Entfernung (`teppich.md`, „Aliasing am Abgriff“).

**Warum nur kurz vor dem Ziel:** Rückwärts rechnet die Dämpfung mit `1/g` (Teil 4 §11) und verstärkt damit jeden Fehler bei jedem Umlauf. Bei 60 s Nachhallzeit wächst ein Fehler in 4 Minuten um 240 dB, in 10 s um 10 dB. Gerechnet, nicht gemessen.

---

## Vorgeschlagen, nicht bestätigt

### Die Grundregel

Der Kern bleibt verlustfrei, damit der Freeze hält. Alles, was die Energie ändert, sitzt daneben und lässt sich abschalten. Im Rückwärtslauf darf alles bleiben, was bijektiv ist. Welcher Baustein wofür taugt, zeigt Teil 4 §16.

### Der Aufbau

Das Bild dazu steht oben im Blick.

| Stufe | Was sie tut | Erklärt in |
|---|---|---|
| Tor | lässt eine Stimme ins Netz und zeichnet auf, was hineingeht | Teil 4 §15 |
| Diffusor | macht aus jedem Echo viele, ohne Fahne | Teil 2 §6 |
| Leitungen | 16 Delays als `Data` mit eigenem Zeiger | Teil 7 §2 |
| Allpässe, Vorzeichen, Körner-Tausch | lassen den Klang pro Umlauf zerfließen | Teil 2 §3, Teil 4 §10 |
| Butterfly | mischt die Leitungen, Menge nach `d` | Teil 3 §4–5 |
| Dämpfung | Nachhallzeit, abschaltbar für den Freeze | Teil 1 §7, Teil 4 §4 |
| Auskopplung | welche Leitung auf welches Genelec | Teil 4 §12 |
| Limiter | hinter der Auskopplung, nie im Kreis; nur Netz A hat einen zweiten im Kreis | — |

### Der Regler `d`

`d` steuert drei Dinge nacheinander, wie in Teil 3 §5:

| `d` | was sich bewegt |
|---|---|
| 0,0 bis 0,5 | Winkel der Drehungen, 0° → 45° |
| 0,3 bis 0,8 | Allpass-Koeffizient, 0 → 0,85 |
| 0,7 bis 1,0 | Vorzeichen-Wechsel, aus → alle 500 Samples → jedes Sample |

Die Bereiche werden mit dem Crest-Faktor kalibriert.

### Kollaps

Die Geste hat vier Zustände: **Fangen** (Tor kurz offen) → **Auflösen** (`d` steigt) → **Halten** (Freeze) → **Zurückholen** (Richtung zurück). Was man hört und was dafür gelten muss, steht in Teil 4 §12–15.

Seit dem 2026-11-29 laufen Fangen, Auflösen und Halten in Netz B. Im Halten entsteht Netz A als Kopie, und nur Netz A holt zurück. Netz B taut auf und lebt weiter. Den ganzen Ablauf zeigt `teppich.md`, „Raum und Zeit“.

### Steuerung

Alle Einträge sind Beispiele.

| Regler | Quelle | Beispiel |
|---|---|---|
| `d` | Kamera | viel Bewegung im Bild, mehr Auflösung |
| Nachhallzeit | Raummikrofon, `fluid.loudness~` | lauter Raum, kürzere Fahne |
| Verteilung auf die Leitungen | Handys | die Zahl der Handys an jedem der 12 Punkte gewichtet je eine Leitung |
| Fangen, Zurückholen | offen | eine Geste oder ein Zeitplan |
| Tor für einen Fang vom Raummikrofon | Raum-Anteil aus `kommunikation.md` | über der Schwelle öffnet sich das Tor für einen Atemzug. Kein Beispiel, festgelegt am 2026-10-15. |

Wie Tor, Limiter, Lautheitskompensation und `d` in jedem Raum stabil bleiben und zwischen Arbeitspunkten wandern, steht seit dem 2026-12-01 in `arbeitspunkte.md`.

### Reihenfolge des Baus

Die Reihenfolge des Baus steht seit dem 2026-11-30 in `zaehlen\wwww-ausstellung\REIHENFOLGE.md`, Abschnitt „FDN“ (`C\CLAUDE.md`, Regel 15).

---

## Was für den Bau gilt

- **Dämpfung und Färbung außerhalb des Kerns sind Schalter.** Für den Freeze werden sie umgangen, nicht auf fast null gestellt.
- **Zwischen Matrizen wird nie überblendet**, nur Winkel (Teil 3 §2).
- **Das Raummikrofon geht nur in Fängen durchs Tor ins Netz**, einen Atemzug lang, nie laufend (`kommunikation.md`, „Das Raummikrofon“).
- **Der Limiter steht hinter der Auskopplung.** Nur Netz A hat zusätzlich einen im Kreis, denn es muss nicht exakt sein.
- **Netz B rechnet nie zurück.** Fehler gibt es nur in Netz A, siehe „Die Fehler in Netz A“.
- **Die Einspeisung von Netz A in Netz B wird aufgezeichnet**, wie alles, was durchs Tor geht. Sonst läuft der nächste Kollaps nicht exakt zurück.

## Bewusst nicht drin

| Draußen | Warum |
|---|---|
| `tanh` mit naiver Umkehrung als Fehler in Netz A | Die Umkehrung verstärkt Fehler stark und kann den Pegel explodieren lassen (`noise-invertierbarkeit.md` §2). Am 2026-11-29 entschieden. |
| die Matrix überblenden | in der Mitte des Reglers verschwindet die Hälfte der Energie (Teil 3 §2) |
| `N` = 12 mit Drehungen in Runden | am 2026-09-28 für den Hadamard-Weg verworfen; die 12 Punkte wirken über die Verteilung auf die Leitungen |
| Bau in MSP mit `tapin~`, `tapout~` und `matrix~` | Teil 7 §1 |
| `mc.gen~` mit einer Instanz pro Leitung | Teil 7 §1 |

## Was offen ist

- **Wer Fangen und Zurückholen auslöst:** eine Geste, ein Zeitplan oder beides. „Zeit drehen“ ist in `specs\wwww-handy\steuerung.md` schon abgelehnt, das Drehen gehört dort Parameter 3.
- **Welche Varianten die Installation zeigt und wann sie wechseln.**
- **Ob `Data` in `gen~` 64 Bit speichert.** Davon hängt ab, wie genau der Rückwärtslauf ist.
- **Ob `gen~` bitweise Operatoren hat.** Das Integer-Netz braucht sie für XOR mit einem Schlüssel. Ein einzelnes Bit lässt sich auch ohne sie umkehren, mit der Formel aus `artefakte-digital.md`, „Bits schalten“.
- **Ob `gen~` im Runtime-Modus läuft**, offen in `specs\mac-mini\konzept.md`.

## Quellen

| Quelle | Wofür | Stand |
|---|---|---|
| Signalsmith, „Let's Write A Reverb“ (Geraint Luff, 2021) | Diffusionsschritt, Householder in der Schleife, frühe Reflexionen, Modulation, Shelf | gelesen, PDF in `zaehlen\quellen\scans\mathe\` |
| `learning\max-msp\noise-invertierbarkeit.md` mit dem Chat vom 20.09.2026 in `specs\wwww-handy\raw\20260808 infos allgemein.md` | Umkehrbarkeit, Freeze, Rauschen | gelesen |
| `gen~.gigaverb.maxpat` in `C:\Program Files\Cycling '74\Max 9\examples\gen\` | ein fertiges FDN in `gen~` (Teil 1 §9) | geöffnet, Verbindungen verfolgt |
| arXiv 2210.14015, Bharath u. a., „Design of Discrete-time Matrix All-Pass Filters Using Subspace Nevanlinna Pick Interpolation“ | frequenzabhängige orthogonale Matrizen nach Maß | Abstract gelesen |
| `ccrma.stanford.edu/~jos/pasp/Feedback_Delay_Networks_FDN.html` | FDN, unitäre Matrix | aus Überlegung 1, nicht gelesen |
| `ccrma.stanford.edu/~jos/smith-nam/Householder_Feedback_Matrix.html` | Householder mit Permutation | aus Überlegung 1, nicht gelesen |
| `minhdo.ece.illinois.edu/publications/special_cayley.pdf` | paraunitäre Matrizen, Cayley | aus Überlegung 1, nicht gelesen; die Formel aus dem Gedächtnis |
| UA Opal, ADPTR Utopia | Vorbilder für Morphing | nicht angesehen |
| Schroeder 1962; Stautner und Puckette 1982; Jot 1991; Gerzon 1976; Gardner; Dattorro 1997; Schlecht und Habets; Das und Abel | die Topologien in Teil 5 | aus dem Gedächtnis genannt, nicht nachgelesen |
