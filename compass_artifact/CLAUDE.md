# max-bausteine

**Diese Datei nennt, wann eine Arbeit an einem Baustein fertig ist. Wie etwas geht, steht in der README des Ordners.**

Bevor du ein Modul baust oder einen Patch, eine README oder eine Anleitung änderst, lies in `README.md` „Was ein Baustein sein soll“, „Wie ein Familienordner aussieht“ und „Was jeder Testpatch trägt“. Vor einem Hörtest lies dort „Wie der Hörtest eines Moduls aussieht“.

**Neues nennt kein Projekt beim Namen und keinen festen Pfad,** siehe Regel 17 in `Desktop\C\CLAUDE.md`.

**Eine neue Bedienung, ein neuer Parameter oder ein neuer Patch ist erst fertig, wenn diese fünf stimmen:**

| Stelle | Was dort steht |
|---|---|
| `<familie>\ANLEITUNG.md` | was du tust und was du hörst |
| Hover-Text und `varname` im Patch, im Testpatch auch Kopfzeile und erste Schritte | derselbe Satz wie in der Anleitung |
| `<familie>\README.md` | Stand, was geprüft und was offen ist |
| Datenblatt in `Desktop\C\katalog\bausteine\` | Text und Schema; die Tabelle schreibt `node katalog\datenblatt.mjs` |
| bei einem Modul: Abschnitt „Hörprobe“ in der README und `<modul>.hoerprobe.json` | der Hörtest, Form in `README.md` |

**Eine Hörprobe prüfst du selbst, an Diagnose und Pegel.** Der Nutzer hört nur zur Anregung und meldet sich nur, wenn ihm etwas Negatives auffällt. Auf seinen Befund wartest du nicht, und er bewertet keinen Block.

**Nach jedem Lauf von `pruefen` gibst du den Block „Meldung an den Nutzer“ aus `hoerprobe_auswerten.py` weiter,** von dir aus und in derselben Antwort. Kennst du eine Ursache besser als seine Vermutung, ergänzt du sie.

**Eine Änderung an `.gendsp` oder einem Skript prüfst du mit einer Kopie unter anderem Namen oder nach einem Neustart von Max.** Max hält beide für die Sitzung im Speicher, sonst prüfst du den alten Code.

**Bricht ein Commit am Hook ab, behebst du den Befund im Patch, nicht im Hook.**

Eine Zeile „nicht angefasst“ für den Katalog in einer Change-Liste braucht einen Grund: Sie sagt, warum sein Text noch stimmt, nicht nur, dass die Ein- und Ausgänge gleich blieben.
