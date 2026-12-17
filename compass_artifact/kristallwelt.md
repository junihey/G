---
tags: [learning, threejs, kristallwelt]
created: 2026-12-16
topic: 'Die Form Kristall der Skizze Wegkurven-Funken von Grund auf: Symmetrie, Pol, Schnitt von Halbräumen, Lagetypendreieck, Klassen und Nähte, Familien, Achsenkreuz, Kombination, Verzerrung, Art Kristall, offene Formen, Fernebene und Gitter, Kristallweg, mit jedem Regler der Leiste'
verification: 'extern -- Kristallmorphologie gibt es ohne diesen Vault; per Hand gegen zaehlen\three-bausteine\kristallwelt\kristallwelt.js und zaehlen\threejs-wegkurven-funken\index.html (Commit 9675fde) geprüft, Zahlen aus node test.mjs'
---

# Die Kristallwelt in Wegkurven-Funken

Diese Datei erklärt die Form **Kristall** der Skizze `zaehlen\threejs-wegkurven-funken`: wie aus einer Symmetrie und einem Punkt ein Körper wird, und was jeder Regler der Kristall-Leiste daran ändert. Die Leiste erscheint, wenn unter „Form“ der Eintrag „Kristall (Lagetypendreieck)“ gewählt ist.

**Wie du sie liest:** von oben nach unten. Abschnitt 1 bis 4 bauen die Grundlage, ab Abschnitt 5 kommt je ein Regler oder eine Gruppe von Reglern dran, in der Reihenfolge, in der sie aufeinander aufbauen. Jeder dieser Abschnitte endet mit einem Kasten „In der Leiste“, der sagt, wie der Regler heißt, was er kann und wo er beim Start steht.

**Was hier nicht steht:** Punkte, Fernpunkte, Matrizen und die Polarität an der Kugel. Das erklärt `learning\threejs\projektive-verwandlungen.md`, Abschnitte 1 bis 6 und 16; diese Datei setzt sie voraus und verweist mit „PV“ und der Nummer dorthin. Ebenso fehlen die Gründe, warum die Kristallwelt so gebaut ist; sie stehen in der Spec `C\specs\wwww-handy\kristallwelt.md`.

---

## 1 · Was ein Kristall hier ist

Ein Kristall ist ein Körper aus ebenen Flächen. Ob Würfel, Oktaeder oder Rhomboeder: Jede Fläche ist ein Stück einer Ebene, und der Körper ist der Raum, den diese Ebenen einschließen.

Die Skizze speichert deshalb keine Liste von Ecken. Sie speichert, **welche Ebenen** der Körper hat, und rechnet die Ecken daraus. Die Ebenen wiederum entstehen aus zwei Angaben: einer **Symmetrie** und einem einzigen **Punkt**. Wie, zeigen die nächsten drei Abschnitte.

