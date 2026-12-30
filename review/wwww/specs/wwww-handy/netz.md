---
tags: [spec, wwww-handy, netz]
created: 2026-11-27
updated: 2026-12-30
topic: 'Wie die OpenUtau-Samples auf dem Handy durch Schnatz, Loris, RAVE und FFT laufen -- die Mitte eines Felds bearbeitet, der Rand faerbt, die Grenze verbindet, mit einer Obergrenze fuer die Rechenlast'
verification: 'Vom Nutzer am 2026-11-27 im Gespraech festgelegt: der Schnatz spielt die Samples unbearbeitet, jedes Feld hat Loris, RAVE oder beide, FFT-Effekte am Rand, FFT-Verbinder zwischen zwei Feldern. Die drei Regeln, die Zerlegung in Feldern mit beiden und der Verbinder nach Flugrichtung kommen von Claude; der Nutzer nahm sie mit "genau so" an. Keine digitalen Artefakte auf dem Handy: am 2026-12-30 vom Nutzer festgelegt, von Claude vorgeschlagen. Nichts davon ist gebaut oder auf einem Handy gemessen.'
---

# Netz — wie die Samples durch die Felder laufen

Stand 2026-12-30. **Nichts davon ist gebaut.**

> [!abstract] Die Mitte bearbeitet, der Rand färbt, die Grenze verbindet
> Die OpenUtau-Samples sind die Grundlage. Der Schnatz spielt sie unbearbeitet, jedes Feld schickt sie durch Loris, durch RAVE oder durch beide. Am freien Rand eines Felds färbt ein FFT-Effekt, wo sich zwei Felder überlappen, verbindet sie ein FFT-Verbinder. Auf dem Handy läuft nie mehr als ein RAVE und eine FFT zugleich.
>
> ```mermaid
> flowchart TD
>   S["OpenUtau-Samples<br/>und Multiverb"] --> SN["Schnatz<br/>unbearbeitet"]
>   S --> L["Feld<br/>Loris"]
>   S --> R["Feld<br/>RAVE oder beide"]
>   L -->|Überlappen| V["FFT-Verbinder"]
>   R -->|Überlappen| V
>   L -.->|freier Rand| E["FFT-Effekt"]
>   R -.->|freier Rand| E
> ```

^blick

**Was hier steht:** woher der Klang der Handys M1 und M2 kommt, welcher Baustein an welchem Ort rechnet, wie sich zwei Felder verbinden und was höchstens gleichzeitig läuft.

