---
tags: [spec, wwww-installation, calcit, licht, doppelgaenger]
created: 2026-12-10
topic: 'Neun Steine aus doppelbrechendem Islandspat liegen ueber Text und werden von unten beleuchtet -- acht dreht der Besucher von Hand ueber dem Wort "drehen", unter dem neunten, festen Stein dreht eine Maschine das Wort "ich"; nur dort liegt eine Polfolie'
verification: 'Die Steine hat der Nutzer bestellt, Stand 2026-12-10; einige sind nicht klar. Text ueber Licht, die Woerter "drehen" und "ich", die Aufteilung zwischen Mensch und Maschine vom Nutzer im Gespraech am 2026-12-10, die Mechanik und die Begruendung von Claude vorgeschlagen und vom Nutzer angenommen. Polieren, Optik, Versatz und Preise von Claude aus dem Gedaechtnis, nichts gemessen. Der Tisch von 30 cm Hoehe vom Nutzer am 2026-12-10. Polfolie nur unter dem "ich", von Claude vorgeschlagen und vom Nutzer am 2026-12-12 festgelegt, vorher unter allen Steinen; Text unter der Polfolie von Claude am 2026-12-12, nicht getestet; Grundflaeche 50 x 50 cm und 12 V statt USB am selben Tag von Claude gerechnet. Steine hoechstens 5 cm, Loecher hoechstens 10 cm vom Nutzer am 2026-12-12; Stege und Drehzahl danach von Claude neu gerechnet. Zwischenlage, Motor unter der Opalplatte, Gleitband und die Hoehe der Seitenteile (223 statt 250 mm) von Claude am 2026-12-14 beim Zeichnen der Konstruktionsskizze vorgeschlagen und gerechnet, vom Nutzer am selben Tag angenommen. Nichts gebaut, nichts gesehen.'
updated: 2026-12-14
---

# Calcit — der Text, der sich doppelt

Stand 2026-12-14. **Nichts davon ist gebaut.** Die neun Steine sind bestellt.

> [!abstract] Der Mensch dreht die Steine, die Maschine dreht das Ich
> Neun Steine aus Islandspat liegen über Text auf einem Lichtkasten. Jeder zeigt den Text doppelt, und das zweite Bild ist der Doppelgänger. Acht Steine drehen die Besucher von Hand, unter ihnen steht „drehen“. Der neunte liegt fest, und unter ihm dreht eine Maschine das Wort „ich“. Nur dort liegt eine Polfolie, und nur dort verschwindet abwechselnd eines der beiden Bilder.
>
> ```mermaid
> flowchart TD
>   L["Lichtkasten<br/>LED, Acrylglas opal"] --> T["Text „drehen“, fest"]
>   L --> M["Scheibe mit „ich“,<br/>darüber Polfolie, Motor"]
>   T --> S8["acht Steine,<br/>von Hand gedreht"]
>   M --> S9["neunter Stein,<br/>fest"]
>   S8 --> D["immer zwei Bilder:<br/>der Doppelgänger"]
>   S9 --> N["abwechselnd verschwindet<br/>ein Bild: Nicht ich"]
> ```

^blick

**Was hier steht:** wie die Steine klarer werden, was man mit und ohne Polfolie sieht, wie der Lichtkasten gebaut wird, welche Wörter unter den Steinen liegen und wie sich Stein und Wort drehen.

**Was hier nicht steht:** wo der Tisch im Raum steht. Das wird erst in `aufbau.json` eingetragen, wenn es entschieden ist. Was der Doppelgänger in der Arbeit ist, steht in `specs\wwww-main\konzept.md`.

