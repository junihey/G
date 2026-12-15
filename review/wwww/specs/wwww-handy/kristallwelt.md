---
tags: [spec, wwww-handy, kristallwelt, threejs-wegkurven-funken]
created: 2026-12-15
topic: 'Das Formenkonzept der Skizze Wegkurven-Funken nach Ziegler: alle Kristallformen als Orte einer Karte, sechs Stufen der Metamorphose mit je eigenen Reglern, ein Kristallweg als Schleife durch alle sieben Systeme, und was sich am heutigen Bau dafuer aendert'
verification: 'Gelesen: Ziegler, Geometrische Kristallmorphologie auf projektiver Grundlage (1999), ganz, mit den Figuren als Bild; Ziegler, Morphologie von Kristallformen und symmetrischen Polyedern (1998), nur Abschnitte 5.1 bis 5.7 und die Figuren 5.26 bis 5.36. Die Naehte zwischen den kubischen Gruppen stehen in 1998, Abschnitt 5.6. Die Fahrt zwischen den Kristallsystemen ueber die Metrik des Achsenkreuzes, die Gegenstroemung der Funken und der Kristallweg sind Vorschlaege von Claude, nicht aus dem Buch. Einzelne Regler und Schleife vom Nutzer am 2026-12-15 gewuenscht. Vier Entscheidungen vom Nutzer am 2026-12-15 getroffen, siehe Abschnitt Entschieden. Nichts gebaut.'
---

# Kristallwelt — das Formenkonzept von Wegkurven-Funken

Stand 2026-12-15. **Nichts davon ist gebaut.**

> [!abstract] Jede Form ist ein Ort, die Metamorphose ist eine Reise
> Würfel, Tetraeder, Rhomboeder und Sechseckprisma sind keine Einträge einer Liste, sondern Orte auf einer Karte aller Kristallformen. Eine Reise wechselt die Symmetriegruppe nur an einer Naht, wo beide Gruppen dieselbe Form erzeugen; so bricht die Form nie ab. Der Kristallweg fährt diese Reise als Schleife durch alle sieben Kristallsysteme, und jede Stufe hat daneben ihren eigenen Regler.
>
> ```mermaid
> flowchart TD
>   K["kubisch<br/>Würfel"] -->|"4-Achse strecken"| T[tetragonal]
>   T -->|"zweite Achse"| O[orthorhombisch]
>   O -->|"eine Achse kippen"| M[monoklin]
>   M -->|"alle kippen"| TK[triklin]
>   TK -->|"a = b = c<br/>α = β = γ"| TR[trigonal]
>   TR <-->|"Naht: Sechseck-<br/>Dipyramide"| H[hexagonal]
>   TR -->|"Winkel → 90°"| K
>   K <-.->|"Naht: Pyritoeder"| I["Ikosaedersystem<br/>Dodekaeder"]
> ```

^blick

**Was hier steht:** welche Formen die Skizze `zaehlen\threejs-wegkurven-funken` zeigen soll, wie sie ineinander übergehen, mit welchen Reglern, und was am heutigen Bau dafür geändert wird.

**Was hier nicht steht:** wie Symmetriegruppe, Lagetypendreieck, Punkt- und Flächenform heute gerechnet werden. Das erklärt `C\learning\threejs\projektive-verwandlungen.md`, Abschnitt 19. Er wird nachgezogen, wenn gebaut ist.

