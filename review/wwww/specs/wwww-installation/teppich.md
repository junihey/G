---
tags: [spec, wwww-installation, fdn, teppich]
created: 2026-09-28
updated: 2026-12-30
topic: 'Der Rauschteppich des Installationsrechners -- er entsteht aus den Antworten der Modelle auf die Handys, laesst jede einmal als erstes, zweites oder drittes Echo erklingen, verschluckt sie und umhuellt die Installation; die drei Genelec sind der Raum, ein vierter Lautsprecher ist die Zeit'
verification: 'Zweck, Modelle, das Erklingen als Echo, die Wahl des Echos durch die Hoerweite und die Wiederkehr vom Nutzer im Gespraech am 2026-09-28 und 2026-09-29 festgelegt. Der Raum als vierte Stimme statt ACE-Step am 2026-10-15. Aufteilung der Leitungen, Verschlucken und Zuordnung der Verfahren aus denselben Sitzungen, nicht bestaetigt. Raum und Zeit mit zwei Netzen und einem vierten Lautsprecher, die Fehler im Ruecklauf, die verfaelschte Wiederkehr und die Einspeisung ueber eine Rampe am 2026-11-29 vom Nutzer festgelegt, von Claude vorgeschlagen. Dass ein Fehler rueckwaerts mit 1/g waechst, von Claude gerechnet, nicht gemessen. Die Trennung von Klang-Patch und Bild-Patch am 2026-12-10 vom Nutzer festgelegt, von Claude vorgeschlagen. Aliasing als Entfernung am Abgriff der Stimmen-Leitung am 2026-12-30 vom Nutzer festgelegt, von Claude vorgeschlagen; Takte und Tiefpaesse sind Startwerte. Nichts gebaut, nichts gehoert.'
---

# Teppich — das Rauschen, das die Installation umhüllt

Stand 2026-12-30. **Nichts davon ist gebaut.**

> [!abstract] Der Teppich entsteht aus dem, was er verschluckt
> Er hat keinen eigenen Rauschgenerator. Magenta RT2, AFTER und SA3 antworten auf die Handys, der Raum kommt in Fängen vom Mikrofon dazu. Jede Antwort erklingt einmal als Echo auf den drei Genelec und versinkt dort im Teppich, in Netz B. Beim Kollaps läuft eine Kopie, Netz A, auf einem vierten Lautsprecher zurück, holt eine Antwort verfälscht wieder und speist ihre zweite Fassung in Netz B ein. Die Aufteilung der 16 Leitungen im Bild ist ein Vorschlag.
>
> ```mermaid
> flowchart TD
>   H[Handys] -->|OSC| MOD[Modelle]
>   MOD --> S[Netz B, Gruppe 0<br/>4 Stimmen]
>   MIC[Raummikrofon] -->|Fang| S
>   S -->|Echo k| G1
>   S -->|Echo k| G2
>   S -->|Echo k| G3
>   S <-->|Lage 3| T1[Gruppe 1<br/>Punkte 1–4]
>   S <-->|Lage 4| T2[Gruppe 2<br/>Punkte 5–8]
>   T1 <-->|Lage 4| T3[Gruppe 3<br/>Punkte 9–12]
>   T2 <-->|Lage 3| T3
>   T1 --> G1[Genelec 1]
>   T2 --> G2[Genelec 2]
>   T3 --> G3[Genelec 3]
>   T3 -.->|Kollaps: Kopie| A[Netz A<br/>die Zeit]
>   A --> V[vierter<br/>Lautsprecher]
>   A -.->|Rampe| T3
> ```

^blick

**Was hier steht:** was für den Teppich von wwww entschieden, vorgeschlagen und offen ist.

**Was hier nicht steht:** wie Rauschen aus einer Schleife entsteht und wie ein Klang darin versinkt. Das erklärt `learning\max-msp\fdn-6-rauschen-aus-der-schleife.md`, aufbauend auf den Teilen 1 bis 4 derselben Reihe. Verweise wie „Teil 6 §5“ zeigen dorthin. Die Liste aller sieben Teile steht in `fdn.md`.

**Verwandt:** `fdn.md` (das Netz), `modelle.md` (welches Modell wo rechnet), `kommunikation.md` (Handys, Mikrofon, Genelec), `specs\wwww-handy\steuerung.md` (Gesten, die 12 Punkte), `specs\wwww-main\morphing.md` (das Versinken als gebackene Tabelle; ein Vorschlag).

