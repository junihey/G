# Reihenfolge des MVP

> **Termin:** MVP · **Datum:** 2027-01-31 (verschoben am 2026-12-21 vom 2027-01-01, das MVP bleibt) · **Unter-Spec:** `wwww-installation`, `wwww-handy`

**Diese Datei sagt, was für das MVP gebaut wird und in welcher Reihenfolge.** Das MVP ist die kleinste Fassung von wwww, die als eigene Arbeit steht und den Gedanken am schärfsten zeigt. Es ist Etappe 1 in `REIHENFOLGE.md`. Angelegt am 2026-12-01 nach dem Kolloquium (`C\specs\wwww-main\kolloquien.md`, Ergebnis 5). Was ein Schritt baut, steht in seiner Spec. Die Kürzel wie `bild 4.3` erklärt `REIHENFOLGE.md`, „Wie ein Punkt hier heißt“.

## Was das MVP ist

**In einem Satz:** Man tritt barfuß auf einen Spiegel, sieht sich doppelt, wird zersplittert, verschwindet im Schwarz und wächst neu, in Bild, Klang und Handy zugleich.

Es trägt sechs Kernaussagen und einen Moment:

| Kernaussage | Wo im MVP |
|---|---|
| **Symmetrie** | M1 oben, V4 unten; das Kaleidoskop mit 2 Segmenten; die Alu-Lage unter den Füßen |
| **Kaleidoskop** | Segmente wachsen mit den Aktionen; ferne Arbeiten falten sich auf M1 |
| **Raum durch Verhalten** | die Blätter „barfuß“ als Schwelle; Klang nur bei Interaktion |
| **echter und digitaler Schatten** | vor der Projektion, der digitale einen Atemzug hinterher |
| **Teppich** | der eigene Laut kommt als Echo zurück und versinkt |
| **Dropout**, der Moment, in dem man lernt | jede Handlung schneidet in Handy, Teppich und Bild zugleich; alle fünf Längen kommen vor, der Pop über das Echolot |
| **der Moment: Perspektivwechsel** | in jedem Medium die vier Schritte aus `C\specs\wwww-main\konzept.md`, „Der Perspektivwechsel“ |

**Die eine Regel:** Der Doppelgänger ist immer einen Atemzug hinterher, 3,33 s.

## Was zum Kern gehört

Nur das. Jede Zeile trägt eine Kernaussage.

| Teil | Warum er wesenhaft ist |
|---|---|
| Teppich aus Kacheln `O8` auf der Alu-Lage `O22`, Blätter „barfuß“ `O9` mit dem Hinweis auf das Mikrofon | Raum durch Verhalten, Symmetrie unter den Füßen |
| M1 am Federzug `B1` oben, V4 auf dem Dreibein unten, V4 einen Atemzug hinterher | Symmetrie, der Doppelgänger |
| Bild-Schleife: Beamer `V1`, vorerst ViewSonic LS740HD, Kamera `V2`, Fläche `V3`; Kaleidoskop mit wachsender Zahl der Segmente; echter und digitaler Schatten | Symmetrie bricht und wird zum Kaleidoskop, zwei Schatten |
| eine Leiter der Dropouts in allen Ausgaben | der Moment, in dem man lernt |
| FDN, Netz B, mit einer Stimme: dem Raum | der Teppich, sich selbst als Fremdes hören |
| Welt auf M1: nur die zwei Arbeiten in klarer Luft, ferne gefaltet, Kreiselspiegel, Bewegungsbild und Schleier, Tap zum Original | Kaleidoskop, Erkennen im Stillhalten, Zusammenarbeit als Form |
| die beiden Originale `O11` und `O30` im Raum | Eigenleistung: Der eigene Beitrag bleibt abgrenzbar (`C\specs\wwww-main\pruefungsgespraech.md`) |
| Arbeitspunkte, Tor, Limiter, Pegelregelung (`C\specs\wwww-installation\arbeitspunkte.md`) | in jedem Raum stabil |
| Mac mini mit Autostart, drei Genelec, Raummikrofon `A5` | eine Ausstellung ohne dich |