Die Rechnung steht im Baustein `kristallwelt`, einer Datei ohne three.js: `zaehlen\three-bausteine\kristallwelt\kristallwelt.js`. Die Skizze trägt eine Kopie davon in ihrem Ordner `kristallwelt\`. Im Folgenden heißt die Datei kurz **der Baustein**.

## 2 · Symmetrie und Gruppe

Eine **Symmetrie** eines Körpers ist eine Drehung oder Spiegelung, nach der er wieder genauso daliegt. Der Würfel hat drei Sorten von Drehachsen:

| Achse | Anzahl | Drehungen | Zähligkeit |
|---|---|---|---|
| durch zwei gegenüberliegende Flächenmitten | 3 | um 90°, 180°, 270° | 4-zählig |
| durch zwei gegenüberliegende Ecken | 4 | um 120°, 240° | 3-zählig |
| durch zwei gegenüberliegende Kantenmitten | 6 | um 180° | 2-zählig |

Die **Zähligkeit** sagt, wie oft man um die Achse drehen kann, bis man wieder am Anfang ist. Zusammen mit dem Stillstehen sind das 24 Drehungen. Nimmt man zu jeder Drehung ihr Spiegelbild durch die Mitte dazu, sind es 48 Symmetrien.

Alle Symmetrien zusammen heißen eine **Gruppe**: Zwei Symmetrien hintereinander ergeben wieder eine. Jede Symmetrie ist eine 3×3-Matrix (PV 6). Der Baustein braucht deshalb nur wenige **Erzeuger**, etwa die Vierteldrehung um die z-Achse und die Dritteldrehung um die Raumdiagonale. Die Funktion `erzeuge` multipliziert sie so lange miteinander, bis keine neue Matrix mehr herauskommt.

## 3 · Pol, Bahn und Ebene

Nimm eine Richtung, einen Pfeil von der Mitte aus mit Länge 1. Er heißt **Pol**. Wende alle Symmetrien der Gruppe auf ihn an: Heraus kommen bis zu 48 Pfeile, die **Bahn** des Pols. Liegt der Pol auf einer Drehachse oder in einer Spiegelebene, fallen Bilder zusammen, und die Bahn wird kleiner. Ein Pol auf der 4-zähligen Achse $(0, 0, 1)$ hat nur 6 Bilder: $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$, $(0, 0, \pm 1)$.

Zu jedem Pfeil $n$ der Bahn gehört die Ebene, die senkrecht auf ihm steht, im Abstand $d$ von der Mitte:

$$n \cdot x = d$$

Diese Ebenen sind die Flächen. Die 6 Pfeile von oben ergeben die Ebenen $x = \pm 1$, $y = \pm 1$, $z = \pm 1$: einen Würfel. Eine solche Menge von Ebenen aus einer Bahn heißt eine **Form**. Im Baustein macht `ebenenDerForm` aus Gruppe und Pol die Ebenen, als Liste von `{ n, d }`.

## 4 · Der Körper als Schnitt von Halbräumen

Jede Ebene teilt den Raum in zwei Hälften. Der **Halbraum** ist die Hälfte auf der Seite der Mitte, also alle Punkte mit $n \cdot x \le d$. Der Körper ist das, was in allen Halbräumen zugleich liegt, ihr **Schnitt**.

Gerechnet wird das Fläche für Fläche (`koerper` im Baustein). Jede Ebene beginnt als riesiges Quadrat, 20 Millionen Einheiten breit. Dann schneidet jede andere Ebene davon weg, was auf ihrer äußeren Seite liegt. Übrig bleibt genau die Fläche des Körpers, ihre Ecken schon im Kreis geordnet. Eine Ebene, von der nichts übrig bleibt, ist keine Fläche.

Bleibt eine Ecke sehr weit draußen übrig, weiter als 10 000 Einheiten, dann schließen die Ebenen in dieser Richtung nichts ein. Der Baustein macht aus ihr einen **Fernpunkt** mit $w = 0$ (PV 3 und 5), eine Ecke im Unendlichen. Abschnitt 14 kommt darauf zurück.

Das Ergebnis hat drei Listen: `ecken` (homogene Punkte $[x, y, z, w]$), `flaechen` (jede mit ihrer Ebene und ihren Ecken als Ring `ids`) und `kanten`. Die Skizze macht daraus in `ausKristall` ihren Körper `B`, auf den Verwandlung, Funken und Fetzen wirken wie auf jeden anderen.

---

## 5 · Die Formenkarte: das Lagetypendreieck

Alle 48 Symmetrien zusammen zerschneiden die Kugel der Richtungen in 48 gleiche Dreiecke. Jedes hat eine Ecke auf einer 4-zähligen, eine auf einer 3-zähligen und eine auf einer 2-zähligen Achse. Ein einziges Dreieck genügt: Jeder Pol ist das Bild eines Pols darin. Ziegler nennt es das **Lagetypendreieck**. Seine Ecken sind die Richtungen $(0, 0, 1)$, $(1, 1, 1)$ und $(1, 0, 1)$, auf Länge 1 gebracht.

Ein Punkt im Dreieck wird mit drei Zahlen angegeben, die zusammen 1 ergeben: wie viel von jeder Ecke in ihm steckt. Sie heißen **baryzentrische Koordinaten**, im Code `bary`. $[1, 0, 0]$ ist die erste Ecke, $[\tfrac12, \tfrac12, 0]$ die Mitte der ersten Seite. `pol` macht daraus den Pol.

Ziegler gibt den sieben Teilen des Dreiecks Nummern, die **Orte**:

| Ort | Lage | Form der vollen Würfelgruppe | Flächen |
|---|---|---|---|
| I | Ecke, 4-zählig | Würfel | 6 |
| II | Ecke, 3-zählig | Oktaeder | 8 |
| III | Ecke, 2-zählig | Rhombendodekaeder | 12 |
| IV | Seite zwischen I und II | Deltoid-24flächner | 24 |
| V | Seite zwischen II und III | Pyramidenoktaeder | 24 |
| VI | Seite zwischen III und I | Pyramidenwürfel | 24 |
| VII | Inneres | Hexakisoktaeder | 48 |

Innerhalb eines Ortes bleibt die Form dieselbe, nur ihre Maße ändern sich. Wandert der Pol vom Inneren an eine Seite, schrumpfen Kanten auf null, und der Körper wird zur Form der Seite.

> **In der Leiste:** Das Dreieck unter „Der Punkt erzeugt“ ist die **Formenkarte**. Seine Ecken tragen Ort und Zähligkeit, etwa „I · 4-zählig“. Der blaue Punkt ist der Pol; ziehen setzt ihn. **„Punkt wandert von selbst“** (Start an) lässt ihn langsam durchs Dreieck gleiten, mit dem Regler „Tempo“; wer zieht, schaltet das Wandern aus. Unter dem Dreieck steht, wo der Punkt ist und welche Form er erzeugt, etwa „Inneres VII: Hexakisoktaeder. volle Würfelgruppe (Holoedrie), System kubisch“.

## 6 · Flächenform und Punktform

Bisher war jeder Pfeil der Bahn eine Ebene. Man kann ihn auch als **Ecke** nehmen: Der Körper ist dann die straffe Haut um alle Bahnpunkte. Das ist der Polarkörper der Flächenform (PV 16): Jede Ecke der Flächenform wird zu einer Ebene. Aus dem Würfel wird so das Oktaeder, aus dem Hexakisoktaeder ein Körper vom Typ des Kuboktaederstumpfs. Der Baustein rechnet das in `punktform`.

> **In der Leiste:** **„Der Punkt erzeugt“** mit „Flächen (Flächenform)“ (Start) und „Ecken (Punktform)“. Alle Namen in der Formenkarte gelten für die Flächenform.

## 7 · Klassen und Nähte

Nimmt man nur einen Teil der 48 Symmetrien, der für sich wieder eine Gruppe ist, eine **Untergruppe**, dann hat die Bahn weniger Pfeile, und andere Formen entstehen. Ziegler unterscheidet beim Würfel fünf solche **Klassen**:

| Klasse | Symmetrien | Art | Form im Inneren VII |
|---|---|---|---|
| volle Würfelgruppe | 48 | Holoedrie | Hexakisoktaeder, 48 Flächen |
| Oktaederdrehgruppe | 24, nur Drehungen | enantiomorph | Pentagonikositetraeder, 24 |
| Tetraedergruppe mit Spiegeln | 24 | hemimorph | Hexakistetraeder, 24 |
| Pyritgruppe | 24 | paramorph | Disdodekaeder, 24 |
| Tetraederdrehgruppe | 12 | Tetartoedrie | Tetartoid, 12 |

Auch an den Rändern weichen die Formen ab: Am Ort II erzeugt die Tetraedergruppe statt des Oktaeders ein Tetraeder, am Ort VI die Pyritgruppe statt des Pyramidenwürfels ein Pyritoeder.

An manchen Orten aber erzeugen eine Untergruppe und die volle Gruppe genau dieselben Ebenen. So ein Ort heißt **Naht**:

| Klasse | Nähte zur vollen Würfelgruppe |
|---|---|
| Oktaederdrehgruppe | der ganze Rand |
| Tetraedergruppe mit Spiegeln | Seite VI und die Ecken I, III |
| Pyritgruppe | Seiten IV, V und die Ecken I, II, III |
| Tetraederdrehgruppe | nur die Ecken I und III |

Eine Naht ist der einzige Ort, an dem die Klasse wechseln kann, ohne dass die Form springt. Der Baustein prüft das, indem er beide Bahnen rechnet und die Ebenen vergleicht (`aufNaht`).

> **In der Leiste:** **„Klasse“** zeigt die Klassen der aktuellen Familie. Beim Start: „volle Würfelgruppe“. Ist eine andere gewählt, zeichnet die Formenkarte ihre Nähte grün und dick: Seiten als Balken, Ecken als Punkte. Steht der Punkt beim Wechsel nicht auf einer Naht, **gleitet er erst zur nächsten** und wechselt dort; das dauert gut eine Sekunde. Wer währenddessen das Dreieck greift, bricht das Gleiten ab.

## 8 · Familien

Nicht jeder Kristall hat die Symmetrien des Würfels. Die Skizze kennt vier **Familien**, jede mit eigenem Lagetypendreieck und eigenen Klassen:

| Familie | Achsen im Dreieck | Klassen | Beispiele |
|---|---|---|---|
| kubisch | 4-, 3-, 2-zählig | die fünf aus Abschnitt 7 | Würfel, Oktaeder, Tetraeder |
| hexagonal | 6-, 2-, 2-zählig | hexagonale Holoedrie (24), trigonale Holoedrie (12) | Sechseck-Dipyramide, Rhomboeder, Skalenoeder |
| Dieder n | n-, 2-, 2-zählig | eine, mit 4n Symmetrien | n-Eck-Dipyramide, n-Eck-Prisma |
| Ikosaeder | 5-, 3-, 2-zählig | volle Ikosaedergruppe (120), Ikosaederdrehgruppe (60) | reguläres Dodekaeder, Ikosaeder |

Die hexagonale Familie liegt um die Raumdiagonale $(1, 1, 1)$ des Würfels. Dadurch erzeugt die trigonale Klasse am Pol $(0, 0, 1)$ dieselben Ebenen wie die volle Würfelgruppe am Würfel, sobald das Achsenkreuz schief steht (Abschnitt 9): das **Rhomboeder**. Das ist die Naht zwischen beiden Familien. Innerhalb der hexagonalen Familie ist die Seite zwischen 6- und erster 2-zähliger Achse die Naht zwischen trigonal und hexagonal: die **Sechseck-Dipyramide**.

Zum Ikosaeder führt ein **Grenzgang**: Auf Seite VI erzeugt die Pyritgruppe Pyritoeder. Bei dem Pol, dessen Koordinaten im goldenen Schnitt $\varphi = (1 + \sqrt 5)/2$ stehen, $(1, 0, \varphi)$, sind alle zwölf Fünfecke gleich: das **reguläre Dodekaeder**. Dort erzeugt auch die Ikosaedergruppe dieselben Ebenen. Weil $\varphi$ keine ganze Zahl ist, kommt kein Kristall in der Natur dorthin; das Ikosaedersystem liegt jenseits der Kristalle.

Die Diedersysteme haben keine Naht zu den anderen. Man erreicht sie über den Regler „Grenzgang n“ (Abschnitt 10).

> **In der Leiste:** **„Familie“** mit kubisch (Start), hexagonal, Dieder n und Ikosaeder. Ein Wechsel ist ein kleiner Plan aus Schritten, die nacheinander ablaufen. Von kubisch zum Ikosaeder: Klasse auf Pyritgruppe, zum Dodekaeder-Pol gleiten, Familie wechseln. Von kubisch zu hexagonal: volle Würfelgruppe, zum Würfel gleiten, das Achsenkreuz auf trigonal fahren, Familie wechseln. Zurück jeweils umgekehrt. Zu und von Dieder n wird ohne Naht gewechselt, der Punkt behält seine Lage im Dreieck.

## 9 · Das Achsenkreuz und die sieben Systeme

Ein Kristall hat drei Achsen mit den Längen $a, b, c$ und den Winkeln $\alpha$ (zwischen b und c), $\beta$ (zwischen a und c) und $\gamma$ (zwischen a und b). Beim Würfel sind alle Längen gleich und alle Winkel 90°.

Eine Fläche behält ihre **Indizes**: Sie schneidet die Achsen immer im selben Verhältnis. Ändern sich Längen und Winkel, wandert sie mit. So wird aus dem Würfel ein Quader, aus dem Oktaeder eine Dipyramide. Das ist eine affine Verwandlung $x \mapsto L\,x$: eine projektive Verwandlung (PV 6), die die Fernebene festhält. Die Matrix $L$ ist die symmetrische Wurzel der Matrix $G$, in der die Skalarprodukte der Achsen stehen (`metrik`). Ecken gehen mit $L$, Ebenen mit $L^{-\mathsf T}$.

Mit dem Achsenkreuz verliert die Form Symmetrien. Übrig bleiben die, die $G$ nicht ändern (`gitterGruppe`). Ihre Zahl ergibt das **Kristallsystem**:

| System | a : b : c | α, β, γ | Symmetrien | Oktaeder wird zu |
|---|---|---|---|---|
| kubisch | 1 : 1 : 1 | 90°, 90°, 90° | 48 | Oktaeder |
| tetragonal | 1 : 1 : 1,6 | 90°, 90°, 90° | 16 | tetragonale Dipyramide |
| orthorhombisch | 1 : 1,3 : 1,6 | 90°, 90°, 90° | 8 | rhombische Dipyramide |
| monoklin | 1 : 1,3 : 1,6 | 90°, 105°, 90° | 4 | zwei Prismen zu je vier Flächen |
| triklin | 1 : 1,3 : 1,6 | 80°, 105°, 95° | 2 | vier Pinakoidpaare |
| trigonal | 1 : 1 : 1 | 75°, 75°, 75° | 12 | aus dem Würfel wird ein Rhomboeder |
| hexagonal | wie trigonal | | 24 | Familie hexagonal, Abschnitt 8 |

Die Zahlen sind die Stationen des Reglers, im Code `SYSTEME`. Zwischen zwei Stationen fährt er die sechs Werte gleichmäßig von einer zur anderen.

> **In der Leiste:** **„System“** von 0 (kubisch, Start) bis 6 (hexagonal); die Anzeige nennt das nächste System. Über 5,5 wechselt die Familie zu hexagonal, darunter zurück zu kubisch, beide über ihre Naht. **„Achsenkreuz einzeln“** klappt sechs Regler auf: a, b und c von 0,5 bis 2, α, β und γ von 60° bis 120°, beim Start 1 und 90°. Sie folgen dem Regler „System“ und lassen sich danach einzeln verstellen.

## 10 · Grenzgang n

Die Diedersysteme haben eine n-zählige Hauptachse und n 2-zählige Achsen quer dazu. Ihre Flächenform im Inneren ist eine **Dipyramide**: zwei Pyramiden, Grundfläche an Grundfläche. Ihre ebene Punktform, die Bahn eines Punkts auf einer Querachse, ist das **n-Eck** (`nEck`). Aus ihm macht die Skizze auch ihre Formen Dreieck, Quadrat, Fünfeck und Kreis.

Wächst n, wird das n-Eck zum Kreis und die Dipyramide zum **Doppelkegel**. Am rechten Ende des Reglers steht ∞; gerechnet wird dort mit n = 72.

> **In der Leiste:** **„Grenzgang n“** von 2 bis 49, beim Start 6; 49 zeigt ∞. Wer ihn bewegt, wechselt in die Familie Dieder n.

## 11 · Kombination

Ein echter Kristall zeigt oft zwei oder drei Formen zugleich: Würfel und Oktaeder schneiden einander die Ecken ab. Weil der Körper ein Schnitt von Halbräumen ist (Abschnitt 4), nimmt man einfach die Ebenen aller Formen zusammen.

Die drei **festen Formen** einer Klasse sind die an den Ecken I, II und III, beim Würfel Würfel, Oktaeder und Rhombendodekaeder. Ein zweites Dreieck, das **Kombinationsdreieck**, hat sie als Ecken. Ein Punkt darin mit den Anteilen $k_0, k_1, k_2$ stellt Form i in den Abstand $\max(k)/k_i$: Die stärkste steht im Abstand 1, die schwächeren weiter draußen. An einer Ecke bleibt nur ihre Form. Beispiele:

| Punkt im Kombinationsdreieck | Körper | Flächen |
|---|---|---|
| zwischen I und II, $k_1 / k_0 = \sqrt3 / 2$ | Kuboktaeder | 14 |
| zwischen I und II, $k_1 / k_0 = 2/3$ | Würfelstumpf | 14 |
| alle drei, $k_0 = k_2$, $k_1 / k_0 = \sqrt3 / (2\sqrt2 - 1)$ | Rhombenkuboktaeder | 26 |

Solange „Kombination“ an ist, gilt nur dieses Dreieck. Der Pol der Formenkarte ruht so lange.

> **In der Leiste:** Schalter **„Kombination“** (Start aus). Ist er an, erscheint unter ihm das Kombinationsdreieck mit den Namen der drei festen Formen an den Ecken; ziehen setzt den Punkt.

## 12 · Verzerrung

Wächst ein Kristall ungleichmäßig, rückt jede Fläche für sich weiter hinaus oder herein. Die Winkel zwischen den Flächen bleiben dabei, denn die Richtungen der Ebenen ändern sich nicht. Der Baustein verschiebt jede Ebene um einen eigenen Zufallswert: Bei Verzerrung $v$ wird ihr Abstand $d$ zu $d \cdot (1 + 0{,}7\,v\,(r - \tfrac12))$, mit $r$ zwischen 0 und 1. Bei $v = 1$ weicht jeder Abstand also um bis zu 35 % ab. Eine Fläche kann dabei ganz verschwinden.

Die unverzerrte Gestalt bleibt als feiner **Umriss** stehen, im selben Maßstab.

> **In der Leiste:** **„Verzerrung“** von 0 (Start, „aus“) bis 1. **„neu würfeln“** zieht neue Zufallswerte für alle Flächen.

## 13 · Art: Polyeder oder Kristall, und Schritte

Im Polyeder kann der Pol jede Richtung haben. Ein echter Kristall aber hat nur Flächen, deren Indizes **kleine ganze Zahlen** sind, etwa $(1, 0, 0)$ oder $(2, 1, 0)$. In der Art „Kristall“ springt der Pol deshalb auf die nächste Richtung $(h, k, l)$ mit ganzen Zahlen von $-s$ bis $s$; $s$ ist der Regler „Schritte“ (`rasten`). Zieht man den Punkt durchs Dreieck, rastet die Form von Lage zu Lage. Unter der Formenkarte stehen dann die Indizes, etwa „Indizes (2 1 0)“.

Das Ikosaedersystem und die Diedersysteme außer n = 2, 3, 4 und 6 haben keine ganzen Indizes. Dort bleibt die Form ein Polyeder.

> **In der Leiste:** **„Art“** mit Polyeder (Start) und Kristall. **„Schritte“** von 1 bis 6, beim Start 2. Derselbe Regler setzt die Figur in der Fernebene fort (Abschnitt 15).

## 14 · Offene Formen

Manche Formen schließen nichts ein. Vier Ebenen um eine Achse, $x = \pm 1$ und $y = \pm 1$, bilden ein **Prisma**, offen nach oben und unten. Zwei parallele Ebenen bilden ein **Pinakoid**. Solche Formen liegen in den Diedersystemen und in der hexagonalen Familie an den Ecken und an einer Seite des Dreiecks.

Nach Abschnitt 4 enden ihre Kanten in Fernpunkten. Das Prisma ist dann eine Pyramide, deren Spitze in der Fernebene liegt, und die Skizze zeichnet es durchs Unendliche (PV 12). Geschlossen wird eine offene Form mit der Form derselben Gruppe, deren Pol in die offene Richtung zeigt: das Prisma mit dem Pinakoid, das Pinakoid mit einem Prisma.

> **In der Leiste:** **„Offene Formen“** mit zeigen (Start) und schließen. Ist die Form offen, steht unter der Formenkarte „offene Form, durchs Unendliche“ oder „offene Form, geschlossen“.

## 15 · Fernebene und Gitter

Die Achsen des Kristalls treffen die Fernebene in Fernpunkten, die Richtungen seiner Flächen in Ferngeraden. Nimmt man alle Indizes aus $-1, 0, 1$, sind es 13 Punkte und 13 Geraden: die 3 Punkte der 4-zähligen Achsen, die 4 der 3-zähligen, die 6 der 2-zähligen, und ebenso viele Geraden. Ziegler nennt das die **harmonische Grundfigur**. Mit größeren Indizes kommen neue Punkte und Geraden dazu: bei „Schritte“ 2 sind es 49, bei 3 schon 145. Das ist das **Möbiusnetz**. Jede neue Gerade ist eine neue erlaubte Flächenrichtung, und dieselben Schritte gelten für die Art „Kristall“ (Abschnitt 13).

Das **Gitter** ist das Gegenstück von innen: Punkte im regelmäßigen Abstand, die von der Mitte aus Punkt für Punkt wachsen, bis drei Schritte in jede Richtung, und dann von vorn. Es geht mit dem Achsenkreuz mit und wird von Homologie und Elation des Körpers mitgenommen. Ziegler nennt das Wachsen aus dem Umkreis Morphogenese, das von innen Strukturgenese.

> **In der Leiste:** Schalter **„Fernebene und Gitter“** (Start aus). Ist er an, zeigt die Fernebene grüne Punkte und Linien, die Punkte der Grundfigur kräftiger als die des Netzes, und im Körper erscheinen die blauen Gitterpunkte. Dazu erscheint **„Genese“** von 0 bis 1, beim Start 0,5: bei 0 nur die Fernebene, bei 1 nur das Gitter, dazwischen beide, jedes bis zur Mitte des Reglers in voller Stärke. Unabhängig davon zeigt der Schalter „Hilfslinien“ in der Gruppe „Körper“ die Konstruktion von Homologie, Polarität und Eiflächen.

## 16 · Der Kristallweg

Der Kristallweg fährt die Stufen 5 bis 9 als eine Schleife. Eine Phase $p$ läuft von 0 bis 1 und beginnt dann von vorn, wie μ den Siegel-Zyklus fährt. Unterwegs wechselt die Klasse nur an Nähten (`kristallweg` im Baustein). Die Schleife hat 11 **Stationen**:

| p | Station | Was geschieht |
|---|---|---|
| 0 | kubisch: Würfel | Start am Ort I |
| 0,05 | kubisch, Pyritgruppe | entlang Seite VI über Pyritoeder zum regulären Dodekaeder, kurz ins Ikosaedersystem, zurück zum Würfel |
| 0,15 | kubisch, Tetraedergruppe mit Spiegeln | über den Pyramidenwürfel und den Hexakistetraeder zum Tetraeder und zurück |
| 0,25 | kubisch: Oktaeder | der Pol wandert von I nach II |
| 0,32 | tetragonal | c wächst: tetragonale Dipyramide |
| 0,40 | orthorhombisch | b wächst mit: rhombische Dipyramide |
| 0,50 | monoklin | β kippt: die Dipyramide zerfällt in zwei Prismen |
| 0,60 | triklin | auch α und γ kippen: vier Pinakoidpaare |
| 0,70 | trigonal | Längen gleich, Winkel gleich, nicht 90°; der Pol geht zum Würfel: Rhomboeder |
| 0,78 | hexagonal | über das Skalenoeder zur Sechseck-Dipyramide, Wechsel zur hexagonalen Klasse, dihexagonale Dipyramide, zurück |
| 0,92 | trigonal → kubisch | die Winkel gehen auf 90°: Würfel |

Wechselt der Körper unterwegs, zieht jeder **Anker** eines Funkens oder Bildes, die Stelle, an der er am Körper hängt, auf die nächste Ecke des neuen Körpers um (`koerperTauschen`). Ändert sich die Zahl der Flächen, verteilt die Umhüllung die Fetzen neu.

**Kopplung.** Kristallweg und Siegel-Zyklus laufen unabhängig, jeder mit eigener Dauer. Ist die Kopplung an, hält der Kristallweg an jeder Stationsgrenze an, bis μ des Siegels über 1 steigt, also während die Fetzen draußen fahren. Bei μ unter 1 liegt die Form still, und die Umhüllung reißt nicht.

> **In der Leiste:** **„Kristallweg“** mit drei Stellungen. **frei** (Start): Die Regler gelten einzeln, es gibt kein p. **von Hand**: ein Regler **„p“** von 0 bis 0,999 setzt die Phase. **läuft**: p fährt im Kreis; **„Dauer“** von 10 bis 300 s, beim Start 120 s, gilt für einen Umlauf bei Tempo 0,6. Dazu der Schalter **„Kopplung an den Siegel-Zyklus“**, Start aus; er wirkt nur, wenn ein Bild fährt und der Siegel-Zyklus läuft. Unter den Reglern steht die Station, etwa „Station 5 von 11: tetragonal“. Während der Weg läuft, bewegen sich Formenkarte, Klasse, Familie und System sichtbar mit. Greift man einen davon, schaltet der Weg auf „von Hand“, an der Stelle, an der er gerade war.

## 17 · Was andere Regler am Kristall tun

Der Kristall ist am Ende ein gewöhnlicher Körper. Alles, was in der Gruppe „Körper“ steht, wirkt auf ihn: „Verwandlung“ mit Homologie, Elation und Polarität (PV 15, 16), „Sichtbarkeit des Körpers“, „Bergkristall“ und „Phantome“.

Zwei Schalter in der Gruppe „Funken“ gehören zur Kristallwelt:

- **„Richtung“** mit aus dem Körper (Start), aus dem Umkreis und beides. Aus dem Umkreis läuft ein Funke dieselbe Wegkurve rückwärts: Er beginnt am festen Punkt in der Ferne und endet an seinem Anker auf dem Körper. Bei „beides“ je zur Hälfte. Beim Bahnwechsel der Bilder zählen nur Funken aus dem Körper.
- **„Feste Punkte auf allen Achsen“** (Start aus) legt die festen Punkte der Funken auf drei Symmetrieachsen des Körpers, auch auf 3- und 2-zählige, statt auf die drei Koordinatenachsen.

## 18 · Einstiege und wo was im Code steht

Hängt man ein Stichwort an die Adresse, öffnet die Skizze gleich im passenden Zustand:

| Stichwort | Was erscheint |
|---|---|
| `#kristall` | die Formenkarte, der Punkt wandert |
| `#kristallweg` | der Kristallweg läuft |
| `#tetraeder` | Klasse Tetraedergruppe mit Spiegeln, nach dem Gleiten zur Naht |
| `#grenzgang` | der Weg über das Pyritoeder ins Ikosaedersystem |
| `#genese` | Fernebene und Gitter an, der Körper in der Homologie |

