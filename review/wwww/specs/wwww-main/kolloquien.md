---
tags: [spec, wwww-main, kolloquium, treffen]
created: 2026-12-01
topic: 'Die Kolloquien und Gespraeche zu wwww -- was gefragt wurde, was herauskam und wohin es in den Specs gegangen ist'
verification: 'Das Gespraech vom 2026-11-02 so, wie der Nutzer es wiedergegeben hat (konzept.md, "Die Kritik des Professors"). Die Fragen zum 2026-12-01 aus der Karte "Treffen 01.12.2026" im Review-Canvas, angelegt am 2026-11-28. Die Ergebnisse vom 2026-12-01 so, wie der Nutzer sie am selben Abend mitgebracht hat. Antworten auf die vorbereiteten Fragen hat der Nutzer nicht mitgebracht.'
---

# Kolloquien — was gefragt wurde und was herauskam

Eine Liste, jüngstes Treffen zuerst. **Jedes Ergebnis nennt die Datei, in der es weiterlebt.** Hier steht nur, dass es entstanden ist.

---

## 01.12.2026 · Kolloquium

### Vorbereitet

Am 2026-11-28 als Karte „Treffen 01.12.2026 · Kolloquium wwww“ im Review-Canvas angelegt (`review\review.canvas`, Gruppe „Legende und Treffen“).

**Vorstellen, vom Besucher zur Technik:** der Raum durch Verhalten, wann der Klang angeht, der Teppich als „3 in 1 in 3“, das Raummikrofon und die Fänge, Artefakte als Material, die Performance.

**Die Fragen.** Antworten darauf sind hier noch nicht eingetragen.

| Thema | Fragen | Antwort |
|---|---|---|
| Raum und Bild | Wohin kommt das Bild: Kamera und Beamer, Kamera und Bildschirm, oder beides? Was kann Uwe Gönnert stellen, etwa einen Tageslicht-Beamer wie den ViewSonic LS740HD, einen zweiten Bildschirm? Wie hell, welcher Abstand, welche Kabelwege? | offen |
| Sicherung und Betrieb | Wie wird der Mac mini gesichert? Wer schaltet ein und aus? Wie lange dürfen die Genelecs am Stück laufen? | offen |
| Genelecs | Welches Modell, wie viele, drei oder vier? Lassen sie sich einmessen? Gehen sie bei Stille in Standby? Wo stehen sie? | offen |
| Lautstärke | Wie laut darf es werden, wer ist nebenan? Welcher Limiter schützt gegen den Sprung um 22,5 dB? Wo steht das Mikrofon, gibt es Rückkopplung? | offen; der Limiter steht jetzt in `specs\wwww-installation\arbeitspunkte.md` |
| Performance | Dürfen die Genelecs anders stehen, kommt ein Sub dazu? Wann und wie lange? | offen |

### Ergebnisse

Vom Nutzer am Abend des 2026-12-01.

| # | Was nahegelegt wurde | Wo es weiterlebt |
|---|---|---|
| 1 | **Perspektivwechsel** zwischen der Identifikation mit dem Immateriellen und der Wahrnehmung seiner selbst durch Reflexion. Er soll in der Arbeit klar erkennbar sein, etwa am echten und digitalen Schatten oder an den Dropouts bei jeder Interaktion. | `konzept.md`, „Der Perspektivwechsel“; `pruefungsgespraech.md` |
| 2 | **Die Liste der Interaktionen** vollständig ausarbeiten | `specs\wwww-installation\interaktionen.md` |
| 3 | **Die Hausarbeiten** zu Virilio und vor allem zu Rebentisch dahin lenken | als Links pro Medium in `pruefungsgespraech.md`, „Der Perspektivwechsel in Sätzen“; die Hausarbeiten selbst sind nicht geändert |
| 4 | **Mechanismen für FDN und Bild-Schleife**, die in jedem Raum stabil laufen, mit mehreren Arbeitspunkten für einen Verlauf; Gate, Limiter, automatische Pegelregelung | `specs\wwww-installation\arbeitspunkte.md` |
| 5 | **Ein MVP**, das die Kernaussagen zu einer fertigen Ausstellung fügt, als Meilenstein für den nächsten Monat; dazu die Reihenfolge des ganzen Projekts | `zaehlen\wwww-ausstellung\REIHENFOLGE_MVP.md`; `zaehlen\wwww-ausstellung\REIHENFOLGE.md`, „Etappen über alle Teile“ |
| 6 | **Die Prüfungsordnung prüfen**, wegen der Bilder von Peter und Johannes und der Eigenständigkeit | `pruefungsgespraech.md`, „Die Eigenleistung“ |
| 7 | **Kein Beamer, sondern ein großer Bildschirm im Hochformat**, die Kamera darauf gerichtet | **Am 2026-12-02 verworfen, der Beamer bleibt.** Vor einem Bildschirm, der selbst leuchtet, wirft niemand einen echten Schatten, und damit fiele die Kernaussage „echter und digitaler Schatten“ weg (`specs\wwww-installation\bild-schleife.md`, „Die Masken für Shade“). Erwogen war als Ersatz das Spiegelbild auf einem glänzenden Bildschirm. |

---

## 02.11.2026 · Gespräch mit dem Professor

Kein Kolloquium, sondern ein Gespräch. Die Kritik steht in `konzept.md`, „Die Kritik des Professors“, mit den Antworten.

| Kritik | Wo sie beantwortet ist |
|---|---|
| Der Raum wird spät zugewiesen, vielleicht ohne Dunkelheit und Schalltrennung. | `specs\wwww-installation\raum.md`; seit 2026-12-01 auch `specs\wwww-installation\arbeitspunkte.md` |
| Ein Raum im Raum, ohne Werkstatt und ohne unnötiges Material | `specs\wwww-installation\raum.md`, „Der Raum entsteht durch Verhalten“ |
| Der Titel ruft das Internet auf. | `konzept.md`, „Der Titel“; `einordnung.md`, K1 |
| Fremde Arbeiten: Was ist die eigene? | `konzept.md`, „Die Zusammenarbeit als Form“; `pruefungsgespraech.md`, „Die Eigenleistung“ |