## Was nicht im MVP ist

Es gehört zur ganzen Arbeit und kommt in den Etappen 2 bis 8 von `REIHENFOLGE.md`.

- alle generativen Modelle: RT2, AFTER, SA3, RAVE, ☽, Transkription
- die Besucher-Handys M2, Router und QR-Codes
- Kette, Daten, WebMCP
- Netz A und Kollaps
- Schichten mit Fotos, Tiefe, Pixelation und Granit
- Aufstieg, Schnatz, Mikroräume, Boost
- die Objekte ohne System: Big Bags, Minerale, Apfelstab, Vogelmaske und die anderen
- die Performance

**Ohne die Modelle trifft Kritik K4 den Kern nicht.** Was im MVP klingt und leuchtet, kommt aus dem Raum und aus dem, was wwww selbst baut, keine fremden Trainingsdaten.

## Wie gebaut wird

**Erst Weg 3, dann Weg 5** (`C\WEGE.md`, „Weg 3, dann Weg 5“). Du baust die Einheiten als Prototypen über Weg 3, jede für sich. Stehen sie, fügt Weg 5 sie in ein Ziel-Repo zusammen, und das ist zugleich das Refactoring. Weg 5 beginnt mit `/inventory`. Der Ablauf steht in `C\handoffs\2026-11-26-wwww-zusammenbau-weg-5.md`. Das MVP ist dort die „kleinste Fassung“ für `/scope`.

**cupola ist kein eigener Weg,** sondern ein Werkzeug in Weg 1 bis 3: Arbeiter auf diesem Rechner, je mit eigener Max-Instanz. Es lohnt sich nur für Teile, die wirklich unabhängig sind, etwa Bild und Klang zugleich. Wartet ein Schritt auf den vorigen, ist eine Sitzung schneller (`C\WEGE.md`, „Arbeiter auf diesem Rechner“).

**Der Beamer ist vorerst der ViewSonic LS740HD,** vom Nutzer am 2026-12-02. Er liegt im Katalog, die Daten stehen in `C\specs\wwww-installation\bild-schleife.md`, „Der Beamer“.

### Wie getestet wird

**Während Weg 3 schreibst du keine Tests, die schreiben die ersten Slices von Weg 5,** die Sicherungen. So steht es seit dem 2026-11-27 im Handoff zum Zusammenbau. Die Spalte „Fertig, wenn“ unten ist dafür das Material: `/inventory` macht in Schritt 3 aus ihr prüfbare Sätze, und daraus werden die Tests.

**Offen bis `/inventory`, Schritt 3: wie ein Test für einen Max-Patch aussieht.** Der Orchestrator braucht einen Befehl, der in einem Container ohne Max läuft. Vorschlag von Claude, 2026-12-02, in drei Schichten:

