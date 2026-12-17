---
tags: [spec, wwww-installation, wwww-handy, schnitte, versuch]
created: 2026-10-23
topic: 'Harte Schnitte in Handy-Audio, Installations-Audio und Bild-Schleife -- woran der Besucher hoert und sieht, welche seiner Aktionen welchen Algorithmus ausloest'
verification: 'Im Gespraech am 2026-10-23 entwickelt. Alles hier ist ein Versuch und kann verworfen werden. "Gewaehlt" heisst: vom Nutzer als Versuch ausgewaehlt. Nichts gebaut, nichts gehoert. Zahlen zur Wahrnehmung aus Roads, Microsound (2002), mit Seitenangabe. Am 2026-11-30 die Pausen im Bild in Millisekunden, die Variante Zuruecksetzen, der Schnitt als Messung (vom Nutzer) und der Bild-Anteil als Kamera-Aktion ergaenzt; Zuruecksetzen statt Vergessen vom Nutzer gewaehlt. Am 2026-12-17 die Leiter ins Bild uebersetzt, zwei Fassungen fuer Handy und Beamer, vom Nutzer gewaehlt; die Grenze des Auges nach dem Blochschen Gesetz, nicht aus Roads.'
---

# Schnitte, auch Dropouts — woran man die Algorithmen hört

Stand 2026-12-01. **Alles hier ist ein Versuch.** **Dropout** ist ein zweiter Name für einen Schnitt, vom Nutzer am 2026-12-01; beide Wörter meinen dasselbe. Nichts ist gebaut, nichts gehört, jede Zeile darf wieder fallen.

> [!abstract] Jede Aktion des Besuchers schneidet hart in alle drei Kanäle
> Die Länge des Schnitts sagt, welche Aktion es war: 1 ms für einen Tap bis 3,33 s für einen Fang vom Raummikrofon. Das Handy setzt aus, die Installation fügt einen Impuls ins FDN ein, im Bild wird es schwarz und wächst aus dem Raum neu. Alles ist ein Versuch.
>
> ```mermaid
> flowchart TD
>   subgraph Leiter[Je mehr Körper, desto länger]
>     direction TB
>     K["Klick · 1 ms<br/>Tap auf ein Werk"] --> P["Pop · 4 ms<br/>Wischen, Echolot"] --> B["Bruch · 20 ms<br/>Feldgrenze"] --> S["Splitter · 80 ms<br/>Schütteln, Boost"] --> A["Atemzug · 3,33 s<br/>Fang vom Raummikrofon"]
>   end
>   Leiter -->|Lücke| H["Handy:<br/>der eigene Klang<br/>setzt aus"]
>   Leiter -->|Einfügung| I["Installation:<br/>ein Impuls<br/>ins FDN"]
>   Leiter -->|Zurücksetzen| V["Bild:<br/>schwarz, wächst<br/>aus dem Raum"]
> ```

^blick

**Was hier steht:** welche Schnittlängen es gibt, wie jeder Kanal schneidet und wie die Dauer-Algorithmen Fliegen und Gyro schneiden.

**Was hier nicht steht:** die Gesten selbst. Die stehen in `specs\wwww-handy\steuerung.md`. Die drei Schleifen stehen in `kommunikation.md`.