**Was hier nicht steht:** wie die Felder liegen und gemischt werden, das steht in `specs\wwww-handy\steuerung.md`. Das Allpass-Netz der Stockwerke steht in `aufstieg.md`; es liegt hinter allem, was hier steht. Wie die Samples entstehen, steht in `zaehlen\max-bausteine\gesang\` und im Handoff `handoffs\2026-11-27-gesang-regeln.md`.

**Verwandt:** `specs\wwww-installation\kommunikation.md`, „Was wo läuft“ (die Bausteine des Handys einzeln), `specs\wwww-installation\modelle.md` (RAVE v1 auf dem Handy), `specs\wwww-installation\artefakte.md` (Kreuzsynthese, Residuum), `specs\wwww-handy\welt.md`, „Sein Klang“ (die Körner des Schnatzes).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| Gespräch mit dem Nutzer, 2026-11-27 | die Samples als Grundlage, der Schnatz unbearbeitet, Felder mit Loris, RAVE oder beiden, Effekte am Rand, Verbinder an der Grenze |
| Gespräche mit dem Nutzer, 2026-11-27 (`zaehlen\claude-log`, 22:30 bis 23:05) und 2026-12-30 | der Ring, die zwei Arbeiten als Pole, die Mitte |
| `specs\wwww-handy\steuerung.md` | Felder als Kugeln mit Radius, die Gewichte, das Zwischenraum-Preset |
| `aufstieg.md` | das Allpass-Netz am Ende der Kette, die Säulen über den Arbeiten |
| `specs\wwww-handy\welt.md`, „Sein Klang“ | die Körner des Schnatzes und die Karte, aus der sie kommen |
| `specs\wwww-installation\kommunikation.md`, `modelle.md` | RAVE v1 in onnxruntime-web neben RNBO, Loris spielt Teiltöne aus einer Analyse am PC |
| `specs\wwww-installation\artefakte.md` | Kreuzsynthese und Residuum als Verbinder |
| `raw\20260808 infos allgemein.md`, „fft“ | Bins nach Amplitude sortieren, Phasen für umkehrbares Rauschen, Logik zweier Spektren, Latent Generation |
| `handoffs\2026-11-27-gesang-regeln.md` | die Aufnahmen über den umgebauten Multiverb |

**Was die Vorlagen falsch machten:**

- `kommunikation.md` zählt Loris, RAVE und die FFT-Patches nebeneinander auf. Wie ihre Ströme sich treffen, sagt es nicht.
- `steuerung.md` mischt Presets, also Parameter. Zwei Verarbeitungswege lassen sich nicht als gewichtetes Mittel mischen, dafür braucht es einen Verbinder.
- Die Rechenlast steht dort pro Baustein. Was zählt, ist, was an einem Ort gleichzeitig läuft.

## Die Quelle

**Alles beginnt bei den OpenUtau-Samples aus dem Heft.** Dazu kommen ihre Aufnahmen über den umgebauten Multiverb: Effekte PTR, R-DDL-L, T-DDL und GAT, je drei Stellungen des Potis. Schnatz und Felder greifen auf dieselben Samples zu.

## Die Orte

| Ort | Was klingt |
|---|---|
| **Schnatz** | die Samples unbearbeitet, als Körner. Er ist das klare Original zwischen den verwandelten Feldern, so wie sein Spiegel die fernen Arbeiten klar zeigt (`welt.md`). |
| **Mitte eines Felds** | die Samples durch Loris, durch RAVE oder durch beide |
| **Freier Rand eines Felds** | dazu ein FFT-Effekt |
| **Überlappen zweier Felder** | ein FFT-Verbinder aus beiden Feldern |
| **Zwischenraum, keine Kugel** | das Zwischenraum-Preset aus `steuerung.md`, etwa ein Drone |
| **darüber, je nach Höhe** | das Allpass-Netz aus `aufstieg.md` |

## Die Felder

| Art | Was rechnet |
|---|---|
| **Loris** | Die Teiltöne der Samples sind vorab am PC analysiert. Das Handy spielt sie mit einer Oszillatorbank in RNBO. Loris kann selbst zwischen zwei Analysen morphen. |
| **RAVE** | RAVE v1 als ONNX in onnxruntime-web. Der Weg geht RNBO → JS → RAVE → RNBO. |
| **beide** | Die Zerlegung: Loris trennt jedes Sample am PC in einen Sinus-Teil und einen Rausch-Teil. Der Sinus-Teil spielt in der Oszillatorbank, der Rausch-Teil geht durch RAVE. Ein Feld mit beiden zählt als RAVE-Feld. |

## Der Ring der Felder

**Festgelegt vom Nutzer am 2026-12-30:** Es gibt zwölf Felder und zurzeit zwei Arbeiten, eine von Peter und eine von Johannes. Beide stehen in Feldern, einander gegenüber. Weitere Arbeiten füllen die anderen Felder, alle sind gleichberechtigt. Dass die beiden die Pole sind und der Ring erweiterbar bleibt, wollte er schon am 2026-11-27.

**Der Klang einer Arbeit kommt aus einem Gedicht** (Nutzer, 2026-12-30). Der Nutzer wählt es für jede Arbeit aus dem Heft Kommentarspalte „Himmel“, vertont mit OpenUtau und den Werkzeugen danach. Die Zuordnung steht später in der Datenbank, die es in dieser Form noch nicht gibt.

**Alles Weitere in diesem Abschnitt ist ein Vorschlag von Claude, außer dem Tausch beim Aufstieg und wo der Nutzer genannt ist,** aus den Gesprächen vom 2026-11-27 und 2026-12-30.

Die Felder folgen im Ring dem Tierkreis. Feuer und Luft wechseln sich mit Erde und Wasser ab, Regel 1 ist damit erfüllt.

### Was ein Feld von den anderen unterscheidet

| Achse | Was sie bestimmt |
|---|---|
| **Gedicht des Zeichens** (`welt.md`, „Sein Klang“) | welche Samples klingen |
| **Loris oder RAVE** (Regel 1) | wie sie bearbeitet werden |

### Leere Felder

**Festgelegt vom Nutzer am 2026-12-30:** Jedes leere Feld hat ein eigenes Gedicht. Der Wechsel von Loris und RAVE geht von Feld zu Feld weiter, ob eine Arbeit darin steht oder nicht. **Ein Feld klingt nur in seiner Kugel und nur nach dem, was zu ihm gehört.** Zwei Felder treffen sich allein dort, wo sich ihre Kugeln überlappen.

Verworfen: Die Arbeiten färben mit einer Klangsignatur auch die leeren Felder. Dann klänge ein Feld nach etwas, das nicht in ihm liegt.

### Felder mit Arbeit

**Festgelegt vom Nutzer am 2026-12-30:** In leeren Feldern steht der Klang ruhig, in Feldern mit Arbeit bewegt er sich mit dem Bild. Dass die Bewegung der Arbeiten den Klang beeinflusst, ist sein Gedanke, die drei Werte schlug Claude vor. **Jede Arbeit meldet Weite, Tempo und Wendung,** auch jede neue. Am Klang muss für sie nichts umgebaut werden.

| Wert | Bei Peter | Bei Johannes | Im Klang |
|---|---|---|---|
| **Weite** | Abstand der Bilder vom Körper | Abstand der Ebenen voneinander | Loris: Die Teiltöne rücken auseinander. RAVE: z1 verschiebt sich. |
| **Tempo** | wie schnell die Bilder fliegen | wie schnell sich die Ebenen bewegen | Die Silben folgen schneller oder langsamer aufeinander. |
| **Wendung** | Ein Bild stülpt sich beim Boost um. | Der Leuchttisch wechselt zum Schwarzlicht. | Eine Silbe klingt rückwärts. |

Steht eine Arbeit still, klingt ihr Feld so ruhig wie ein leeres. Pro Bild gehen nur diese drei Zahlen von JS an den Klang. Wie stark jeder Wert wirkt, entscheidet das Gehör.

### Wie sich der Ring füllt

| Arbeiten | Was geschieht |
|---|---|
| 2 | Sie stehen gegenüber, die zehn leeren Felder klingen mit ihren eigenen Gedichten. |
| 3 bis 12 | Eine neue Arbeit kommt in die größte Lücke, keine andere zieht um. |
| ab 13 | Alle 2.160 Atemzüge, also alle zwei Stunden, wechselt genau ein Feld: Die Arbeit, die am längsten im Ring steht, geht in den Friedhof (`welt.md`, W3). Die am längsten wartende nimmt ihr Feld ein. |

**Festgelegt vom Nutzer am 2026-12-30, vorgeschlagen von Claude.** Gebaut wird der Wechsel erst, wenn es mehr als zwölf Arbeiten gibt. Was er bedeutet:

- Keine Arbeit zieht innerhalb des Rings um. Der Wechsel wandert von Feld zu Feld und ist nach einem Tag einmal herum.
- Jede Arbeit steht 24 Stunden im Ring. Bei 13 Arbeiten wartet sie danach 2 Stunden, bei 24 Arbeiten 24 Stunden.
- Eine neue Arbeit kommt beim nächsten Wechsel dran, also spätestens nach zwei Stunden.
- Im Friedhof bleibt eine Arbeit besuchbar: Scan und Schild sind da, nur ihr Klang ist der Rest. So fehlt nie eine ganz.
- Wer gerade im Feld steht, behält die Arbeit, bis er es verlässt.
- Dass Peter und Johannes gegenüberstehen, gilt dann nicht mehr dauerhaft.

Verworfen: Peter und Johannes bleiben fest und nur die übrigen zehn Felder wechseln, denn dann sind nicht alle gleichberechtigt. Bei zwölf ist Schluss, denn dann ist der Ring nicht mehr offen. Zwei Arbeiten in einem Feld, denn nur diese beiden müssten teilen. Ein zweiter Ring, denn er gibt die Zwölf auf.

### Der Tausch beim Aufstieg

**Festgelegt vom Nutzer am 2026-12-30, vorgeschlagen von Claude.** Beim Durchgang durch eine Ebene tauschen alle Felder zugleich ihre Art: Loris wird RAVE, RAVE wird Loris. Der Wechsel zwischen Nachbarn bleibt, und auf der Ebene ist es still (`aufstieg.md`). Gegenüberliegende Felder haben dieselbe Art. Über jeder Arbeit hört man so nacheinander beide. Offen ist, was im Spalt geschieht, denn dort gibt es keine Stille.

### Die Mitte

**Der Ring verwandelt, der Schnatz lässt die Silben ganz, die Mitte trennt sie.** Festgelegt vom Nutzer am 2026-12-30. Die zeitliche Auflösung ist sein Gedanke: Vokale und Konsonanten trennen sich, Vokale werden Melodien, Konsonanten Rhythmen. Wie das im Einzelnen geht, steht in der Tabelle und ist ein Vorschlag von Claude.

| Punkt | Wie |
|---|---|
| **Am Rand der Mitte** | Der Vers jeder Arbeit klingt noch ganz. Nach innen blendet er über in seine zwei Teile. |
| **Vokale** | Sie werden lang gehalten und folgen der Tonfolge des Verses, aus der Richtung der Arbeit. |
| **Konsonanten** | Sie behalten ihre Reihenfolge und verteilen sich auf einen Atemzug: t, k, p als Schläge, s, sch, f als Rauschen. Jeder Vers hat eine andere Zahl, so entstehen Rhythmen gegeneinander. |
| **Blick** | Alle Arbeiten singen ihre Vokale. Rhythmen hört man nur von den höchstens drei, zu denen man schaut. |
| **Vorbereitet am PC** | Die Laute eines Verses einzeln geschnitten, Vokale als nahtlose Schleifen, dazu eine Notenliste. Das Handy spielt nur ab. |
| **Speicher** | etwa 1 MB pro Arbeit: 8 Vokale zu 0,5 s und 12 Konsonanten zu 0,1 s, 48 kHz, 32 Bit. Der ganze Vers kommt dazu. |
| **Was ruht** | Loris, RAVE und FFT. RAVE startet schon am Rand der Mitte wieder, mit Hysterese. |

**Der Schnatz spricht die Gedichte mit der eigenen Stimme des Nutzers, gesprochen statt gesungen** (Nutzer, 2026-12-30). Zuerst kommt ein Gedicht als Probe. Bis dahin spielt er die Aufnahmen aus OpenUtau und dem Multiverb. Wohin die Multiverb-Aufnahmen danach gehören, ist offen.

## Drei Regeln

**1. Zwei RAVE-Felder liegen nie nebeneinander.** Felder mit RAVE und Felder nur mit Loris wechseln sich ab. So trifft an jeder Grenze höchstens ein RAVE-Strom auf einen Loris-Strom, und der Verbinder hat immer dasselbe Paar. Ob zwei RAVE-Modelle auf einem Handy laufen, ist ohnehin offen (`modelle.md`). Bei zwölf Punkten passt der Tierkreis dazu: Feuer und Luft wechseln sich mit Erde und Wasser ab.

**2. Höchstens eine FFT zugleich.** Der FFT-Effekt gilt nur am freien Rand, an der Seite ohne Nachbarfeld. Zum Nachbarn hin blendet er aus, und der Verbinder übernimmt.

**3. Der Verbinder klingt nur, wo sich zwei Kugeln überlappen.** Nur dort laufen beide Felder ohnehin. Wo keine Kugel ist, bleibt das Zwischenraum-Preset.

## Die Verbinder

**Die Flugrichtung wählt den Verbinder.** JS kennt sie ohnehin, es kostet also nichts.

| Richtung | Verbinder | Was übrig bleibt |
|---|---|---|
| von Loris zu RAVE | AND | nur, worin beide Spektren übereinstimmen |
| von RAVE zu Loris | XOR | nur, worin sie sich widersprechen |

Dieselbe Grenze klingt hin und zurück anders. Weitere Verbinder für einzelne Grenzen: die Kreuzsynthese, also der Betrag des einen Felds mit der Phase des anderen, und das Residuum, also das Original minus RAVE.

**RAVE ist etwa 2048 Samples zu spät.** Der Verbinder verzögert den Loris-Strom um dieselbe Zeit. Sonst vergleicht er zwei gegeneinander verschobene Spektren.

## Die Effekte am Rand

| Effekt | Was er tut |
|---|---|
| **Bins nach Amplitude sortieren** | die lautesten Bins rücken nach unten, in den Sub-Bereich |
| **Phasen streuen** | macht den Klang zu Rauschen, das sich wieder zurückdrehen lässt |

**Latent Generation ist kein Effekt, sondern die Karte.** Jeder Frame der Samples liegt nach Helligkeit und Energie auf einer xy-Fläche, `fluid.mlpregressor~` füllt die Lücken. Sie wird am PC berechnet. Der Schnatz liest daraus seine Körner (`welt.md`).

**Digitale Artefakte wie Aliasing oder weniger Bits gibt es auf dem Handy nicht**, festgelegt am 2026-12-30. Das Handy ist das Nahe in der Hand, Aliasing heißt Entfernung und gehört dem Raum (`specs\wwww-installation\artefakte-digital.md`, „Welches Artefakt wo sitzt“).

## Was höchstens gleichzeitig läuft

Schnatz-Körner, zwei Felder, ein RAVE, eine FFT und das Allpass-Netz. Diese Obergrenze wird auf einem echten Handy neben three.js gemessen, bevor ein Klang gestimmt wird.

## Weitere Netze, nur als Vorschlag

Von Claude am 2026-11-27 vorgeschlagen, vermerkt am 2026-12-30 auf Wunsch des Nutzers. E geht auf seinen Gedanken vom 2026-11-27 zurück: „loris und rave miteinander interagieren zu lassen wäre auch spannend für ein noch komplexeres netzwerk“. Danach wählte er wegen der Rechenlast neben three.js die Fassung oben. **Nichts davon ist entschieden,** es gelten die Orte, Felder und Regeln oben.

| Netz | Wie es läuft | Verhältnis zu dem, was gilt |
|---|---|---|
| **A · Stern** | Schnatz, Loris und RAVE bekommen dieselben Samples und laufen getrennt, die Position mischt sie. | Der Grundriss gilt schon. Bei A fehlt der Verbinder: Loris und RAVE begegnen sich nie. |
| **B · Kette** | Jedes Sample läuft erst durch Loris, dann durch RAVE, dann durch das Allpass-Netz. | Loris formt vor, RAVE gibt die Klangfarbe. Die Silben sind am Ende kaum zu erkennen. |
| **D · Tiefe nach Stockwerk** | An der Arbeit klingt das Sample pur. Stockwerk 1 bringt Loris dazu, 2 RAVE, 3 den Verbinder, der Spalt die Rückkopplung. | Dann entscheidet die Höhe, was rechnet, statt des Felds. |
| **E · Rückkopplung** | Loris und RAVE beeinflussen sich gegenseitig: Die Oszillatorbank von Loris geht in den Eingang von RAVE. Was RAVE anders macht, der XOR-Rest, geht mit einer Verstärkung unter 1 zurück zu Loris. Dazu steuern Tonhöhe, Lautstärke und Rauschanteil der Teiltöne z1 bis z4 von RAVE. | Am teuersten und am schwersten zu stimmen. Jeder Umlauf bringt etwa 2048 Samples Verzögerung mit. Die Steuerung von z1 bis z4 geht auch allein, ohne den Rückweg. |

C, die Zerlegung in Sinus-Teil und Rausch-Teil, gilt schon in Feldern mit beiden („Die Felder“).

## Offen

- **Die Reihenfolge der zwölf Felder im Ring.** Vorschlag: der Tierkreis („Der Ring der Felder“). Regel 1 verlangt, dass sich RAVE- und Loris-Felder abwechseln.
- **Welches Gedicht zu welcher Arbeit gehört.** Der Nutzer wählt es („Der Ring der Felder“).
- **Wie die Datenbank das Gedicht zu einem Werk hält.** `specs\wwww-netz\daten.md` kennt Werke, aber keine Zuordnung von Werk und gesungenem Stück.
- Ob die getrennten Vokale und Konsonanten in der Mitte tragen. Das entscheidet eine Hörprobe mit einem Vers.
- **Welches Gedicht in einem Feld mit Arbeit klingt,** das des Zeichens oder das der Arbeit. Vom Nutzer am 2026-12-30 zurückgestellt.
- **AND und XOR zuerst als Hörprobe in Max,** mit einem Test-Sample aus OpenUtau und dem RAVE-Dummy. Sie zeigt, was zwischen Loris und RAVE wirklich übrig bleibt.
- **Loris hat in der Reihenfolge keinen eigenen Schritt.** Vorher ist zu klären, welches Material analysiert wird.
- **Ein leerer RNBO-Export auf einem echten Handy als allererste Messung,** vor dem ersten Klang. In `zaehlen\wwww-ausstellung\REIHENFOLGE.md` kommt die Messung erst mit Handy 5.
- Das RAVE-Training dauert Tage und kann neben allem anderen laufen. Für die Samples reichen Name, Tags und eine Opus-Fassung, die Datenbank muss dafür nicht fertig sein.
- Ob auch Loris aus der Karte des Schnatzes liest: Der Ort im Feld wählt dann, welche Teiltöne klingen.
- Welches Feld welche Art bekommt.
- Wie AND und XOR auf Beträgen genau rechnen: mit einer Schwelle pro Bin oder mit Minimum und Differenz.
- Wie viele Teiltöne die Oszillatorbank auf dem Handy tragen kann.
- Worauf RAVE v1 für das Handy trainiert wird (`modelle.md`).
- Ob der Schnatz durch das Allpass-Netz läuft, offen in `aufstieg.md`.