| Schicht | Prüft | Womit | Im Orchestrator? |
|---|---|---|---|
| **1 · Vertrag** | ob die Einheiten zusammenpassen: Namen von `send` und `receive`, OSC- und UDP-Ports | `vertrag.json` im Ziel-Repo; Prüfer `vertrag.py` und `layout.py pruefen` aus `zaehlen\max-bausteine\werkzeug\`. Sie lesen nur die Patch-Dateien. | ja |
| **2 · Messung** | ob eine Einheit tut, was „Fertig, wenn“ sagt | ein Prüf-Patch pro Einheit: feste Eingabe, ein Messwert ins Log, ein Skript vergleicht. Vorbild `bild 1.4`: Verstärkung 1,5 ergibt im Mittel etwa 0,80. | nein, braucht Max; läuft in einer Sitzung mit Max-Instanz |
| **3 · Sinne** | ob man es sieht und hört | du, in Etappe C | nein |

Die Handy-Seite in JavaScript testet der Orchestrator wie jeden Code.

### Die Spalte „Weg“

Jede Tabelle unten sagt, auf welchem Weg aus `C\WEGE.md` ein Schritt entsteht:

- **Weg 1:** eine Sitzung, der Weg ist klar.
- **Weg 3:** Prototyp in `zaehlen\`, in Sitzungen, die du startest.
- **Weg 3 + cupola:** dasselbe, aber als Arbeiter neben einem anderen Teil, der nicht auf ihn wartet.
- **Weg 5:** Zusammenbau über `/inventory`, Slices und Orchestrator.
- **von Hand:** Hände, Raum, Augen, Ohren oder eine Entscheidung. Kein Weg baut das.

## 0 · Vor dem Bau

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| A.0 | `vertrag.json` anlegen: die Seiten Bild (Baustein `feedback`), Klang (Baustein `fdn`, geplant) und Handy (die Seite in `zaehlen/wwww/site/`, Domäne Code); Präfixe `feedback_` und `fdn_`; Dropout, Atemzug, Aktionen und die OSC-Wege als dokumentierte Schnittstellen. Angelegt am 2026-12-02 als v001. | `vertrag.mjs form` meldet nichts, du hast v001 freigegeben; `vertrag.py` meldet nur das fehlende `fdn.kern.maxpat`, bis A.K1 es anlegt | — | Weg 1 |

## A · Die Einheiten einzeln

Die vier Spalten laufen nebeneinander.

### Raum

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| A.R1 | Raum 1: die Kacheln nähen; dazu die Alu-Lage `O22` | der Teppich liegt, das Alu scheint durch die Ausschnitte | — | von Hand |
| A.R2 | die Blätter „barfuß“ drucken, mit dem Text aus `aufbau.json`, `O9`, auch „Wird es schwarz, atme einmal. 3,33 s.“ | sie liegen ringsum | — | von Hand |
| A.R3 | Federzug `B1` mit M1, Dreibein mit V4 | M1 hängt über der Mitte, V4 liegt am Rand | — | von Hand |

### Bild, im Baustein `feedback`

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| A.B1 | bild 1.2–1.5 | eine Hand macht Spuren, Weiß klebt nicht, der Flackertest bleibt unter drei Blitzen | — | Weg 3; du misst |
| A.B2 | bild 2.1–2.4 | Umlaufzeit, Entzerrung und Grautöne stehen | A.B1 | Weg 3; du misst |
| A.B3 | **neu:** das Kaleidoskop, Grundzustand 2 Segmente, ein Segment mehr pro Aktion der letzten 10 s (`bild-schleife.md`, „Weitere Mittel“) | eine Aktion bricht die Symmetrie sichtbar | A.B1 | Weg 3 + cupola, neben Klang |
| A.B4 | bild 4.1 und 4.3: Bild-Anteil und Maske | der digitale Schatten liegt, wo der Mensch steht | A.B2 | Weg 3; du misst |
| A.B5 | **neu:** die Maske einen Atemzug verzögert, im Stillstand holt sie auf | erst gedeckt, dann einen Atemzug hinterher | A.B4 | Weg 3 |
| A.B6 | bild 5.1–5.5 und 5.7: Dropouts, Streifen, Messung im Schwarz | ein Dropout setzt das Bild zurück und die Segmente auf 2 | A.B3 | Weg 3 |
| A.B7 | der Einmess-Lauf für das Bild (`arbeitspunkte.md`) | `g_krit` steht im Log | A.B2 | Weg 3; du misst |

### Klang

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| A.K1 | FDN 1–2 | die Energie hält 10 Minuten | — | Weg 3 + cupola, neben Bild |
| A.K2 | Kommunikation 4–6: Mikrofon, Raum-Anteil, Tor | ein lautes Lachen wird genau einmal gefangen | — | Weg 3; du misst |
| A.K3 | Teppich 1, nur mit der Stimme Raum; **neu:** die Stimmen-Leitung des Raums so lang, dass Echo 1 einen Atemzug nach dem Fang kommt | man hört sich einmal als Echo, dann versinkt es | A.K1, A.K2 | Weg 3 |
| A.K4 | Limiter, Lautheitskompensation, Pegel nach dem Raum-Anteil, der Einmess-Lauf für den Klang (`arbeitspunkte.md`) | die Schwelle steht im Log, der Pegel bleibt unter der Obergrenze | A.K3 | Weg 3; du misst |
| A.K5 | `d` folgt den Aktionen: wenig Aktion Hall, viel Aktion Rauschen | Symmetrie und Kaleidoskop sind hörbar | A.K3 | Weg 3 |

### Handy M1 und Zwilling V4

**Die beiden Arbeiten kommen vor Schnatz und Friedhof in die Seite**, als Walking Skeleton: alle Teile dünn in einem Ziel, danach wird nur verdickt. A.H0.1 bis A.H0.5 sind am 2026-12-21 in einer Sitzung gelaufen, die Arbeiten dünn in 3D, wie in den Prototypen (`C\handoffs\2026-12-21-wwww-welt-mit-den-arbeiten.md`). Geprüft wird jeder mit Edge ohne Fenster auf `#pruefen`, mit frischem `--user-data-dir`, sonst zeigt Edge den alten Stand.

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| A.H0.1 | three.js r187 in `zaehlen\three-bausteine\vendor\three\` festschreiben, aus Johannes' Kopie und dem npm-Paket | `REVISION = '187'` steht dort, die README sagt, dass jedes Projekt von hier kopiert; erledigt 2026-12-21 | — | Weg 3 |
| A.H0.2 | die Seite `zaehlen\wwww\site\` auf r187 heben | `diff -rq` gegen `three-bausteine` ohne Ausgabe, `#pruefen` ohne Fehler; erledigt 2026-12-21 | A.H0.1 | Weg 3 |
| A.H0.3 | die Form einer Arbeit, `World/Arbeit.js`: eine Gruppe in 3D am Mittelpunkt, `update()`, `destroy()`, `handlung()`, `dropout(länge)`, das Original auf eigener Ebene, ein eigenes Render-Target für die spätere Faltung | `pruefen arbeiten 2 render-targets 2`; erledigt 2026-12-21 | A.H0.2 | Weg 3 |
| A.H0.4 | Johannes' „Kortex“ (`O11`) dünn in 3D: Szene `start` mit Streifen als Folien im Raum, Seed 2 auf 2048 px, Leuchttisch und Schwarzlicht im Wechsel, Dropout B5 | `pruefen arbeit johannes ebenen 6` und `szenen 2`, ohne Fehler; erledigt 2026-12-21 | A.H0.3 | Weg 3 |
| A.H0.5 | Peters Arbeit dünn in 3D, der Kern von `#kaleidoskop` und `#dropout`: Würfel, drei Ölbilder mit Fetzen und Kegeln, Boost, Dropout mit `polar` und `spitze`, Kaleidoskop 2 plus Handlungen. Das Blaue Bild (`O30`) hängt nur physisch | `pruefen arbeit peter gemaelde 3 fetzen 17`, nach einem Zug `schnitt` und `pruefen welt bild schwarz`; erledigt 2026-12-21. Offen: die Bildrate auf M1 mit beiden Arbeiten zugleich, vor A.H2 | A.H0.3 | Weg 3 |
| A.H1 | Handy 1: das Gerüst der Seite | sie lädt auf M1 über HTTPS | — | Weg 3 + cupola, neben Max, ohne Instanz |
| A.H2 | Handy 2, verkleinert: zwei Felder, die zwei Arbeiten in klarer Luft, ferne gefaltet, Kreiselspiegel (`welt.md`) | M1 fliegt von einer Arbeit zur anderen | A.H1, A.H0.5 | Weg 3 |
| A.H3 | Scans und Bildbeschreibungen von „Kortex“ und „Blaues Bild“, Original und Erweiterung als getrennte Teile (`C\specs\wwww-main\originale.md`) | ein Tap blendet die Erweiterung aus, das Galerie-Schild erscheint | A.H2 | von Hand |
| A.H4 | Bewegungsbild und Schleier (`welt.md`) | im Flug flimmert es, im Stillhalten wird es ruhig, der Schleier bleibt stehen | A.H2 | Weg 3 |
| A.H5 | Handy 3: RNBO mit einem Preset pro Arbeit; Lauschen; das Echolot, dessen ferner Klang einen Atemzug nach dem Wischen kommt | M1 klingt, Lauschen lässt nur ein Feld übrig, das Echolot antwortet | A.H1 | Weg 3 |
| A.H6 | die Dropouts auf dem Handy, alle Zeilen mit ● aus `C\specs\wwww-installation\interaktionen.md` | jede Geste im Kern hat ihre Rückmeldung | A.H5 | Weg 3 |
| A.H7 | Kommunikation 1–3: OSC von M1 an Max | Max sieht Standpunkt, Blick und Gesten | A.H1 | Weg 3 |
| A.H8 | Handy 12, ohne ☽: der Zwilling auf V4, einen Atemzug hinterher; ein neues Ziel bei jedem Atemzug-Dropout; nach dem Loslassen ein Atemzug Erstarren, dann voraus | Stillhalten macht beide gleich; Loslassen: V4 steht, dann läuft er voraus | A.H7 | Weg 3 |

