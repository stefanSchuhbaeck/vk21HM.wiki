
In dieser Übung verwenden wir die Kommandozeile um uns einen Überblick über größeren Dateien zu 
verschaffen. Wir verwenden hier die Datei `aufgabe2/rad20210815min.csv` aus dem Git-Repo. Hierbei
handelt es sich um Messdaten von Fahrrad-Zählstellen in München. Die Original Quelle findest du [hier][1].
Die Datei wurde minimal angepasst um ein paar der kommenden Filter Befehle zu vereinfachen. 

### Befehle

Mach dich wieder folgenden Befehlen vertraut in dem du die man pages kurz überfliegst. 

- `cat`
- `head`
- `wc`
- `grep` - Hinweis: Sehr mächtiges Tool! Wir verwenden hier nur Text-Matching
  und keine komplexen RegEx (Reguläre Ausdrücke). Mehr infos [hier][2]  oder im großen weiten Internet.
- `sort`
-  `|`, `>`, `>>` - Hinweis: shell-buildin wie `cd`
- `cut`
- `uniq`


### Struktur

Die Datei enthält Messdaten im 15 Minuten Takt für Fahrrad Messstellen in München.
Es gibt 7 Spalten die mit einem Komma `,` getrennt sind. Pro Messpunkt (Zeile) werden 
die FahrradfahrerInnen gezählt, die über eine definierte Messlinie fahren. Es wird 
getrennt pro Richtung gezählt sowie die gesamt Zahl.

| datum | uhrzeit_start | uhrzeit_ende | zaehlstelle | richtung_1 | richtung_2 | gesammt |
|-------|---------------|--------------|-------------|------------|------------|---------|

Schau dir einmal den Anfang der Datei mit dem Befehl `head` an um einen ersten Überblick zu bekommen. Mit `tail` kannst du 
das Ende anschauen. (Was macht die option `-n` sowohl bei `head` als auch bei `tail`?)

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

### Übung 1 (Vorbereitung):

- [ ] Erstelle eine Kopie der Datei mit dem Namen `rad.csv` und arbeite mit dieser Kopie. Falls du die Datei mit einem Befehl 
      aus versehen überschreibst hast du noch ein Backup. Ansonsten gilt wie immer: `No backup no mitleid ;)`
- [ ] Wie viele Einträge (Zeilen) gibt es in der gesamten Datei. *Hinweis: zwei Befehle verbinden*

### Übung 2 (Filtern):

Eine Häufige Aufgabe ist es in Dateien etwas zu finden bzw. sich Zeilen
auszugeben die eine bestimmte Zeichenfolge enthalten. Eines der Tools im
Terminal hierfür is `grep`. Man kan `grep` direkt über `grep [OPTION] PATTERN [FILE ...]` 
(alles in `[]` ist optional) aufrufen. Alternativ kann man den Output eines
anderen Befehls über eine Pipe nach `grep` umleiten: `foo | bar | grep  PATTERN
| baz > output.txt. Man kann auch mehrere `grep` aufrufe hintereinander schalten.

- [ ] Verwende Grep und such nach dem Pattern `"Olympia"` in der Datei `data.csv`
- [ ] Füge zu dem vorherigen Befehle die Option `-n` hinzu um dir die Zeilennummer auszugeben
      in der ein Match gefunden wurde. 
- [ ] Extrahiere jetzt alle Zeilen aus `data.csv` die `"Olympia"` enthalten schreib diese in eine neue Datei mit
      dem Namen `olympia.csv`. Hinweis: Stell sicher das du hier **nicht** mehr die Option `-n` verwendest.

### Übung 3 (Sortieren):

In der Datei `olympia.csv` sind jetzt nur noch die Messwerte für eine Messstelle enthalten. Für die 
nächsten 3 Aufgaben arbeiten wir nur mit dieser Datei. Mit dem Befehl `sort` ist es möglich Zeilen 
Alphabetisch zu sortieren. In `sort` gibt es auch die Möglichkeit Zeilen nicht nur nach dem ersten 
Zeichen zu sortieren sondern auch basierend auf Spalten. 

- [ ] Schau dir nochmal die man page für `sort` an und such vor allen nach den Optionen `-k` und `-t`
- [ ] Sortiere nun die Datei `olympia.csv` nach der Spalte `gesamt` und gib aus an welchem Tag und Uhrzeit 
      im Olympia Park am meisten los war. 
- [ ] Verbinde filtern und sortieren: Um Welche Uhrzeit war am 18.08.2021 am meisten los.

### Übung 4  Zusatz

Schau dir folgenden Befehl an und überlege dir war der Befehl macht bevor du ihn ausführst. `cut rad.csv | cut -d , -f 4 | uniq` 
Wenn du dir nicht sicher bist führe die Befehle nacheinander aus und schau die die man pages der Befehle an.

```
cut rad.csv
cut rad.csv | cut -d , -f 4
cut rad.csv | cut -d , -f 4 | uniq
```

- [ ] Mit der Information welche anderen Messtellen es gibt kannst du die vorherigen aufgaben mit einer anderen Messstelle 
wiederholen.


### Quelle Daten

[München Open Data Portal][1]

1: https://www.opengov-muenchen.de/dataset/daten-der-raddauerzaehlstellen-muenchen-august-2021
2: https://regexr.com/