---

## Woraus gebaut wird

| Quelle | Was übernommen wird |
|---|---|
| `learning\max-msp\fdn-6-rauschen-aus-der-schleife.md` | Phasen- und Spektralrauschen, Rausch-Leitungen, das Versinken als `k`-tes Echo, Umhüllen |
| `learning\max-msp\fdn-4-freeze-und-rueckwaerts.md` | Freeze, Rückwärtslauf mit und ohne Abzug, wie weit er reicht, die trockene Wiederkehr (§18), welcher Baustein zurück taugt (§16) |
| `learning\max-msp\fdn-3-drehen-statt-ueberblenden.md` | der Butterfly mit seinen Lagen, der Regler `d` |
| `learning\max-msp\noise-invertierbarkeit.md` | welche Rechnung nicht umkehrbar ist, und wie stark eine Umkehrung Fehler verstärkt |
| `specs\wwww-performance\setup.md` | der vierte Lautsprecher, den die Performance für den Geist ohnehin aufstellt |

**Was die Vorlagen falsch machten und der Teppich nicht:**

- `fdn-4` führt nicht umkehrbare Bausteine nur als „bleibt draußen“. Netz A nimmt sie absichtlich herein, für eine Erinnerung, die nicht stimmt.
- `fdn-4` §11 sagt nur für den Tiefpass, dass rückwärts der Rundungsfehler wächst. Mit der Dämpfung wächst jeder Fehler mit `1/g`, auch ein absichtlicher. Netz A setzt seine Fehler deshalb erst kurz vor das Ziel.
- In der Performance steht der vierte Lautsprecher nur für den Geist. Hier ist er die Zeit, und die drei Genelec bleiben der Raum.

---

## Festgelegt

| Was | Wie | Seit |
|---|---|---|
| Zweck des Installationsrechners | ein Rauschteppich, der die Installation umhüllt und die Atmosphäre gibt | 2026-09-28 |
| Stimmen | Magenta RT2, AFTER und SA3 antworten auf die Handys. Der Raum kommt in Fängen vom Raummikrofon dazu (`kommunikation.md`). ACE-Step läuft nicht live. | 2026-09-28, geändert 2026-10-15 |
| Verschlucken | der Teppich verschluckt und umhüllt die Antworten immer wieder | 2026-09-28 |
| **Erklingen als Echo** | Eine Antwort erklingt nicht trocken, sondern aus dem Netz: als erstes, zweites oder drittes Echo. Hörbar ist nur dieses eine Echo. | 2026-09-29 |
| **Wahl des Echos** | Die **Hörweite** wählt, welches Echo hörbar wird. Die Besucherin stellt sie mit zwei Fingern ein, indem sie sie auseinander- oder zusammenzieht (`specs\wwww-handy\steuerung.md`). Eng heißt Echo 1, nah und klar. Weit heißt Echo 3, fern und verändert. Bei gleicher Hörweite kommt dasselbe Echo. | 2026-09-29 |
| **Wiederkehr** | Danach erklingt sie nur noch im Teppich. Wieder auftauchen kann sie erst, wenn sich die Wolke zurückrechnet, auf dem vierten Lautsprecher. | 2026-09-29, geändert 2026-11-29 |
| **Wiederkehr, wie Netz A sich erinnert** | Netz A hält im Fenster an, in dem die Antwort ganz in ihrer Stimmen-Leitung lag, und kehrt um. Die Antwort erklingt vorwärts, mit dem Teppich darunter, so wie Netz A sie erinnert. Bei `ε` = 0 klingt sie, wie das Modell sie gemacht hat. Je stärker die Fehler, desto mehr ist erfunden. Bis zum 2026-11-29 stand hier: trocken und unverändert. | 2026-09-29, geändert 2026-11-29 |
| Maschine | das FDN aus `fdn.md`: Hadamard-Weg, 16 Leitungen, zwei Netze | 2026-09-28, geändert 2026-11-29 |
| **Raum und Zeit** | Die drei Genelec sind der Raum, ein vierter Lautsprecher ist die Zeit. Siehe den Abschnitt unten. | 2026-11-29 |
| **Klang getrennt vom Bild** | Der Teppich liegt im Klang-Patch, Jitter im Bild-Patch. Die beiden reden nur über OSC auf `127.0.0.1` miteinander (`bild-schleife.md`, „Was für den Bau gilt“). | 2026-12-10 |
| **Aliasing heißt Entfernung** | Echo 1 klingt ohne Artefakt, Echo 2 und 3 bekommen Aliasing, Echo 3 mehr. Es sitzt am Abgriff der Stimmen-Leitung. Was im Netz weiterkreist, bleibt sauber. Weniger Bits gibt es nur in Netz A, dort heißen sie falsche Erinnerung (`fdn.md`). | 2026-12-30 |