Weitere Regler hängt man mit `&` an, etwa `#kristallweg&kdauer=20&kkopplung`. Der Name ist die `id` des Reglers oder der `name` der Auswahl.

| Was | Wo |
|---|---|
| Gruppen, Familien, Pol, Bahn, Schnitt der Halbräume, Nähte, Achsenkreuz, Kombination, Fernebene, Gitter, Kristallweg | `zaehlen\three-bausteine\kristallwelt\kristallwelt.js`, geprüft von `test.mjs` daneben |
| der Zustand der Kristall-Leiste, `buildKristall`, `ausKristall` | `index.html`, Abschnitte 4 und 5 |
| Fernebene, Gitter und Umriss zeichnen: `kristallweltZeichnen` | Abschnitt 11 |
| Formenkarte, Gleiten zur Naht, Kristallweg: `planSchritt`, `kristallwegSchritt` | Abschnitt 12 |
| Regler und Einstiege | Abschnitt 13 |
| Anker umziehen: `koerperTauschen` | Abschnitt 14 |

Buchstellen: Ziegler, *Morphologie von Kristallformen und symmetrischen Polyedern*, Abschnitte 5.1 bis 5.7; Ziegler, *Geometrische Kristallmorphologie auf projektiver Grundlage*, Figuren 6 bis 13. Beide liegen in `zaehlen\quellen\scans\mathe\`.