## B · Zusammenführen

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| B1 | `/inventory` für `C\specs\wwww-main\`: Rollen der Einheiten, ADRs, prüfbare Sätze aus „Fertig, wenn“, die Form des Max-Tests | `inventory.md` steht, du hast jede Rolle entschieden | A | Weg 5: `/inventory` |
| B2 | `/scope` mit dem MVP als kleinster Fassung, dann die Forge-Schritte bis `/slice-plan`; Sicherungen zuerst, dann Umbau und Nachbau im Ziel-Repo `zaehlen\wwww` | alle Einheiten laufen in einem Patch, alle Sicherungen grün | B1 | Weg 5: Sicherung, Umbau, Nachbau |
| B3 | eine Uhr im Takt des Atemzugs, 3,33 s, für Schatten, Echo, V4 und Dropouts | alle vier Doppelgänger sind gleich spät | B2 | Weg 5: Verbindung |
| B4 | ein Modul für die Dropouts, das an Handy, FDN und Beamer sendet | eine Handlung schneidet in allen drei zugleich | B2 | Weg 5: Verbindung |

## C · Den Perspektivwechsel prüfen

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| C1 | in jedem Medium die vier Schritte aus `konzept.md`, eine Person nach der anderen | jemand, der die Arbeit nicht kennt, beschreibt den Moment ungefragt | B | von Hand |
| C2 | der Blindtest der Leiter (`schnitte.md`, „Zu testen“) | die Stufen werden nicht verwechselt | B4 | von Hand |

## D · Beamer und Arbeitspunkte

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| D1 | bild 8.1–8.7 mit dem ViewSonic LS740HD | die Schleife läuft an der Wand | B | von Hand |
| D2 | beide Einmess-Läufe an der Wand und mit den Genelecs | Ruhe, Symmetrie und Kaleidoskop stehen als Verhältnisse | D1 | Weg 1; du misst |

## E · Mac mini

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| E1 | bild 9.1, 9.2, 9.5 | der Patch startet nach einem Stromausfall ohne Zutun | D | Weg 1 |
| E2 | Last ohne Modelle, 30 Minuten, mit Log | Bildrate und Klang halten | E1 | Weg 1 |

## F · Probelauf

| # | Schritt | Fertig, wenn | Wartet auf | Weg |
|---|---|---|---|---|
| F1 | einen Tag laufen lassen, mit Log | morgens, mittags und abends gleich gut | E | von Hand |
| F2 | die Unterschriften unter `vereinbarung.md` | beide haben unterschrieben | Etappe 0 | von Hand |
