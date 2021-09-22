Folgende Übungen soll dir dabei helfen dich mit den wichtigsten Befehlen vertraut zu machen mit denen du dich z.b. zwischen verschiedenen Verzeichnissen bewegen kannst oder auch Dateien und Ordner erstellen, verschieben und löschen kannst.

### Struktur
Im dem per `Git` kopierten Verzeichnis `vk21HM` befindet sich für jede Übungsaufgabe ein eigenes Unterverzeichnis. Für die folgenden Übungen befinden sich alle relevanten Dateien und Ordner in dem Verzeichnis `aufgabe1`. Das Verzeichnis hat folgende Struktur:

```
vk21HM/aufgabe1
├── ordner1
├── ordner2
├── ordner3
└── ordner4
```

### Übung 1
Mach dich mit den folgenden Befehlen vertraut. Nutze dafür den dir bereits bekannten Befehl `man` um die Man-Pages jedes einzelnen Befehls aufzurufen (z.b. `man ls`). Dabei reicht es sich vorerst nur die Beschreibungen der einzelnen Befehle einmal durchzulesen, um zu wissen wie und für was diese verwendet werden. Hinweis: Drücke `q` um die man page zu verlassen.
- [ ] `pwd`
- [ ] `ls`
- [ ] `cd` - Hinweis: Dieser Befehl ist ein shell-builtin und hat deswegen keine Man-Page. Probiere ihn deshalb am Besten einfach mal aus.
- [ ] `cat`
- [ ] `touch`
- [ ] `rm`
- [ ] `nano`
- [ ] `mv`

In dem Verzeichnis `vk21HM/aufgabe1` befinden sich verschiedene Unterverzeichnisse (siehe Struktur oben). Einige davon sind leer und können ignoriert werden. Verwende den Befehl `cd` um dich in dieses Verzeichnis zu bewegen. Mithilfe von `pwd` kannst du dir den absoluten Pfad des Verzeichnisses anzeigen lassen, in dem du dich aktuell befindest. Dieser sollte für alle kommenden Übungen folgendermaßen aussehen `/home/jupyter-<name>/vk21HM/aufgabe1`. Desweiteren kannst du mithilfe von `ls` die Namen alle Ordner und Dateien des aktuellen Verzeichnisses anzeigen lassen.

### Übung 2
In der vorherigen Aufgabe bist du in ein Verzeichnis gewechselt, welches vier Ordner beinhaltet. Bewege dich in die einzelnen Verzeichnisse hinein und finde das Verzeichnis mit den folgenden Ordnern: `erstellen`,  `lesen`, `schreiben`, `loeschen`.
- [ ] Wechsle in das Verzeichnis `lesen`: Nutze einen der oben erwähnten Befehle um den Inhalt der einzigen Datei im Verzeichnis auszulesen.
- [ ] Wechsle in das Verzeichnis `erstellen`: Nutze einen der oben erwähnten Befehle um in dem Verzeichnis eine neue (leere) Datei zu erstellen.
- [ ] Wechsle in das Verzeichnis `schreiben`: Nutze einen der oben erwähnten Befehle um den Inhalt der einzigen Datei im Verzeichnis beliebig zu ändern.
- [ ] Wechsle in das Verzeichnis `loeschen`: Nutze einen der oben erwähnten Befehle um die einzige Datei im Verzeichnis zu löschen. VORSICHT: Überprüfe das du den richtigen Pfad zu der Datei angegeben hast und nicht ausversehen eine andere löscht.

### Übung 3
Verwende einen der in Übung 1 beschriebenen Befehle um die vier Verzeichnisse der vorherigen Übung (`lesen`,  `erstellen`, `schreiben`, `loeschen`) gleichmäßig in die Ordner des Überverzeichnisses aufzuteilen (Hinweis: Dafür wird derselbe Befehl mit unterschiedlichen Argumenten mehrmals aufgerufen). Die Struktur des Verzeichnisses könnte dann beispielsweise so aussehen: 
```
vk21HM/aufgabe1
├── ordner1
│   └── schreiben
├── ordner2
│   └── loeschen
├── ordner3
│   └── erstellen
└── ordner4
    └── lesen
```