### Raum und Zeit: zwei Netze, vier Lautsprecher

Festgelegt am 2026-11-29. Die Uhrzeiten unten sind ein Beispiel.

**Im Raum versinkt jede Antwort. Aus der Zeit kehrt eine Antwort einmal zurück, umgeben von einem falsch erinnerten Teppich. Danach geht diese Erinnerung zurück in den Raum und versinkt dort noch einmal.**

| Teil | Was es ist | Wo es klingt |
|---|---|---|
| **Netz B** | das FDN aus `fdn.md` mit 16 Leitungen. Es läuft immer vorwärts und rechnet nie zurück. | Genelec 1–3 |
| **Netz A** | eine Kopie von Netz B, die nur beim Kollaps entsteht. Es läuft zurück, gibt die Wiederkehr aus, läuft anders vorwärts bis zum Kollaps nach seiner eigenen Uhr, hält dort an und wird in Netz B umgefüllt. | vierter Lautsprecher |
| **Vierter Lautsprecher** | spielt die 16 Leitungen von Netz A zusammengemischt. Sonst schweigt er. | sein Ort ist offen |

**Ein Beispiel:** Eine Besucherin an Punkt 2 hört weit. RT2 antwortet mit 2 s, die Stimmen-Leitung ist 3 s lang, die Nachhallzeit 60 s.

**Netz A hat zwei Uhren.** Die echte Uhr im Raum läuft immer vorwärts. Die Uhr in Netz A sagt, bei welchem Zeitpunkt sein Teppich gerade steht: Beim Rücklauf läuft sie rückwärts.

| Echte Uhr | Uhr in Netz A | Netz B, Genelec 1–3 | Netz A, vierter Lautsprecher |
|---|---|---|---|
| 0:00–0:02 | — | Die Antwort läuft in ihre Stimmen-Leitung. | gibt es nicht |
| 0:06–0:08 | — | Echo 2 auf Genelec 1, dem Genelec von Punkt 2 | gibt es nicht |
| 0:09 bis etwa 1:00 | — | Die Antwort versinkt im Teppich, erst die Höhen, dann die Tiefen. | gibt es nicht |
| 4:00–4:40 | — | Kollaps: Fangen, Auflösen, Halten | gibt es nicht |
| 4:40 | 4:40 | taut auf: `d` sinkt, das Tor öffnet sich | Max kopiert die 16 Leitungen. |
| 4:40 → 8:30 | 4:40 → 0:12 | lebt weiter: Die Handys antworten, Antworten versinken. | läuft **exakt** zurück. Die Antworten treten rückwärts aus dem Rauschen. |
| 8:30 → 8:40 | 0:12 → 0:02 | lebt weiter | läuft **mit Fehlern** zurück, die letzten 10 s vor dem Ziel. Der Rücklauf verschwimmt. |
| 8:40 | 0:02 | lebt weiter | kehrt um |
| 8:40 → 8:42 | 0:02 → 0:04 | lebt weiter | **Wiederkehr**, verfälscht nach der Stärke der Fehler |
| 8:42 → 12:42 | 0:04 → 4:40 | lebt weiter | läuft vorwärts, mit anderem `d` und anderem Echo. Die Antworten, die damals zwischen 0:02 und 4:40 kamen, speist es aus der Aufzeichnung des Tors neu ein, jede zu ihrer alten Uhrzeit. Man hört dieselben 4½ Minuten noch einmal, aber anders. |
| 12:42 | 4:40 | — | Netz A ist wieder beim Kollaps angekommen, nach seiner eigenen Uhr, aber bei einem anderen 4:40. Es hält an. |
| 12:42 → 12:52 | steht bei 4:40 | Der stehende Klang von Netz A fließt herein und wird lauter. | hält, wird leiser und ist am Ende aus |
| ab 12:52 | — | Der andere Teppich von 4:40 liegt über dem von jetzt und versinkt mit der Nachhallzeit von Netz B. | schweigt bis zum nächsten Kollaps |

