---
tags: [spec, wwww-installation, calcit, licht, doppelgaenger]
created: 2026-12-10
topic: 'Neun Steine aus doppelbrechendem Islandspat liegen ueber Text und werden von unten beleuchtet -- acht dreht der Besucher von Hand ueber dem Wort "drehen", unter dem neunten, festen Stein dreht eine Maschine das Wort "ich"'
verification: 'Die Steine hat der Nutzer bestellt, Stand 2026-12-10; einige sind nicht klar. Text ueber Licht, die Woerter "drehen" und "ich", die Aufteilung zwischen Mensch und Maschine vom Nutzer im Gespraech am 2026-12-10, die Mechanik und die Begruendung von Claude vorgeschlagen und vom Nutzer angenommen. Polieren, Optik, Versatz und Preise von Claude aus dem Gedaechtnis, nichts gemessen. Nichts gebaut, nichts gesehen.'
---

# Calcit — der Text, der sich doppelt

Stand 2026-12-10. **Nichts davon ist gebaut.** Die neun Steine sind bestellt.

> [!abstract] Der Mensch dreht die Steine, die Maschine dreht das Ich
> Neun Steine aus Islandspat liegen über Text auf einem Lichtkasten. Jeder zeigt den Text doppelt, und das zweite Bild ist der Doppelgänger. Acht Steine drehen die Besucher von Hand, unter ihnen steht „drehen“. Der neunte liegt fest, und unter ihm dreht eine Maschine das Wort „ich“.
>
> ```mermaid
> flowchart TD
>   L["Lichtkasten<br/>LED, Acrylglas opal"] --> P["Polfolie, fest"]
>   L --> M["Scheibe mit Polfolie<br/>und „ich“, Motor"]
>   P --> T["Text „drehen“"]
>   T --> S8["acht Steine,<br/>von Hand gedreht"]
>   M --> S9["neunter Stein,<br/>fest"]
>   S8 --> D["zwei Bilder:<br/>der Doppelgänger"]
>   S9 --> D
> ```

^blick

**Was hier steht:** wie die Steine klarer werden, was man mit und ohne Polfolie sieht, wie der Lichtkasten gebaut wird, welche Wörter unter den Steinen liegen und wie sich Stein und Wort drehen.

**Was hier nicht steht:** wo der Tisch im Raum steht. Das wird erst in `aufbau.json` eingetragen, wenn es entschieden ist. Was der Doppelgänger in der Arbeit ist, steht in `specs\wwww-main\konzept.md`.

**Verwandt:** `specs\wwww-main\konzept.md` (der Perspektivwechsel, die zwei Doppelgänger), `aufbau.json` (die Blätter „barfuß“ `O9` und „einlesen“ `O14`), `schnitte.md` (der Dropout).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| das Gespräch am 2026-12-10 | die Steine, Text über Licht, die Wörter, die Aufteilung zwischen Mensch und Maschine |
| `specs\wwww-main\konzept.md`, „Der Perspektivwechsel“ | die vier Schritte Erkennen, Doppelgänger, Nicht ich, Neues Ich; die zwei Doppelgänger und Ahriman |
| `aufbau.json`, `O9` und `O14` | Ein Wort auf einem Blatt ist eine Aufforderung zu einer Tätigkeit. |

**Was die Vorlagen falsch machten:**

- **`konzept.md` kennt den Calcit nicht.** In der Tabelle „Durch jedes Medium“ zeigt die Zeile „Der Raum, physisch“ den Doppelgänger nur im Wackelbild `O18`.
- **Der erste Vorschlag von Claude ließ den neunten Stein sich drehen**, über einem still liegenden „ich“. Damit hätte auch dort ein Stein die Sicht gedreht, und Mensch und Maschine hätten dasselbe getan.

## 1 · Wo die Trübung sitzt

Mancher Stein ist nicht klar. **Polieren hilft nur, wenn die Trübung an der Oberfläche sitzt.** Feine Risse, Einschlüsse und Schleier im Stein bleiben.

Der Test: den Stein mit Wasser oder einem Tropfen Babyöl nass machen.

| Was man sieht | Wo die Trübung sitzt | Was zu tun ist |
|---|---|---|
| Er wird klar, solange er nass ist. | an der Oberfläche: Kratzer, matte Flächen | polieren, siehe 2 |
| Er bleibt trüb. | im Stein | nicht polieren; den Stein dorthin legen, wo es am wenigsten auf Klarheit ankommt |

## 2 · Polieren

Calcit ist sehr weich (Mohs 3) und spaltet in drei Richtungen. Er bricht bei Druck, Schlag oder plötzlicher Wärme glatt entlang seiner Flächen.

1. Nassschleifpapier auf eine Glasplatte legen. Mit wenig Druck in Achten schleifen, nacheinander mit Körnung 600, 1200, 2000 und 3000, wenn vorhanden bis 7000.
2. Zum Schluss Aluminiumoxid- oder Zinnoxid-Polierpulver mit etwas Wasser auf Leder oder Filz, wieder mit wenig Druck.
3. **Tabu:** Säure (Essig, Zitrus, Entkalker), heißes Wasser, Ultraschallbad, schnelle Maschinen.