**Verwandt:** `specs\wwww-main\konzept.md` (der Perspektivwechsel, die zwei Doppelgänger), `aufbau.json` (die Blätter „barfuß“ `O9` und „einlesen“ `O14`), `schnitte.md` (der Dropout), die [Konstruktionsskizze](https://claude.ai/artifact/XUi3djTjYbsJsuM3r7gD45) vom 2026-12-14 (Draufsicht, Schnitt, Antrieb, Stückliste).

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
- **Die erste Fassung dieser Spec legte Polfolie unter alle neun Steine und den Text darüber.** So zeigten „drehen“ und „ich“ dasselbe Verschwinden. Und eine Druckerfolie aus PET ist selbst doppelbrechend: Zwischen Polfolie und Stein kann sie das Verschwinden stören.
- **Die Fassung vom 2026-12-12 ließ offen, wo die drehende Scheibe liegt.** „Unter der Glasplatte, im Lichtkasten“ hieß: Das Glas läge auf ihr. Und sie rechnete Sockel 25 cm und Lichtkasten 5 cm zu 30 cm, ohne den Deckel und die Lagen darüber. Beides kam erst beim Zeichnen der Skizze heraus.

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

**Ohne Polfolie verdoppelt sich der Text immer.** Beide Bilder sind gleich hell, wie man den Stein auch dreht. Eine Polfolie zwischen Text und Stein bringt eins dazu: Ein Bild kann verschwinden, während das andere bleibt.

**Festgelegt am 2026-12-12: Polfolie nur unter dem neunten Stein.** Die acht Steine zeigen immer beide Bilder, und nur beim „ich“ verschwindet eines. So unterscheiden sich „drehen“ und „ich“ deutlich. Der Preis: Den acht Steinen fehlt der Schritt „Nicht ich“. Die Folie polarisiert **linear**. Eine zirkulare Folie, wie in 3D-Brillen, lässt kein Bild verschwinden.

| | Stein steht still | Stein dreht sich über still liegendem Text |
|---|---|---|
| **ohne Polfolie** | zwei gleich helle Bilder | Das zweite Bild kreist um das erste, das erste steht still. |
| **mit Polfolie** | Je nach Winkel: nur das echte Bild, beide gleich hell, oder nur das verschobene Bild. | Das zweite Bild kreist und wird dabei heller und dunkler. Bei jeder Vierteldrehung verschwindet eines der beiden. |

Der neunte Stein zeigt deshalb allein die Schritte aus `konzept.md`. Die Stellung ist der Winkel zwischen Polfolie und Stein:

| Stellung | Was man sieht | Schritt |
|---|---|---|
| 0° | nur ein Bild, genau dort, wo der Text steht | Erkennen |
| 45° | beide Bilder gleich hell | Doppelgänger |
| 90° | nur ein Bild, aber verschoben. Am Rand des Steins springt der Text. | Nicht ich |

**Drei Dinge entscheiden, ob es wirkt:**

- **Die Schriftgröße passt zur Dicke.** Der Stein verschiebt das zweite Bild um etwa ein Neuntel seiner Dicke, ein 2 cm dicker also um gut 2 mm. Die Schrift ist deshalb klein, etwa 8 bis 12 pt. Große Schrift sieht verschwommen aus, nicht doppelt.
- **Der Text läuft über den Rand des Steins hinaus.** Erst der Sprung am Rand zeigt, dass ein Bild verschoben ist. Das Wort steht deshalb wiederholt als Fläche, Zeile für Zeile.
- **Der Text liegt auf Folie, nicht auf Papier.** Durch Papier kommt kaum Licht. Beim „ich“ liegt die Textfolie unter der Polfolie, nie darüber.

## 4 · Der Lichtkasten

**Der Tisch ist 30 cm hoch und 50 × 50 cm groß,** festgelegt am 2026-12-10. Er besteht aus einem Sockel aus Sperrholz, darauf dem Lichtkasten und den Lagen darüber. Man kniet davor.

**Die Höhe, gerechnet am 2026-12-14:** Über dem Deckel liegen 65 mm: Leisten 50, Acrylglas opal 3, Zwischenlage 4, Glas 3, Lochplatte 5. Damit die Lochplatte bei 300 mm endet, endet der Deckel bei 235 mm. Der Sockel ist also 23,5 cm hoch: Seitenteile 223 mm und Deckel 12 mm. Die Scheiben ragen 3 mm über die Lochplatte, die Steine liegen darauf. Die 50 cm folgen aus dem Raster: drei Löcher von 10 cm und vier Stege von 5 cm.

1. **Kasten:** vier Leisten 20 × 50 mm auf dem Deckel des Sockels, 5 cm tief. Der Deckel ist der Boden des Kastens. Ihn weiß streichen.
2. **Licht:** LED-Streifen mit 12 V, 60 LEDs pro Meter, Neutralweiß (4000 K). 10 Reihen zu 46 cm, alle 5 cm eine, zusammen 4,6 m. Dazu ein Netzteil 12 V, 3 A. **Nicht 5 V über USB:** Der Streifen braucht gerechnet über 20 W, mehr als ein USB-Ladegerät liefert.
3. **Streuung:** obendrauf 3 mm Acrylglas opal (milchweiß), 50 × 50 cm, mit einem Loch Ø 14 mm für die Welle des Motors, siehe 6. Der Abstand zwischen LEDs und Platte ist mindestens so groß wie der Abstand der Reihen, hier 5 cm. Sonst sieht man einzelne Lichtpunkte.

Etwa 50 €: Streifen 15 €, Netzteil 10 €, Acrylplatte 20 €, Leisten 5 €. Dazu der Sockel. Kein Halogen, denn Calcit verträgt keine plötzliche Wärme.

Ein fertiges A3-Leuchtpad für etwa 25 € ist zu klein für 50 × 50 cm. Der eigene Kasten lohnt sich ohnehin, weil der Motor für das „ich“ darin Platz braucht, siehe 6.

## 5 · Die Wörter

**Unter den acht Steinen, die man von Hand dreht, steht „drehen“.** Es ist eine Aufforderung zu einer Tätigkeit, wie „barfuß“ (`O9`) und „einlesen“ (`O14`). Wer es liest, greift zum Stein.

**Unter dem neunten Stein steht „ich“, und eine Maschine dreht es.** Der Stein darüber liegt fest. Vorschlag: die neun Steine als 3 × 3, der neunte in der Mitte.

**Warum das zum Konzept passt**, vorgeschlagen von Claude, vom Nutzer angenommen:

- **Die Rollen sind klar verteilt.** Die Menschen drehen die Steine, also ihre Sicht. Die Maschine dreht das Ich, und daran kann niemand etwas ändern.
- **Der neunte Stein lässt sich nicht drehen.** An acht Steinen hat man den Doppelgänger selbst in der Hand. Am neunten greift man zu, und nichts bewegt sich, weil sich etwas anderes bewegt. Und nur hier verschwindet ein Bild. Das ist der Schritt „Nicht ich“: „Ich war es doch nicht.“
- **Das Bild kehrt sich um.** Unter den acht Steinen liegt der Text still, und der Doppelgänger kreist um ihn. Unter dem neunten dreht sich das Ich, und sein Doppelgänger steht immer auf derselben Seite. Er gehört zum Stein, nicht zum Ich. Der Unterschied ist sichtbar, ohne dass ihn jemand erklärt.
- **„Das Ich setzt sich in jedem Moment neu.“** Ein langsam drehendes „ich“ steht nie zweimal gleich da.
- **Eine Lesart von Claude, nicht ins Konzept übernommen:** Bewegt eine Maschine das Ich, ist das ahrimanisch: das Mechanische, das Gewordene. Das passt zum Doppelgänger, der hinterher läuft, und bleibt eine Frage an den Betrachter statt einer Behauptung.

**Der Nachteil:** Ein drehendes Wort kann wie ein Drehteller im Schaufenster aussehen. Die Geschwindigkeit entscheidet das. Bei etwa 0,8 Umdrehungen pro Minute sieht man die Bewegung kaum, nur dass sich etwas geändert hat.

## 6 · Die Mechanik

**Der Grundsatz: Was sich dreht, dreht sich gegen etwas, das still liegt.** Dreht sich der Text mit dem Stein, sieht man keine Veränderung.

**Die Schichten, von unten nach oben:**

| Schicht | Unter den acht Steinen | Unter dem neunten |
|---|---|---|
| Sockel | Sperrholz, 23,5 cm hoch, 50 × 50 cm | dasselbe |
| Lichtkasten | LED-Streifen, Acrylglas opal | dasselbe, dazu der Motor unter der Opalplatte |
| Text | Folie mit „drehen“, fest auf der Opalplatte | Folie mit „ich“, auf der drehenden Scheibe |
| Polfolie | keine | linear, auf der Textfolie, dreht sich mit |
| Zwischenlage, 4 mm klares Acryl | durchgehend | Ausschnitt Ø 104 mm; darin liegt die drehende Scheibe, 3 mm mit Folien |
| Glasplatte, 3 mm | schützt den Text, auf ihr gleiten die Scheiben | trägt den Stein |
| Lochplatte, etwa 5 mm | neun runde Löcher, höchstens 10 cm, schwarz gestrichen | dasselbe Loch |
| Stein | auf einer runden Acrylscheibe, lose im Loch | auf einer Scheibe, fest geklebt |

**Von Hand, die acht Steine:** Jeder Stein klebt mit einem Tropfen UV-Kleber auf einer runden, klaren Acrylscheibe von etwa 8 mm. Die Scheibe liegt lose im Loch der Lochplatte, das sie an ihrem Platz hält. Ein Lager braucht es nicht. Die Scheibe ist dicker als die Lochplatte, ihr Rand ragt heraus, und die Besucher drehen an ihm. So bleibt der Stein ohne Kratzer und Fingerabdrücke, und niemand nimmt ihn mit. Der UV-Kleber füllt dabei die Kratzer der Unterseite. Danach lässt sich der Stein kaum noch von der Scheibe lösen.

**Mit Motor, das „ich“:** Der neunte Stein sitzt auf derselben Scheibe wie die anderen und sieht aus wie sie, aber sie ist auf die Glasplatte geklebt. Unter der Glasplatte liegt eine zweite runde Scheibe aus klarem Acryl, 3 mm dick und Ø 100. Auf ihr liegt die Folie mit „ich“ und darüber die Polfolie. Ein Getriebemotor N20 mit 10 Umdrehungen pro Minute steht senkrecht daneben im Kasten, unter der Opalplatte. Seine Welle geht durch das Loch Ø 14 in der Opalplatte, und ein Gummirad an ihr drückt seitlich an den Rand der Scheibe.

- **Die Zwischenlage trägt das Glas.** Die drehende Scheibe liegt in ihrem Ausschnitt, auf der Opalplatte. Mit den Folien ist sie etwa 3,4 mm hoch, die Zwischenlage 4 mm. So bleibt Luft zum Glas, und das Glas liegt flach. Der Ausschnitt hält die Scheibe zugleich in der Mitte.
- **Gegenüber dem Rad reibt die Scheibe an der Kante des Ausschnitts.** Dort klebt ein Streifen PTFE-Gleitband. Der Halter des Motors wird mit Langlöchern angeschraubt, damit sich der Andruck einstellen lässt.

- **Die Polfolie dreht sich mit.** Wie hell jedes Bild ist, hängt vom Winkel zwischen Polfolie und Stein ab. Bliebe sie liegen, verschwände nie ein Bild.
- **Die Geschwindigkeit:** Das Rad hat 1 cm Durchmesser, die Scheibe 10 cm. Die Scheibe dreht sich zehnmal langsamer als der Motor. An 5 V läuft er etwas langsamer als angegeben, die Scheibe also etwa 0,8-mal pro Minute. Etwa alle 18 s verschwindet eines der beiden Bilder.
- **Der Strom:** Der Motor hängt direkt an einem USB-Ladegerät, ohne Mikrocontroller.

**Teile**, Preise sind Richtwerte aus dem Gedächtnis. Die ganze Liste mit Mengen, auch für Sockel und Lichtkasten, steht in `zaehlen\wwww-ausstellung\EINKAUF.md`, Abschnitt „Calcit-Tisch“.

| Teil | Preis |
|---|---|
| Lochsäge für die Bohrmaschine, bis Ø 100 mm | etwa 15 € |
| 10 runde Acrylscheiben, online auf Maß zugeschnitten | je 2 bis 3 € |
| Glasplatte 3 mm, im Baumarkt zugeschnitten | etwa 10 € |
| Acryl klar 4 mm, 50 × 50 cm, Ausschnitt Ø 104 mm, die Zwischenlage | etwa 25 € |
| PTFE-Gleitband, 10 cm | etwa 5 € |
| N20-Getriebemotor, Gummirad, USB-Kabel | etwa 5 € |
| UV-Kleber für Glas | etwa 8 € |
| Polfolie, linear, 1 Stück 10 × 10 cm | 10 € |

## Was offen ist

- **Die Dicke der Steine.** Sie bestimmt den Versatz und damit die Schriftgröße. Die Größe steht fest: Die Steine messen höchstens 5 cm, die Löcher höchstens 10 cm, festgelegt am 2026-12-12.
- **Wie groß die Löcher genau werden.** Bei 10 cm ist das Loch so groß wie die Scheibe mit dem „ich“, und wer schräg schaut, sieht ihren Rand. Bei 8 cm bleibt er verdeckt, und um den Stein ist noch genug Text zu sehen.
- **Die Geschwindigkeit des „ich“.** Ob 0,8 Umdrehungen pro Minute ruhig genug wirken, zeigt erst der Versuch.
- **Ob Glas und Acryl das Verschwinden stören.** Beide liegen zwischen Polfolie und Stein. Spannungen im Material, etwa in gehärtetem Glas (ESG), drehen die Polarisation. Vor dem Kleben einmal die Schichten aufeinanderlegen und prüfen, ob ein Bild ganz verschwindet.
- **Ob das „ich“ zu dunkel ist.** Die Polfolie schluckt mehr als die Hälfte des Lichts, und das Feld um den neunten Stein ist deshalb dunkler als die anderen acht.
- **Ob der Motor einen Schatten wirft.** Er steht unter der Opalplatte zwischen den LED-Reihen. Das zeigt erst der Probelauf mit eingeschaltetem Licht.
- **Wo der Tisch steht.** Danach kommt er als Element in `aufbau.json`.
- **Der Dropout, ein Vorschlag von Claude.** Hängen LEDs und Motor an einem ESP32, kann beim Dropout das Licht unter den Steinen ausgehen und das „ich“ stehen bleiben. Mit dem Licht verschwinden beide Bilder, wie im Bild die beiden Schatten (`schnitte.md`).