**Neue Fehler entstehen nur beim Zurücklaufen.** Ein Fehler heißt, dass der Schritt zurück nicht zum Schritt vorwärts passt. Ab 8:42 rechnet Netz A nur vorwärts. Es startet aber vom falschen 0:02, und dieser Fehler klingt im Vorwärtslauf mit der Nachhallzeit ab wie alles im Netz. Anderes `d` und anderes Echo sind keine Fehler, sondern andere Einstellungen.

**Warum das andere 4:40 anders ist:** Netz A startete von einem leicht falschen 0:02, die Antworten zerflossen mit anderem `d` und erklangen mit anderen Echos. Sein Teppich zeigt, wie der Raum um 4:40 hätte klingen können.

**Warum Netz B weiterlebt:** Stünde es während des Rücklaufs still, antwortete die Installation minutenlang nicht auf die Handys.

**Warum Netz A so lange vorwärts läuft, wie es zurücklief:** Nur so bekommt jede spätere Antwort ihren ursprünglichen Zeitpunkt. Die zweite Fassung reicht dann genau bis zum Kollaps. Zwei Netze laufen dafür im Beispiel 8 Minuten.

**Die Fehler** sitzen nur in Netz A, nur beim Zurücklaufen, nur in den Teppich-Leitungen 4 bis 15 und nur in den letzten Sekunden vor dem Ziel. Wie lange dieses Stück ist, ist ein Regler, im Beispiel 10 s. Es muss kurz sein: Rückwärts verstärkt das Netz bei jedem Umlauf um `1/g`, also auch jeden Fehler. Bei 60 s Nachhallzeit wächst ein Fehler in 4 Minuten um 240 dB, in 10 s nur um 10 dB. Die Antwort kommt trotzdem verfälscht zurück. Beim Kollaps liegt sie fast ganz im Teppich, und Netz A holt sie aus dem falsch erinnerten Teppich zurück. Welche Bausteine die Fehler machen, steht in `fdn.md`. Ihre Stärke heißt `ε`.

**Was man hört:** Minutenlang läuft der Rücklauf klar. Kurz vor dem Ziel verschwimmt er. Die Antwort kommt verschmiert, gläsern oder körnig zurück, je nach Baustein. Netz A findet das Ziel trotzdem, denn es sucht das Fenster über den Sample-Zähler, nicht über den Klang.

**Das Umfüllen:** Es überträgt einen einzigen Moment, das 4:40 von Netz A, nicht die letzten 10 s.

1. Netz A kommt bei seinem 4:40 an und hält an, wie beim Halten im Kollaps. Die Dämpfung ist dafür umgangen (`fdn.md`). Der Klang dieses Moments steht still und klingt weiter.
2. 10 s lang fließt dieser stehende Klang in die gleichnamigen Leitungen von Netz B. Dort wird er lauter, in Netz A leiser.
3. Danach ist Netz A aus, und der vierte Lautsprecher schweigt.
4. In Netz B versinkt der Moment mit der Nachhallzeit von B wie jede Antwort.

Der stehende Klang ist kein kurzes Stück Audio. Er enthält das Nachklingen von allem, was Netz A vorher gespielt hat, das Neuere lauter, das Ältere leiser. Was älter als eine Nachhallzeit ist, ist schon 60 dB leiser. In B kommt also vor allem die letzte Minute der zweiten Fassung an, zusammengezogen in einem Klang. Die 10 s bestimmen nur, wie weich das geschieht. Die Lautheitskompensation am Ausgang fängt den Pegel ab. Das Umfüllen wird aufgezeichnet, damit der nächste Kollaps mit Abzug exakt läuft: bei 10 s, 16 Leitungen und Float64 rund 60 MB, gerechnet. Es geht nicht durch das Tor, denn das sperrte die Stimmen-Leitung des Raums gut 12 s lang für das Raummikrofon.

---

## Vorgeschlagen, nicht bestätigt

### Welches Rauschen

Der Teppich ist vor allem **Phasenrauschen**. Er klingt dann nach dem, was er verschluckt hat: nach RT2, AFTER, SA3 und dem Raum. **Spektralrauschen**, bei dem das Vorzeichen in jedem Sample wechselt, kommt nur an Spitzen dazu. Den Unterschied erklärt Teil 6 §1–2.

### Die 16 Leitungen

Das Bild dazu steht oben im Blick.