**Quelle:** Curtis Roads, *Microsound*, MIT Press 2002, in `zaehlen\quellen\scans\mathe\`.

---

## Was Roads vorgibt

Nur Längen, die in verschiedene Kategorien der Wahrnehmung fallen, sind unterscheidbar. Das sind etwa fünf.

| Länge | was man hört | Roads |
|---|---|---|
| unter 2 ms | ein Klick. Die Länge ist nicht hörbar, nur die Klangfarbe | S. 24 |
| 4 ms Lücke in einem Sinus | ein Pop. In rosa Rauschen unhörbar | S. 23 |
| 20 ms Lücke | der Ton bricht in zwei, wie doppelt angeschlagen | S. 23 |
| 14–45 ms Inhalt | ab hier hat ein Stück Klang eine Tonhöhe | S. 24 |
| etwa 20 Impulse pro Sekunde | sie verschmelzen zu einem Ton | S. 23 |

**Ein gleichbleibender Reiz wird ignoriert, Transienten ziehen die Aufmerksamkeit an** (S. 237). Deshalb schneidet ein Dauer-Algorithmus nur, wenn sich etwas ändert.

## Die Leiter — gewählt als Versuch

Je mehr Körper handelt, desto länger der Schnitt: Finger, Hand, Weg, Körper, Raum.

| Stufe | Länge | Aktion |
|---|---|---|
| Klick | 1 ms | Tap auf ein Werk; hell 0,25 ms: Tap ins Leere, Doppeltap; dumpf 2 ms: Tap auf den Schnatz; „Eintreten“ |
| Pop | 4 ms | Wischen, Echolot, Lesezeichen, ein ☉ senden |
| Bruch | 20 ms | eine Feldgrenze überfliegen, mit der Hysterese aus `steuerung.md`; in einen Mikroraum und zurück; M1 loslassen; ein Wechsel des Echos `k` |
| Splitter | 80 ms | Schütteln, Boost; die Kamera: den Teppich betreten, durchgehen |
| Atemzug | 3,33 s | ein Fang vom Raummikrofon, das Tor aus `kommunikation.md`; eine Erinnerung ✶, wenn sie wiederläuft |

**Jede Handlung bekommt einen Dropout,** vom Nutzer am 2026-12-01: Er ist der Moment, in dem man sich bewusst wird, dass ein Algorithmus arbeitet. Gesten, die andauern, schneiden in Rasten nur auf dem Handy, wie die Ratsche unten. Zustände wie Stillhalten haben keinen. Die Zuordnung jeder Handlung steht in `interaktionen.md`. Die Einträge nach „;“ sind Vorschläge von Claude vom selben Tag.

Das Bild dazu steht oben im Blick.

## Wie jeder Kanal schneidet — gewählt als Versuch

Eine Aktion schneidet in allen drei Kanälen zugleich, mit derselben Stufe.

| Kanal | Art | was der Besucher erlebt |
|---|---|---|
| Handy | **Lücke**: der eigene Klang setzt hart aus | ein Schnitt in seinen eigenen Klang |
| Installation | **Einfügung**: ein harter Impuls in der Länge der Stufe geht ins FDN | das FDN wiederholt den Schnitt als abklingende Echos |
| Bild | **Zurücksetzen**: der Beamer zeigt Schwarz, der Speicher in Jitter wird geleert, die Kamera filmt weiter | das ganze Bild oder ein Streifen verschwindet, danach wächst das Feedback über Sekunden aus dem, was gerade vor der Wand steht |

In der Installation wird eingefügt statt ausgespart. Der Teppich ist rauschartig, darin verschwindet eine 4-ms-Lücke (S. 23).

Im Bild wirkt der Schnitt auf das ganze Bild (Nutzer, 2026-10-23), solange wenig im Raum geschieht. Wie es sich bei mehr Aktionen in Streifen teilt, steht weiter unten. Ein Beamerbild dauert bei 60 Hz 16,7 ms. Kürzer kann das Bild nichts zeigen. Bis 2026-12-17 wurden Klick, Pop und Bruch deshalb alle zu einem Bild Pause, und das Bild unterschied nur drei Stufen.

**Übersetzt statt abgeschnitten, gewählt am 2026-12-17.** Das Auge hat dieselbe Grenze wie das Ohr, nur höher. Unter etwa 2 ms hört man keine Länge, sondern eine Klangfarbe; unter etwa 100 ms sieht man keine Länge, sondern eine Stärke. Ein Schwarz von 50 ms wirkt wie ein schwächeres langes, nicht wie ein kürzeres (Blochsches Gesetz). Darüber unterscheidet das Auge Längen grob in Dreierschritten. Daraus folgen zwei Fassungen. **Handy** und Peters Arbeit: fünf Längen, die das Auge sicher auseinanderhält, immer ganz schwarz; dort handelt nur einer. **Beamer**: Was kürzer als 100 ms ist, wird schwächer statt kürzer, wie der Klick im Ohr; so bleibt es bei „kurz“ unter „Hinausgeworfen?“, wo zehn Besucher zugleich handeln. Gebaut im Baustein `zaehlen\three-bausteine\dropout\` als `LEITER_BILD`.

**Die Pause steht seit 2026-11-30 in Millisekunden, nicht in Bildern.** Die Bildrate ist nicht gemessen. Läuft Jitter neben Magenta RT2 nur mit 40 Bildern pro Sekunde, dauerten „200 Bilder“ 5 s statt 3,33 s. Die Spalte „bei 60 Hz“ ist nur die Umrechnung.

| Stufe | Länge im Klang | Pause auf dem Handy | Pause auf dem Beamer | bei 60 Hz, Handy / Beamer |
|---|---|---|---|---|
| Klick hell, Klick, Klick dumpf | 0,25, 1, 2 ms | ein Bild, ganz schwarz | ein Bild, 35, 50, 65 % dunkler | 1 / 1 Bild |
| Pop | 4 ms | 100 ms | ein Bild, 85 % dunkler | 6 / 1 Bilder |
| Bruch | 20 ms | 300 ms | ein Bild, ganz schwarz | 18 / 1 Bilder |
| Splitter | 80 ms | 1 s | 80 ms | 60 / 5 Bilder |
| Atemzug | 3,33 s | 3,33 s | 3,33 s | 200 / 200 Bilder |

Nach Schwarz braucht die Schleife einen **Keim**, aus dem sie wieder wächst: Licht im Raum, Menschen im Bild, oder ein Rest, den der Rechner beimischt. Ohne Keim sieht die Kamera einen schwarzen Beamer und bleibt schwarz. wwww hat keinen dunklen Raum (`raum.md`), dort ist das Raumlicht immer ein Keim.

Die Variante **Halten** wäre: Die Kamera friert ihr letztes Bild ein, statt Schwarz zu zeigen. Das Bild steht still und läuft danach weiter, es baut sich aber nicht neu auf. Sie ist nicht gewählt und bleibt als Vergleich im Test.

**Zurücksetzen**, gewählt als Versuch am 2026-11-30, davor stand hier „Vergessen“: Der Beamer zeigt Schwarz, der Speicher in Jitter wird geleert, aber die Kamera schaut weiter zu. Endet die Pause, beginnt die Schleife mit dem Bild, das die Kamera genau in diesem Moment sieht. Ein Beispiel: Ein Fang vom Raummikrofon, 3,33 s Schwarz. Eine Besucherin steht vor der Wand. Am Ende der Pause sieht die Kamera die Wand, das Raumlicht und ihren Umriss, und das Feedback wächst aus ihrem Umriss neu. Wie eine Tafel, die gewischt wird, während jemand davorsteht: Das erste neue Bild darauf ist sein Schatten. Die Variante **Vergessen** war: Die Kamera pausiert, der Beamer zeigt Schwarz. Die Schleife sieht den Raum während der Pause nicht, und was mit dem Speicher geschieht, stand nicht fest. Sie widerspricht der Messung unten: Messen kann die Kamera nur, wenn sie im schwarzen Moment filmt. Sie ist nicht mehr gewählt.

**Jeder Schnitt ist eine Messung,** vom Nutzer am 2026-11-30. In jedem schwarzen Bild sieht die Kamera die Wand ohne Projektion: nur Raumlicht und Menschen. Daraus kommen der Wert für das Raumlicht und das Bild, gegen das der Bild-Anteil rechnet. Die Schleife eicht sich so bei jeder Aktion neu. Einzelheiten in `bild-schleife.md`, „Jeder Schnitt ist eine Messung“.

**Die Menge der Aktionen im Raum teilt das Bild in senkrechte Streifen** (Nutzer, 2026-10-23). Gezählt werden die Aktionen der letzten 10 s aus allen drei Quellen: Handys, Kamera, Raummikrofon. Gezählt wird nicht, wie viele Handys verbunden sind. Eine Aktion in 10 s: ihr Schnitt pausiert das ganze Bild. Vier Aktionen: das Bild hat vier Streifen, und jeder Schnitt pausiert nur einen. Je mehr im Raum geschieht, desto feiner wird das Bild geteilt.

Was als eine Aktion zählt:

| Quelle | eine Aktion ist |
|---|---|
| Handy | ein Schnitt der Leiter: Tap, Wischen, Feldgrenze, Schütteln, Boost |
| Kamera | der **Bild-Anteil** steigt über eine Schwelle, mit Hysterese wie bei der Feldgrenze. Der Bild-Anteil ist das Kamerabild minus das Bild, das Max an den Beamer geschickt hat: Was übrig bleibt, tut der Raum dazu. Zwei Kamerabilder nacheinander abzuziehen, reicht nicht, denn das Feedback bewegt sich von selbst (`bild-schleife.md`, „Der Bild-Anteil“). Geändert am 2026-11-30, davor: „die Bewegung im Bild“. |
| Raummikrofon | der Raum-Anteil steigt über die Schwelle aus `kommunikation.md`, auch wenn das Tor nach einem Fang noch gesperrt ist |

Wegmarken und Ratsche zählen nicht. Sie schneiden nur auf dem Handy und kämen auf Dutzende pro Sekunde.

Ein Fang vom Raummikrofon zählt mit, pausiert aber immer das ganze Bild. Er gehört dem ganzen Raum.

## Hinausgeworfen? — gewählt am 2026-12-02

Im Kolloquium am 2026-12-01 fiel der Einwand: Bei Schnitten und schwarzen Bildern fühlt sich der Besucher vielleicht einfach hinausgeworfen. **Entschieden: hart bleiben.** Der Entzug ist gewollt, Rebentischs Freiheit zum Objekt ist Entzug. Vertretbar ist er, weil er kurz ist, angekündigt wird und die Rückkehr persönlich ist:

| Was | Wie |
|---|---|
| **kurz** | Lange schwarz wird es nur beim Atemzug, 3,33 s, und nur wenn der Raum laut wird. Die anderen Dropouts dauern ein Bild bis 80 ms. Der Teppich verstummt nie, im FDN wird ein Impuls eingefügt. Das gilt für den Beamer; auf dem eigenen Handy dauern sie seit 2026-12-17 bis 1 s („Wie jeder Kanal schneidet“). |
| **angekündigt** | Auf den Blättern „barfuß“ steht: „Wird es schwarz, atme einmal. 3,33 s.“ (`aufbau.json`, `O9`). Aus dem Schwarz wird ein gemeinsamer Atemzug. |
| **ein Anker bleibt** | Schwarz wird nur das Bild der Schleife. M1 und V4 bleiben hell, der Blick hat immer einen Ort. |
| **die Rückkehr ist persönlich** | Nach dem Schwarz wächst das Bild aus dem, was vor der Kamera steht. Das erste neue Bild ist der eigene Umriss: Man ist der Keim, aus dem es neu wird. |

Nicht gewählt: seltener schwärzen, etwa höchstens ein Atemzug in 30 s.

## Fliegen und Gyro — gewählt als Versuch

Beide schneiden **nur auf dem Handy**. In Installation und Bild erscheint vom Fliegen nur der Bruch an der Feldgrenze. Fliegen zehn Besucher und jeder Klick ginge auf die Genelecs, fände niemand seinen eigenen wieder.

**Fliegen — Wegmarken.** Pro Zehntel eines Feldradius Flugstrecke ein harter Klick. Langsam einzelne Klicks, ab etwa 20 pro Sekunde ein Ton, dessen Höhe die Geschwindigkeit ist.

**Gyro — Ratsche.** Alle 15° Drehung ein harter Klick. Zu einem Feld hin werden die Rasten feiner: 15°, 5°, 1°. Stillhalten ist still.

**Lauschen** (Stillhalten ab 0,4 s) ist der einzige Zustand ohne Schnitt auf dem Handy.

### Warum der harte Schnitt die Klangfarbe trägt

Zwei Wege, beide aus Roads, auf Schnitte übertragen.

**Ein einzelner Klick** hat keine hörbare Länge, aber eine Klangfarbe (S. 24). Unter 2 ms wird die Länge der Pause zur **Helligkeit**: je kürzer, desto heller und leiser. Das ausgeschnittene Stück ist der Klick, und ein Stück der Länge T hat seine Energie unterhalb von etwa 1/T.

| Pause | Samples bei 48 kHz | Energie bis etwa | klingt wie |
|---|---|---|---|
| 2 ms | 96 | 500 Hz | dumpfes „tock“ |
| 1 ms | 48 | 1 kHz | Klopfen |
| 0,5 ms | 24 | 2 kHz | „tick“ |
| 0,25 ms | 12 | 4 kHz | helles „tsk“, etwa 12 dB leiser als 1 ms |

Die Tabelle ist hergeleitet, nicht gehört. Für einen eingefügten Impuls im FDN gilt sie genauso.

Dazu färbt das **Material**: Die Ratsche schneidet in die Mischung, die der Besucher gerade hört. In einem tiefen Feld klingt der Klick dumpf, in einem hellen hell, er trägt die Farbe des Orts. Bei einem tiefen Drone hängt die Lautstärke davon ab, wo die Pause die Welle trifft: am Wellenberg laut, im Nulldurchgang fast nichts. Abhilfe: den Schnitt bis zum nächsten Wellenberg verzögern, bei 100 Hz höchstens 5 ms.

**Eine Kette von Klicks** ist wie ein Pulsar-Zug (S. 138). Die Rate ergibt die Tonhöhe, die Länge des einzelnen Impulses einen **Formanten**, beide getrennt steuerbar. Übertragen: Bei den Wegmarken ist die Fluggeschwindigkeit die Tonhöhe, die Schnittlänge die Klangfarbe. 1 ms liegt bei einem Formanten um 1 kHz, 4 ms um 250 Hz.

Ob die Übertragung von Pulsaren auf Lücken in einem laufenden Klang trägt, ist ungeprüft.

## Zu testen

| Was | Wie | Warum |
|---|---|---|
| **Füllung** statt Lücke | die Lücke wird mit dem Klang ihres Auslösers gefüllt: ein Fang mit Raummikrofon, eine Handy-Aktion mit Handyklang | der Schnitt zeigt seine Ursache. Hörbar erst ab etwa 14 ms (S. 24), also nicht bei Klick und Pop |
| Blindtest der Leiter | die fünf Stufen auf dem Teppich vorspielen, sortieren lassen | was verwechselt wird, darf nicht zwei Aktionen tragen |
| Blindtest der Leiter im Bild | die Stufen auf Handy und Beamer zeigen, sortieren lassen; auf dem Beamer vor allem die drei Klicks und den Pop, die nur in der Stärke verschieden sind | ob die Übersetzung trägt; die 100 ms als Grenze sind übernommen, nicht gemessen |

## Offen

- **Das Fenster von 10 s.** Gewählt, weil das Feedback etwa so lange zum Neuaufbau brauchen dürfte. Nicht gemessen.
- **Welcher Streifen pausiert.** Reihum von links nach rechts, oder nach der Stelle, an der die Kamera die Bewegung sieht. Die zweite Lösung gibt es nur für die Kamera, Handy und Mikrofon haben keine Stelle im Bild. Offen.
- ~~**Welche Stufe die Kamera schneidet.**~~ Splitter, 80 ms, weil der ganze Körper handelt. Mit der Liste in `interaktionen.md` am 2026-12-01 bestätigt.
- ~~**Wofür die Helligkeit dient.**~~ Eine Unterstufe des Klicks: hell 0,25 ms, mittel 1 ms, dumpf 2 ms (`interaktionen.md`, seit 2026-12-01). Ob man sie unterscheidet, zeigt der Blindtest.
- **Gleichzeitigkeit.** Beamer und Kamera verzögern das Bild. Wie weit ein Schnitt im Bild hinter dem im Klang liegen darf, damit beide als ein Ereignis gelten, ist nicht gemessen. Ein Beispiel: Braucht ein Umlauf 5 Beamerbilder, kommt das Schwarz 83 ms nach dem Schnitt im Klang. Die Umlaufzeit misst der Blink-Test in `bild-schleife.md`, „Zeit im Kreis“.

## Nicht verfolgt

| Was | Warum |
|---|---|
| waagerechter Streifen im Bild: seine Höhe ist die Länge des Schnitts | der Nutzer will, dass der Schnitt das ganze Bild trifft, geteilt wird nur nach der Menge der Aktionen |
| Besucher und System unterscheiden, durch Takt, Muster oder Helligkeit | die Leiter trennt die Arten der Aktion schon, das Handy trennt mich von den anderen |
| weiche Flanke, 1 ms Blende | der Nutzer will den harten Schnitt, weil er die Klangfarbe trägt |
| Integrate-and-Fire: Bewegung füllt einen Speicher, voll schneidet er | Wegmarken und Ratsche gewählt |
| nur die Ränder: Beginn, Ende und Umkehr einer Bewegung schneiden | Wegmarken und Ratsche gewählt |