**Verwandt:** `zaehlen\threejs-wegkurven-funken\README.md` (Bedienung, „Was offen ist“, Punkt F19), `zaehlen\three-bausteine\projektiv\` (Matrizen und Wegkurven, auf denen alles aufsetzt).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| Ziegler 1999, *Geometrische Kristallmorphologie auf projektiver Grundlage*, `zaehlen\quellen\scans\mathe\Ziegler_Kristallmorphologie_1999-ocr.pdf` | die Formmetamorphose im gerundeten Dreieck (Figur 6), die 47 einfachen Formen (Figur 7), das Kombinationsdreieck (Figur 8), Verzerrung, Tracht und Habitus, die harmonische Grundfigur in der Fernebene (Figur 11), das Möbiusgitter (Figur 13), Morphogenese und Strukturgenese als Gegenpaar (Kasten 9, Abschnitt 8) |
| Ziegler 1998, *Morphologie von Kristallformen und symmetrischen Polyedern*, Abschnitte 5.1 bis 5.7, gleicher Ordner | die sieben Lagetypen, die Nähte zwischen den fünf kubischen Gruppen und zum Ikosaedersystem (Figur 5.35), Kombinationsreihendreieck und Dualformendreieck (5.7), die Diedersysteme bis zum n-Eck (5.6) |
| Steiner, zitiert in Ziegler 1999, Anhang A | die Strömungen aus dem Umkreis, die sich im Kristall begegnen (13.8.1924); die Kugel als Synthese aller polyedrischen Formen (7.3.1920) |
| die Skizze selbst, Abschnitte 5, 8, 11 und 12 von `index.html` | Gruppen aus Erzeugern (`closure`), das wandernde Lagetypendreieck, Wegkurven, Homologie, Polarität, Zeichnen durchs Unendliche |

**Was die Vorlagen falsch machen oder offen lassen:**

- **Die Skizze stellt das Ikosaeder gleichrangig neben den Würfel.** Bei Ziegler liegt es jenseits der Kristallwelt. Man erreicht es nur über das Pyritoeder beim goldenen Schnitt, und der ist nicht rational.
- **Die Skizze baut die Flächenform als Polarkörper der Punkthülle.** Kombinationen, Verzerrungen und offene Formen lassen sich so nicht bauen.
- **Ziegler zeigt die Metamorphose nur innerhalb eines Systems und als Standbilder.** Wie man von einem System ins andere fährt, steht nicht im Buch. Der Weg über die Metrik des Achsenkreuzes unten ist ein Vorschlag.

---

## Die Karte und ihre Nähte

Jede einfache Form ist ein Punkt in einem Lagetypendreieck. Die Ecken I, II und III sind feste Formen, die Seiten IV, V und VI einfach veränderliche, das Innere VII zweifach veränderliche. Beim Würfelsystem gilt:

- I = Würfel
- II = Oktaeder
- III = Rhombendodekaeder
- IV = Deltoid-24flächner, zwischen I und II
- V = Pyramidenoktaeder, zwischen II und III
- VI = Pyramidenwürfel, zwischen III und I

Jede Untergruppe hat ihr eigenes Dreieck. **Eine Naht ist ein Ort, an dem zwei Gruppen dieselbe Form erzeugen.** Dort darf die Reise die Gruppe wechseln. Aus Ziegler 1998, 5.6:

| Gruppe | Naht zur vollen Würfelgruppe | Beispiel einer Reise |
|---|---|---|
| Oktaederdrehgruppe (enantiomorph) | der ganze Rand | Pyramidenoktaeder → ins Innere → Pentagonikositetraeder, rechts oder links |
| Tetraedergruppe mit Spiegeln (hemimorph) | Seite VI und die Ecken I, III | Würfel → Pyramidenwürfel → Wechsel → Hexakistetraeder → Tetraeder |
| Pyritgruppe (paramorph) | Seiten IV, V und die Ecken I, II, III | Würfel → Pyritoeder → beim goldenen Schnitt das reguläre Dodekaeder → Ikosaedersystem |
| Tetraederdrehgruppe (Tetartoedrie) | nur die Ecken I und III | über die Pyritgruppe oder die Tetraedergruppe mit Spiegeln |

**Die anderen Systeme erreicht man über das Achsenkreuz.** Eine Fläche behält ihre Indizes (hkl), während sich Längen und Winkel der Achsen ändern. Aus einem Würfel wird so ein Quader, aus dem Oktaeder eine tetragonale Dipyramide. Die Gruppe verliert dabei Symmetrien und wird zu der Gruppe, die zum neuen Achsenkreuz passt. Das ist eine affine Verwandlung, also eine projektive, die die Fernebene festhält.

**Am Rand der Kristallwelt** liegen zwei Grenzgänge:

- **zum Ikosaeder:** über das Pyritoeder, siehe oben.
- **zum Kreis und zur Kugel:** Die Diedersysteme haben ebene n-Ecke als Punktformen. Wächst n, wird das n-Eck zum Kreis und die Dipyramide zur Doppelkegelfläche. Mit allen Achsen zugleich wird daraus die Kugel.

---

## Die sechs Stufen

| Stufe | Was sich bewegt | Regler |
|---|---|---|
| 1 · Lage | der erzeugende Punkt im Dreieck der jeweiligen Gruppe | Ziehfeld wie heute, „Wandern“ an oder aus |
| 2 · Klasse | die Gruppe, also Holoedrie, Hemiedrie oder Tetartoedrie | Auswahl. Steht der Punkt nicht auf einer Naht, gleitet er erst zur nächsten und wechselt dort. |
| 3 · System | das Achsenkreuz: drei Längen a : b : c und drei Winkel α, β, γ | ein Regler „System“, der durch die sieben Systeme fährt. Darunter, aufklappbar, die sechs Werte einzeln. |
| 4 · Grenzgang | n bei den Diedersystemen, der goldene Schnitt beim Pyritoeder | Regler „n“ von 2 bis 48, am rechten Ende „∞“ |
| 5 · Kombination | wie weit zwei oder drei Formen einander abstumpfen | ein zweites Ziehfeld, das Kombinationsdreieck. Seine Ecken sind die drei festen Formen der Gruppe. |
| 6 · Verzerrung | jede Fläche wandert für sich parallel, die Winkel bleiben | Regler „Verzerrung“ von 0 bis 1, Knopf „neu würfeln“. Die unverzerrte Gestalt bleibt als Umriss stehen. |

**Dazu zwei Schalter:**

- **Art: Polyeder oder Kristall.** Als Polyeder gleitet der Punkt stetig. Als Kristall springt er nur zwischen Lagen mit kleinen ganzen Indizes. Der Regler „Schritte“ (1 bis 6) legt fest, wie klein die Indizes sein müssen. Steht der Kristallweg auf „läuft“, springt dann auch der Weg.
- **Offene Formen: zeigen oder schließen.** Ein Prisma ist eine Pyramide, deren Spitze in der Fernebene liegt. Gezeigt wird es durchs Unendliche, wie die Skizze heute schon Strecken zeichnet. Geschlossen wird es mit dem Pinakoid derselben Gruppe.

---

## Der Kristallweg

**Er fährt die Stufen 1 bis 3 als eine Schleife**, so wie μ die Fetzen im Siegel-Zyklus fährt. Eine Phase p läuft von 0 bis 1, dann beginnt sie von vorn. Die Regler der einzelnen Stufen bewegen sich dabei sichtbar mit. Greift man einen davon, schaltet der Kristallweg auf „von Hand“.

Der Schalter hat drei Stellungen wie beim Siegel-Zyklus:

- **frei:** Die Regler gelten einzeln, und es gibt kein p.
- **von Hand:** ein Regler p.
- **läuft:** p fährt im Kreis. Der Regler „Dauer“ gilt für einen Umlauf, Start 120 s.

| p | Station | Was geschieht |
|---|---|---|
| 0 | kubisch: Würfel | Start, Lage in Ecke I |
| 0,05 | kubisch, Pyritgruppe | entlang VI zum Pyritoeder. Kulmination: das reguläre Dodekaeder und kurz das Ikosaedersystem. Zurück zum Würfel. |
| 0,15 | kubisch, Tetraedergruppe mit Spiegeln | über den Pyramidenwürfel zum Tetraeder und zurück |
| 0,25 | kubisch: Oktaeder | Lage wandert von I nach II |
| 0,32 | tetragonal | c wächst: tetragonale Dipyramide |
| 0,40 | orthorhombisch | b wächst mit: rhombische Dipyramide |
| 0,50 | monoklin | β kippt: die Dipyramide zerfällt in zwei Prismen |
| 0,60 | triklin | auch α und γ kippen: vier Pinakoidpaare |
| 0,70 | trigonal | Längen werden gleich, Winkel gleich, nicht 90°: Rhomboeder |
| 0,78 | hexagonal | Lage zur Sechseck-Dipyramide, Wechsel in die hexagonale Gruppe. Kulmination: die dihexagonale Dipyramide. Zurück über dieselbe Naht. |
| 0,92 | trigonal → kubisch | Winkel gehen auf 90°, Lage zurück nach I: Würfel |

**Kristallweg und Siegel-Zyklus laufen unabhängig**, jeder mit eigener Dauer. Ein Schalter „Kopplung“ verbindet sie:

- **aus:** Ändert sich die Form, während Fetzen auf ihren Flächen liegen, verteilt die Umhüllung sie sofort neu.
- **an:** Der Kristallweg wechselt die Station nur bei μ über 1, während die Fetzen draußen fahren. Bei μ unter 1 steht die Form still, und die Umhüllung reißt nie.

---

## Fernebene, Gitter und Funken

**Die Fernebene zeigt das Symmetriegerüst.** Die Achsen des Kristalls treffen die Fernebene in den Punkten der harmonischen Grundfigur:

- die 4-zähligen in den drei Nebenecken,
- die 3-zähligen in den vier Ecken,
- die 2-zähligen in den sechs Seitenpunkten.

Die Symmetrieebenen treffen sie in den Geraden der Figur. Der Regler „Schritte“ setzt die Figur zum Möbiusnetz fort. Jede neue Gerade ist eine neue erlaubte Flächenrichtung, und im selben Takt erscheint sie am Kristall. Das ist Zieglers Morphogenese: Die Form kommt aus dem Umkreis.

**Das Gitter wächst von innen.** Ein Würfelgitter, gebrochen durch die Homologie der Skizze, ist ein Möbiusgitter. Es wächst Punkt für Punkt vom Mittelpunkt aus, das ist die Strukturgenese. Ein Regler „Genese“ mischt die beiden Arten:

- links nur Ebenen aus dem Umkreis,
- rechts nur Punkte von innen,
- in der Mitte beide; sie treffen sich in der Haut des Kristalls.

Die Polarität, die die Skizze schon hat, macht aus jeder Schar von Netzebenen einen Punkt des reziproken Gitters.

**Die Funken kommen auch aus dem Umkreis.** Heute läuft jeder Funke auf seiner Wegkurve von einer Ecke des Körpers nach außen, zu den festen Punkten der Kurvenschar. Steht „Streuung“ auf 0, liegen diese Punkte genau auf den Fernpunkten der 4-zähligen Achsen, also in den Nebenecken der harmonischen Grundfigur. Neu ist ein Schalter „Richtung“:

| Stellung | Funke |
|---|---|
| aus dem Körper | wie heute |
| aus dem Umkreis | dieselbe Kurve, rückwärts: Er beginnt am Fernpunkt und endet an seinem Anker auf dem Körper. |
| beides | je zur Hälfte, Strömung und Gegenströmung begegnen sich in der Haut des Kristalls |

Beim Bahnwechsel der Fetzen zählen nur Funken aus dem Körper als Begegnung.

Die festen Punkte dürfen zusätzlich auf die 3- und 2-zähligen Achsen des jeweiligen Kristalls gelegt werden, nicht nur auf die drei Koordinatenachsen.

---

## Was sich am heutigen Bau ändert

| Abschnitt in `index.html` | Änderung |
|---|---|
| 4 · Formen | Würfel, Oktaeder, Tetraeder, Dodekaeder und Ikosaeder kommen aus der Kristallwelt. Dreieck, Quadrat, Fünfeck und Kreis sind ebene Punktformen der Diedersysteme. Die Auswahl „Form“ bleibt als Abkürzung zu diesen Orten. Die Lemniskate bleibt, wie sie ist. |
| 5 · Kristall | wandert in einen neuen Baustein `zaehlen\three-bausteine\kristallwelt\`: alle 32 Klassen, die Ikosaedergruppen, Diedergruppen mit n, das Achsenkreuz, die Nähte. Gebaut wird über die Pole der Flächen, die Hülle ist also ein Schnitt von Halbräumen statt der Polare einer Punkthülle. So gehen Kombination, Verzerrung und offene Formen. |
| 7 · Szene | die Fernebene zeigt harmonische Grundfigur und Möbiusnetz |
| 8 · Funken | Schalter „Richtung“; feste Punkte wahlweise auf allen Symmetrieachsen |
| 9 · Knick, 10 · Kongruenz | unverändert |
| 11 · Körper | Homologie, Elation und Polarität bleiben und wirken auf das Ergebnis. Neu: das Gitter. |
| 11b · Fetzen | Ein Anker ist heute die Nummer einer Ecke. Ändert sich die Zahl der Ecken, zieht er auf die nächstgelegene Ecke um. Ändert sich die Zahl der Flächen, verteilt die Umhüllung die Fetzen neu. |
| Wolken | unverändert |
| 12 · Lagetypendreieck | wird zur Formenkarte: das Dreieck der aktuellen Gruppe mit markierten Nähten, darunter das Kombinationsdreieck |
| 13 · Oberfläche | die Regler oben; Einstiege `#kristallweg`, `#tetraeder`, `#grenzgang`, `#genese` |
| 14 · Lauf | p des Kristallwegs wie μ des Siegels |

---

## Entschieden am 2026-12-15

| Nr. | Frage | Entscheidung |
|---|---|---|
| 1 | Womit fängt der Bau an? | mit dem Baustein `three-bausteine\kristallwelt\`: Halbraumschnitt, die fünf kubischen Gruppen und ihre Nähte. Danach Achsenkreuz, Kombination und Verzerrung, Fetzen, Kristallweg, Fernebene und Gitter, Funken. |
| 2 | Zählen Funken aus dem Umkreis beim Bahnwechsel der Fetzen? | nein. Nur Funken aus dem Körper zählen als Begegnung, der Bahnwechsel bleibt, wie er abgenommen ist. |
| 3 | Kristallweg und Siegel-Zyklus | unabhängig, jeder mit eigener Dauer. Ein Schalter „Kopplung“ verbindet sie, siehe „Der Kristallweg“. |
| 4 | Klang | nicht in diesem Bau. Die Skizze bleibt stumm. |

## Offen

- **Klang.** Nahtwechsel, Grenzgang und Einrasten auf eine rationale Lage wären Anlässe für Klang. Das ist ein eigenes Thema für eine eigene Sitzung.
