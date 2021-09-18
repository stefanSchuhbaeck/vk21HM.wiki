# Übung 3

In der Datei `rad20210815min.csv` befinden sich Messdaten von Fahrrad-Zählstellen. 
Es werden im 15 Minuten Takt die Anzahl der FahrradfahrerInnen gezählt, die über eine
definierte Messlinie fahren. Es wird getrennt pro Richtung gezählt sowie die gesamt Zahl.  

### Struktur

| datum | uhrzeit_start | uhrzeit_ende | zaehlstelle | richtung_1 | richtung_2 | gesammt |
|-------|---------------|--------------|-------------|------------|------------|---------|

```
$ head rad20210815min.csv
datum,uhrzeit_start,uhrzeit_ende,zaehlstelle,richtung_1,richtung_2,gesamt
2021-08-01,00:00,00:15,Arnulf,0,0,0
2021-08-01,00:15,00:30,Arnulf,0,0,0
2021-08-01,00:30,00:45,Arnulf,0,0,0
2021-08-01,00:45,01:00,Arnulf,0,0,0
2021-08-01,01:00,01:15,Arnulf,0,0,0
2021-08-01,01:15,01:30,Arnulf,0,0,0
2021-08-01,01:30,01:45,Arnulf,0,0,0
2021-08-01,01:45,02:00,Arnulf,0,0,0
2021-08-01,02:00,02:15,Arnulf,0,0,0
```

### Aufgaben:

- [ ] Wie viele Einträge gibt es in der gesamten Datei. 
- [ ] Wie viele Zählstellen gibt es in dem Datensatz.
- [ ] Wie viele Messungen gibt es pro Zählstelle. *Hinweis:  pro Zählstelle ein Befehl.*
- [ ] Extrahiere alle Zählungen für die Messstelle `Olympia` in eine neue Datei mit den Namen `radQlympia.csv`.
      Stelle dabei sicher, dass auch die Überschriften Zeile in der neuen Datei enthalten ist *Hinweis: zwei getrennte Befehle.*
- [ ] An welchem Tag und Uhrzeit (Spalte `gesamt`) waren die meisten Radler im Oympia Park unterwegs.
- [ ] An welcher Zählstelle war am 18.08.2021 um 16:30 am meisten los?

### Befehle

- `cat`
- `cut`
- `uniq`
- `wc`
- `grep`
- `sort`
-  `|`, `>`, `>>`

### Quelle Daten

[München Open Data Portal](https://www.opengov-muenchen.de/dataset/daten-der-raddauerzaehlstellen-muenchen-august-2021)