| Gruppe | Leitungen | Rolle | Ausgang |
|---|---|---|---|
| 0 | 0–3, eine pro Stimme: RT2, AFTER, SA3, Raum | **Stimmen** | nur während des hörbaren Echos, auf dem Genelec des Punkts, von dem die Antwort ausging, beim Raum offen. Die Wiederkehr klingt aus Netz A auf dem vierten Lautsprecher. |
| 1 | 4–7 | **Teppich**, Punkte 1–4 | Genelec 1 |
| 2 | 8–11 | Teppich, Punkte 5–8 | Genelec 2 |
| 3 | 12–15 | Teppich, Punkte 9–12 | Genelec 3 |

**Das sind die 16 Leitungen des Butterfly, keine zusätzlichen.** Der Hadamard-Weg braucht eine Zweierpotenz. Die Aufteilung legt nur fest, welche Leitung welche Aufgabe hat und welche Paare welchen Winkel bekommen. Stünden alle Winkel auf 45°, wäre es genau die 16er-Hadamard-Matrix.

Die Teppich-Leitungen sind die Rausch-Leitungen aus Teil 6 §5.

- Die Lagen 1 und 2 des Butterfly mischen innerhalb jeder Gruppe. In der Stimmen-Gruppe stehen ihre Winkel auf 0, damit jedes Modell in seiner Leitung bleibt.
- Die Lagen 3 und 4 verbinden die Gruppen (Teil 3 §7). Zwischen den Teppich-Gruppen stehen ihre Winkel fest. Zwischen einer Stimme und dem Teppich sind sie das Verschlucken.
- Leitung 0 trifft zuerst die Teppich-Leitungen 4 und 8, Leitung 1 die Leitungen 5 und 9. Eine Vertauschung vor dem Butterfly legt das anders.

Das ist „3 in 1 in 3“: drei Teppich-Räume, einer pro Genelec, in der Mitte die Stimmen.

### Wie eine Antwort versinkt

Nach Teil 6 §6, Form „das `k`-te Echo“, für RT2, AFTER, SA3 und den Raum:

1. **Hineinschreiben.** Die Antwort läuft in ihre Stimmen-Leitung. Die Leitung ist mindestens so lang wie die Antwort und wird nicht abgehört.
2. **Das Echo `k`.** Die Hörweite wählt `k` = 1, 2 oder 3. Vorgeschlagen: das untere Drittel ihres Bereichs heißt 1, das mittlere 2, das obere 3. Bei RT2, das auf alle Handys an einem Punkt antwortet, zählt der Mittelwert der Hörweiten an diesem Punkt. Bei AFTER und SA3 zählt die Hörweite des Handys, das die Antwort ausgelöst hat. Einen Fang des Raums löst kein Handy aus; welches Echo er bekommt, ist offen. Nur während des Umlaufs `k` öffnet sich die Stimmen-Leitung, auf dem Genelec ihres Punkts. Bis dahin bleibt ihr `d` niedrig. Echo 1 ist die Antwort, wie sie hineinging. Echo 2 und 3 sind ein- oder zweimal durch Allpässe und Vorzeichen gelaufen und deshalb leicht verändert. Dazu kommt am Abgriff das Aliasing, siehe „Aliasing am Abgriff“.
3. **Zerfließen und Versinken.** Nach dem Umlauf `k` steigen `d` und die Kopplung zum Teppich. Die Kopplung ist frequenzabhängig: Erst wandern die Höhen hinüber, dann die Tiefen.
4. **Wiederkehr.** Beim Zurückholen läuft Netz A rückwärts bis in das Fenster, in dem die Antwort ganz in ihrer Leitung lag, aber noch nie gelesen war. Dort kehrt es um und öffnet die Stimmen-Leitung für einen Umlauf, auf dem vierten Lautsprecher. Die Antwort erklingt vorwärts, mit dem Teppich, der damals schon in der Leitung lag (Teil 4 §18). Trocken und unverändert ist sie nur bei `ε` = 0, siehe „Raum und Zeit“.

**Ein Beispiel:** RT2 antwortet mit 2 s, die Stimmen-Leitung ist 3 s lang.

| Zeit ab der Antwort | `k` = 1 | `k` = 2 | `k` = 3 |
|---|---|---|---|
| 0–2 s | stumm | stumm | stumm |
| 3–5 s | **hörbar** | stumm | stumm |
| 6–8 s | versinkt | **hörbar** | stumm |
| 9–11 s | — | versinkt | **hörbar** |

**Der Preis:** Die Antwort kommt `k` Leitungslängen nach dem Modell, hier 3, 6 oder 9 s.