Pro Fläche etwa eine halbe bis eine Stunde. Zuerst am schlechtesten Stein üben.

**Die Unterseite muss nicht poliert werden.** Ein Tropfen Glycerin, Babyöl oder UV-Kleber zwischen Stein und Unterlage füllt ihre Kratzer, und sie wird klar. Der UV-Kleber tut das dauerhaft, siehe 6.

## 3 · Mit und ohne Polfolie

**Ohne Polfolie verdoppelt sich der Text immer.** Beide Bilder sind gleich hell, wie man den Stein auch dreht. Die Polfolie unter dem Text bringt eins dazu: Ein Bild kann verschwinden, während das andere bleibt.

| | Stein steht still | Stein dreht sich über still liegendem Text |
|---|---|---|
| **ohne Polfolie** | zwei gleich helle Bilder | Das zweite Bild kreist um das erste, das erste steht still. |
| **mit Polfolie** | Je nach Winkel: nur das echte Bild, beide gleich hell, oder nur das verschobene Bild. | Das zweite Bild kreist und wird dabei heller und dunkler. Bei jeder Vierteldrehung verschwindet eines der beiden. |

Mit Polfolie zeigt ein Stein die Schritte aus `konzept.md`:

| Stellung | Was man sieht | Schritt |
|---|---|---|
| 0° | nur ein Bild, genau dort, wo der Text steht | Erkennen |
| 45° | beide Bilder gleich hell | Doppelgänger |
| 90° | nur ein Bild, aber verschoben. Am Rand des Steins springt der Text. | Nicht ich |

**Drei Dinge entscheiden, ob es wirkt:**

- **Die Schriftgröße passt zur Dicke.** Der Stein verschiebt das zweite Bild um etwa ein Neuntel seiner Dicke, ein 2 cm dicker also um gut 2 mm. Die Schrift ist deshalb klein, etwa 8 bis 12 pt. Große Schrift sieht verschwommen aus, nicht doppelt.
- **Der Text läuft über den Rand des Steins hinaus.** Erst der Sprung am Rand zeigt, dass ein Bild verschoben ist. Das Wort steht deshalb wiederholt als Fläche, Zeile für Zeile.
- **Der Text liegt auf Folie, nicht auf Papier.** Durch Papier kommt kaum Licht.

## 4 · Der Lichtkasten

1. **Kasten:** ein tiefer Bilderrahmen oder vier Leisten auf einer Holzplatte, 4 bis 5 cm tief. Den Boden weiß streichen.
2. **Licht:** LED-Streifen mit 5 V und USB-Stecker, Neutralweiß (4000 K), in Reihen auf den Boden geklebt, alle 3 bis 4 cm eine. Ein Handy-Ladegerät reicht.
3. **Streuung:** obendrauf 3 mm Acrylglas opal (milchweiß). Der Abstand zwischen LEDs und Platte ist mindestens so groß wie der Abstand der Reihen, sonst sieht man einzelne Lichtpunkte.

Etwa 35 €: Streifen 10 €, Acrylplatte 40 × 40 cm etwa 15 €, Rahmen 10 €. Kein Halogen, denn Calcit verträgt keine plötzliche Wärme.

Ein fertiges A3-Leuchtpad für etwa 25 € ist billiger und flacher. Der eigene Kasten lohnt sich, weil der Motor für das „ich“ darin Platz braucht, siehe 6.

## 5 · Die Wörter

**Unter den acht Steinen, die man von Hand dreht, steht „drehen“.** Es ist eine Aufforderung zu einer Tätigkeit, wie „barfuß“ (`O9`) und „einlesen“ (`O14`). Wer es liest, greift zum Stein.

**Unter dem neunten Stein steht „ich“, und eine Maschine dreht es.** Der Stein darüber liegt fest. Vorschlag: die neun Steine als 3 × 3, der neunte in der Mitte.

**Warum das zum Konzept passt**, vorgeschlagen von Claude, vom Nutzer angenommen:

- **Die Rollen sind klar verteilt.** Die Menschen drehen die Steine, also ihre Sicht. Die Maschine dreht das Ich, und daran kann niemand etwas ändern.
- **Der neunte Stein lässt sich nicht drehen.** An acht Steinen hat man den Doppelgänger selbst in der Hand. Am neunten greift man zu, und nichts bewegt sich, weil sich etwas anderes bewegt. Das ist der Schritt „Nicht ich“: „Ich war es doch nicht.“
- **Das Bild kehrt sich um.** Unter den acht Steinen liegt der Text still, und der Doppelgänger kreist um ihn. Unter dem neunten dreht sich das Ich, und sein Doppelgänger steht immer auf derselben Seite. Er gehört zum Stein, nicht zum Ich. Der Unterschied ist sichtbar, ohne dass ihn jemand erklärt.
- **„Das Ich setzt sich in jedem Moment neu.“** Ein langsam drehendes „ich“ steht nie zweimal gleich da.
- **Eine Lesart von Claude, nicht ins Konzept übernommen:** Bewegt eine Maschine das Ich, ist das ahrimanisch: das Mechanische, das Gewordene. Das passt zum Doppelgänger, der hinterher läuft, und bleibt eine Frage an den Betrachter statt einer Behauptung.