**Der Raum** bekommt die vierte Stimmen-Leitung, die bis zum 2026-10-15 ACE-Step gehörte. Ein Beispiel: Jemand lacht laut, der Raum-Anteil steigt über die Schwelle. Das Tor nimmt einen Atemzug vom Mikrofon auf, 3,33 s, roh oder durch RAVE v2. Die Leitung ist 3,33 s lang, also erklingt der Fang einen Atemzug später als Echo 1, und nur aus dem Netz (`specs\wwww-main\konzept.md`, „ein Atemzug hinterher“, seit 2026-12-02). Bis dahin stand hier eine Leitung von 4 s. Danach fängt das Tor erst wieder, wenn das Echo des Fangs verklungen ist, bei Echo 1 also nach knapp 7 s. Sonst fängt das Mikrofon sein eigenes Echo, und der Teppich schaukelt sich auf.

### Aliasing am Abgriff

Der Ort und die Bedeutung sind festgelegt, die Werte sind Startwerte. Der Abgriff ist die Stelle, an der das hörbare Echo aus der Stimmen-Leitung zum Genelec abzweigt. Dort wird der Takt gesenkt, ohne Filter davor, danach kommt ein Tiefpass (`artefakte-digital.md`, „Halten und Filter“).

| Echo | Takt | Tiefpass danach |
|---|---|---|
| 1, nah | aus | aus |
| 2 | 16 kHz | knapp unter 8 kHz |
| 3, fern | 8 kHz | knapp unter 4 kHz |

- **Die Tiefe folgt dem aufgezeichneten `k`**, nicht der Hörweite live. Ein laufendes Echo ändert sich also nicht mehr.
- **Der Tiefpass macht die Ferne dumpf.** Ohne ihn kann Aliasing hell und damit nah klingen.
- **Beide Takte teilen 48 kHz glatt.** Läuft Max mit einer anderen Rate, wird der Takt daraus neu gerechnet.
- **Der Teppich auf demselben Genelec bleibt sauber.** Nur der kleine Teil, der in der Stimmen-Leitung mitläuft, bekommt das Aliasing ab.

### Umhüllen

Die Energie der Antwort wandert selbst in den Teppich, und Teppich fließt an ihre Stelle. Man hört eine Schicht, die sich verwandelt. Reicht das nicht, kommt am Ausgang eine spektrale Kopplung dazu (Teil 6 §7).

### Die Verfahren in wwww

Welches Verfahren wo sitzen kann, zeigt Teil 6 §4. Für wwww vorgeschlagen:

| Ort | Verfahren |
|---|---|
| Stimmen-Leitungen | Allpässe, Körner-Tausch, Vorzeichen, frequenzabhängige Kopplung zum Teppich |
| Teppich-Leitungen | Butterfly nahe `d` = 1, Allpässe, bewegte Winkel; der Frequenzshift nur im komplexen Netz |
| vor dem Netz, pro Antwort | nichts fest; Zeitverzerrung als Färbung möglich |
| Abgriff der Stimmen-Leitungen | Aliasing nach dem Echo `k`, festgelegt am 2026-12-30 |
| Ausgang | Lautheitskompensation, Limiter |

### Die Modelle als Stimmen

Alle Einträge sind Beispiele. Welches Modell auf welchem Rechner läuft, regelt `modelle.md`.

| Modell | Rechner | antwortet auf | Antwort | hörbares Echo | Stimmen-Leitung | Versinken |
|---|---|---|---|---|---|---|
| **RT2** (`mrt2~`) | Installationsrechner, live | die ☉, gewichtet nach der Zahl der Handys an jedem Punkt | 2-s-Stücke | 1, 2 oder 3 | mindestens 2 s | Sekunden |
| **AFTER** (`nn~`) | Installationsrechner, live | Handy-Daten über `fluid.kdtree~` oder ein Fang vom Raummikrofon | Phrasen | 1, 2 oder 3 | mindestens eine Phrase lang | Sekunden bis eine Minute |
| **SA3 Small** | Installationsrechner, live | ein ☉ | ein Sample | 1, 2 oder 3 | mindestens so lang wie das Sample | offen |
| **SA3 Medium** | Vorproduktion | Eintritt in einen der 12 Punkte | der vorab gerechnete Fächer, denoise 0,1 → 0,9 | 1, 2 oder 3 | mindestens so lang wie das gespielte Stück | Der Fächer ist die erste Hälfte, aufgelöst im Rauschen des Modells. Das Netz macht die zweite. |
| **Raum** | Installationsrechner, live | Raum-Anteil über der Schwelle | ein Atemzug, 3,33 s, roh oder durch RAVE v2 | 1, immer | genau 3,33 s | offen |

SA3 Small und SA3 Medium teilen sich eine Stimmen-Leitung. Die vier Stimmen leben auf vier Zeitskalen: RT2 in Sekunden, AFTER in Phrasen, SA3 bei Ereignissen, der Raum in Atemzügen, wenn Menschen laut werden. **Der Teppich klingt nur, solange ihn jemand trägt** (`raum.md`, „Aktivierung“). Ist niemand da, schließen die Tore, und er verklingt mit seiner Nachhallzeit, dann ist es still. Festgelegt am 2026-11-02, davor stand hier: „Der Teppich hört nie auf.“

### Pegel

Je länger die Nachhallzeit des Teppichs, desto lauter wird er bei gleichem Zufluss (Teil 6 §8). Die Lautheitskompensation am Ausgang hält ihn hörbar gleich. Das Raummikrofon darf die Nachhallzeit steuern, wie in `fdn.md` unter „Steuerung“.

### Kollaps im Teppich

Seit dem 2026-11-29 läuft der Kollaps zurück nur in Netz A, siehe „Raum und Zeit“. Netz B rechnet nie zurück.

Solange jemand spielt, ist im Teppich der Eingang nie ganz zu. Deshalb geht der Kollaps mit oder ohne Abzug (Teil 4 §15):

- **Mit Abzug** läuft der Teppich exakt zurück. Die Antworten treten rückwärts aus der Wolke.
- **Ohne Abzug** verdichtet sich jede Antwort zu ihrem Einsatz und zerfließt dahinter wieder.

Mit einer Nachhallzeit von 60 s reicht der Rückweg etwa fünf Minuten weit (Teil 4 §14).

**Der Rückweg läuft in Echtzeit.** Fünf Minuten zurück dauern fünf Minuten. Schneller geht es, wenn das Netz pro ausgegebenem Sample mehrere Schritte zurückrechnet. Dann klingt es höher, wie ein Band im Rücklauf.

**Nach dem Umkehren fehlen die späteren Antworten.** Mit Abzug nimmt der Rückweg alles heraus, was nach dem Ziel hineinging. Läuft das Netz danach vorwärts, sind diese Antworten nicht mehr im Teppich. In der Aufzeichnung des Tors sind sie noch. Netz A speist sie von dort in ihrem Takt neu ein, und sie versinken noch einmal und anders (festgelegt am 2026-11-29).

---

## Was für den Bau gilt

- **Kein Rauschgenerator im Teppich.** Rauschen entsteht nur im Netz.
- **Spektralrauschen nur an Spitzen.**
- **Jede Antwort geht über ihr Tor ins Netz.** Das Tor zeichnet auf, was hineingeht, dazu Einsatz, Dauer und `k`. Das braucht der Kollaps mit Abzug, das Echo-Fenster und die Wiederkehr. Die Hörweite kann sich danach ändern, das aufgezeichnete `k` nicht.
- **Jede Stimmen-Leitung ist mindestens so lang wie die Antworten ihres Modells.** Sonst überlappen die Echos, und keines lässt sich allein öffnen.
- **Die Parameter einer Stimme folgen aus dem Sample-Zähler und ihrem Einsatz.** Nur so rechnet das Zurückholen sie rückwärts wieder aus (Teil 4 §13).
- **Die Kopplung zwischen Stimme und Teppich geht nie ganz zurück.** Sonst kreist in der Stimmen-Leitung eine Schleife aus Teppich (Teil 6 §5).
- **Das Raummikrofon geht nur in Fängen durchs Tor ins Netz, nie laufend** (`kommunikation.md`). Nach einem Fang fängt das Tor erst wieder, wenn sein letztes Echo verklungen ist.
- **Netz B rechnet nie zurück.** Ein Kollaps läuft in seiner Kopie, Netz A.
- **Fehler nur in Netz A**, nur beim Zurücklaufen, nur in den Teppich-Leitungen, nur in den letzten Sekunden vor dem Ziel.
- **Das Aliasing sitzt am Abgriff der Stimmen-Leitung**, nie in der Schleife und nie auf dem ganzen Ausgang eines Genelec.
- **Netz A geht nie laufend in Netz B**, nur einmal pro Kollaps über die Rampe, und das Umfüllen wird aufgezeichnet.
- **Der Raum-Anteil rechnet auch den vierten Lautsprecher mit** (`kommunikation.md`). Sonst fängt das Tor Netz A.
- **Der Klang-Patch kennt das Bild nur über OSC.** Er bekommt den Kamerawert für `d`, die Zahl der Personen und den Bild-Anteil und schickt Schnitt und Kollaps zurück. Ein Absturz im Bild-Patch darf den Teppich nicht anhalten.
- **Out 4 am iD14 ist der vierte Lautsprecher.** Für die Performance schaltet der Patch der Installation Out 4 auf die Summe (`specs\wwww-performance\setup.md`).