**Der Nachteil:** Ein drehendes Wort kann wie ein Drehteller im Schaufenster aussehen. Die Geschwindigkeit entscheidet das. Bei etwa 0,7 Umdrehungen pro Minute sieht man die Bewegung kaum, nur dass sich etwas geändert hat.

## 6 · Die Mechanik

**Der Grundsatz: Was sich dreht, dreht sich gegen etwas, das still liegt.** Dreht sich der Text mit dem Stein, sieht man keine Veränderung.

**Die Schichten, von unten nach oben:**

| Schicht | Unter den acht Steinen | Unter dem neunten |
|---|---|---|
| Lichtkasten | LED-Streifen, Acrylglas opal | dasselbe, dazu der Motor |
| Polfolie | eine Folie, fest, mit einem Loch für den neunten | auf der drehenden Scheibe |
| Text | Folie mit „drehen“, fest | Folie mit „ich“, auf der drehenden Scheibe |
| Glasplatte, 3 mm | schützt den Text, auf ihr gleiten die Scheiben | trägt den Stein |
| Lochplatte, etwa 5 mm | neun runde Löcher, schwarz gestrichen | dasselbe Loch |
| Stein | auf einer runden Acrylscheibe, lose im Loch | auf einer Scheibe, fest geklebt |

**Von Hand, die acht Steine:** Jeder Stein klebt mit einem Tropfen UV-Kleber auf einer runden, klaren Acrylscheibe von etwa 8 mm. Die Scheibe liegt lose im Loch der Lochplatte, das sie an ihrem Platz hält. Ein Lager braucht es nicht. Die Scheibe ist dicker als die Lochplatte, ihr Rand ragt heraus, und die Besucher drehen an ihm. So bleibt der Stein ohne Kratzer und Fingerabdrücke, und niemand nimmt ihn mit. Der UV-Kleber füllt dabei die Kratzer der Unterseite. Danach lässt sich der Stein kaum noch von der Scheibe lösen.

**Mit Motor, das „ich“:** Der neunte Stein sitzt auf derselben Scheibe wie die anderen und sieht aus wie sie, aber sie ist auf die Glasplatte geklebt. Unter der Glasplatte, im Lichtkasten, liegt eine zweite runde Scheibe aus klarem Acryl. Auf ihr liegen Polfolie und „ich“. Ein Getriebemotor N20 mit 10 Umdrehungen pro Minute sitzt daneben im Kasten, ein Gummirad an seiner Achse drückt seitlich an den Rand der Scheibe.

- **Die Polfolie dreht sich mit.** Wie hell jedes Bild ist, hängt vom Winkel zwischen Polfolie und Stein ab. Bliebe sie liegen, verschwände nie ein Bild.
- **Die Geschwindigkeit:** Das Rad hat 1 cm Durchmesser, die Scheibe etwa 12 cm. Die Scheibe dreht sich zwölfmal langsamer als der Motor. An 5 V läuft er etwas langsamer als angegeben, die Scheibe also etwa 0,7-mal pro Minute. Etwa alle 20 s verschwindet eines der beiden Bilder.
- **Der Strom:** Der Motor hängt direkt an einem USB-Ladegerät, ohne Mikrocontroller.

**Teile**, Preise sind Richtwerte aus dem Gedächtnis:

| Teil | Preis |
|---|---|
| Lochsägen-Satz für die Bohrmaschine, bis Ø 127 mm | etwa 15 € |
| 10 runde Acrylscheiben, online auf Maß zugeschnitten | je 2 bis 3 € |
| Glasplatte 3 mm, im Baumarkt zugeschnitten | etwa 10 € |
| N20-Getriebemotor, Gummirad, USB-Kabel | etwa 5 € |
| UV-Kleber für Glas | etwa 8 € |
| Polfolie A3 | 10 bis 15 € |

## Was offen ist

- **Dicke und Größe der Steine.** Die Dicke bestimmt den Versatz und damit die Schriftgröße. Die Größe bestimmt die Löcher: etwa 2 cm größer als der Stein. Unter 8 cm Stein reichen Scheiben von 10 cm.
- **Polfolie ja oder nein** unter den acht Steinen. Ohne sie kreist der Doppelgänger nur. Mit ihr verschwindet er auch.
- **Die Geschwindigkeit des „ich“.** Ob 0,7 Umdrehungen pro Minute ruhig genug wirken, zeigt erst der Versuch.
- **Wo der Tisch steht**, und in welcher Höhe. Danach kommt er als Element in `aufbau.json`.
- **Der Dropout, ein Vorschlag von Claude.** Hängen LEDs und Motor an einem ESP32, kann beim Dropout das Licht unter den Steinen ausgehen und das „ich“ stehen bleiben. Mit dem Licht verschwinden beide Bilder, wie im Bild die beiden Schatten (`schnitte.md`).