## Bewusst nicht drin

| Draußen | Warum |
|---|---|
| ein Rauschgenerator als Quelle | Der Teppich soll nach dem Verschluckten klingen. |
| Überblenden zwischen Antwort und Teppich | klingt nach zwei Schichten (Teil 6 §6) |
| ein trockener Weg | Am 2026-09-29 entschieden: Die Antwort soll aus dem Netz kommen, als Echo. |
| Bit-XOR und Modulo-Folding vor dem Netz | Der Teppich würde die Färbung mit verschlucken. Bits stehen außerdem für die Erinnerung in Netz A. Am 2026-12-30 entschieden. |
| Audio von den Handys | Die Handys senden kein Audio (`kommunikation.md`). |
| ACE-Step als Stimme | Mit mindestens 6 GB passt es nicht neben den Rest in die 16 GB des Mac mini. Am 2026-10-15 entschieden; es bleibt in der Vorproduktion. |

## Was offen ist

- **Wo der vierte Lautsprecher steht.** In der Performance steht er außerhalb des Dreiecks der Genelec, hinter dem Saxophon-Mikrofon (`specs\wwww-performance\setup.md`).
- **Ob der Mac mini zwei Netze zugleich schafft**, neben RT2, AFTER und SA3. Gemessen wird das in Schritt 6 des Bauplans in `fdn.md`.
- **Wie stark `ε` ist, wie lang das Stück mit Fehlern vor dem Ziel und wie lang die Rampe.** Erst hörbar, wenn Netz A läuft.
- **Ob Takt und Tiefpass der Echos 2 und 3 nach Ferne klingen.** Die Startwerte sind nicht gehört.
- **Ob eine Antwort beim Versinken von ihrem Genelec in die anderen beiden wandert.** Mit einer festen Vertauschung geht das nicht, denn eine Stimmen-Leitung gehört einem Modell, nicht einem Punkt. Zwei Wege, beide mit einem Konflikt:
  - Die Stimmen-Leitung bleibt beim Versinken leise offen, und die Auskopplung führt sie vom Genelec ihres Punkts zu den anderen beiden. Die Auskopplung berührt den Zustand nicht, der Rücklauf bleibt also exakt (Teil 4 §12). Das bricht aber die Festlegung, dass nur ein Echo hörbar ist.
  - Die Winkel zwischen Stimme und Teppich hängen vom Punkt ab, den das Tor aufzeichnet. Das geht nur, solange eine Stimmen-Leitung nicht zwei Antworten von verschiedenen Punkten zugleich trägt.
- **Was der Teppich tut, wenn lange keine Antwort kommt:** verklingen oder in den Freeze gehen.
- **Wer den Kollaps auslöst**, offen in `fdn.md`.
- **Wie lange jedes Modell zum Versinken braucht**, und was das Versinken einer Antwort startet.
- **Die Nachhallzeit des Teppichs**, und ob der Raumpegel sie steuert.
- **Auf welchem Genelec ein Fang erklingt.** Bei den anderen Stimmen erklingt das Echo auf dem Genelec des Punkts, von dem die Antwort ausging. Einen Fang löst kein Handy aus. ~~Welches Echo er bekommt~~: entschieden am 2026-12-02, immer Echo 1, unverändert, damit man sich erkennt.
- **Ob der Fächer von SA3 Medium neben SA3 Small bleibt.** Beide teilen sich eine Stimmen-Leitung.
- **Ob der Zustand des Teppichs über Nacht gespeichert wird.** Er besteht nur aus den Delay-Puffern, wenige MB. Er enthielte dann auch Fänge vom Raum, und ein Fang wird nie als Datei gespeichert (`kommunikation.md`).
