# Praktisches Arbeiten mit Git 

## Szenario 1: Ein neues Projekt erstellen
### Was ist der Unterschied zwischen Working Directory, Staging Area und Repository? 
Working Directory: lokaler Arbeitsordner mit den bearbeiteten Dateien
Staging Area: Bereich mit den Daten, die in den nächsten Commit vorgemerkt werden
Repository: Ist eine Art von Datenbank, in der Git die verschiedenen Zustände jeder Datei eines Projekts über die Zeit hinweg ablegt.
### Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden? 
Damit wird gezielt ausgewählt, was in den Commit rein soll und was nicht. So lassen sich zusammengehörige Änderungen bündeln.
### Welche Informationen werden in einem Commit gespeichert? 
Ein Commit speichert einen Snapshot der Dateien, Autor, Datum, Commit-Nachricht, Hash und Verweis auf den Parent-Commit. 

## Szenario 2: Änderungen nachvollziehen 
### Was zeigt git diff an?
zeigt Änderungen zwischen Working Directory und Staging Area (noch nicht vorgemerkt). 
### Worin unterscheiden sich git diff und git diff --staged?
zeigt Änderungen zwischen Staging Area und dem letzten Commit (was der nächste Commit enthalten würde). 
### Warum sind aussagekräftige Commit-Nachrichten wichtig? 
Weil damit die Historie verständlich bleibt, die Fehlersuche erleichtern und die Teamarbeit vereinfachen.


## Szenario 3: Einen Fehler rückgängig machen 
### Was ist der Unterschied zwischen git restore und git restore --staged?
git restore: verwirft Änderungen im Working Directory
git restore –staged: nimmt die Dateien nur aus der Staging Area heraus, der Inhalt bleibt
### Welche Änderungen gehen beim Wiederherstellen einer Datei verloren? 
Nicht committete Änderungen im Working Directory

## Szenario 4: Ein neues Feature entwickeln (Branching) 
### Warum verwendet man Branches? 
Damit an Features isoliert gearbeitet werden kann und die stabile Version unverändert bleibt
### Was passiert mit den Dateien beim Wechsel zwischen Branches? 
Die Dateien im Working Directory werden gegen den Stand des Ziel-Branches ausgetauscht
### Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches? 
Durch Branches ist parallele Entwicklung, ein stabiler Main, verwerfen von Experimenten und der Review vor der Integration möglich

## Szenario 5: Das neue Feature integrieren (Merge) 
### Was passiert bei einem Merge?
Git führt die Änderungen von zwei Branches zusammen, was über einen Merge-Commit oder Fast-Forward passiert
### Was versteht man unter einem Fast-Forward-Merge? 
Der Main Zeiger wird nur nach vorne verschoben, ohne dass ein neuer Commit gemacht wird.
### Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden? 
Weil der Branch nur ein Zeiger ist. Die Commits sind nach dem Merge über den Main verfügbar und daher nicht verloren.

## Szenario 6: Einen Merge-Konflikt lösen 
### Wann entsteht ein Merge-Konflikt? 
Wenn beide Branches dieselben Zeilen unterschiedlich ändern und Git nicht automatisch entscheiden kann
### Wie kennzeichnet Git widersprüchliche Änderungen? 
<<<<<<< HEAD, ======= und >>>>>>> branchname umschließen die beiden Varianten 
### Wie kann ein Merge-Konflikt aufgelöst werden? 
Die Datei wird bearbeitet, dabei die Marker entfernt und mittels git add wieder in die Staging Area und dann committed.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren 
### Wie funktioniert git revert?
git revert berechnet die Gegenänderung eines Commits und committed diesen
### Warum wird beim Revert ein neuer Commit erzeugt?
Damit die Historie vollständig und nachvollziehbar bleibt
### Was ist der Unterschied zwischen git revert und git reset? 
reset: verschiebt den Branch-Zeiger zurück und entfernt Commits aus der Historie
revert: schreibt die Historie nicht um

## Szenario 8: Änderungen vorübergehend sichern (Stashing) 
### Wozu dient git stash? 
Sichert uncommittede Änderungen vorübergehend und stellt ein sauberes Working Directory her
### Wann ist Stashing sinnvoll? 
Wenn schnell Branches gewechselt werden soll, und noch nichts committed werden soll
### Was ist der Unterschied zwischen git stash apply und git stash pop? 
apply: stellt Änderungen wieder her und behält den Stasch
pop: stellt sie wieder her und löscht den Stash

## Szenario 9: Mit einem Remote-Repository arbeiten
### Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository? 
lokal: liegt auf dem Rechner
remote: liegt auf einem Server
### Worin unterscheiden sich git fetch und git pull? 
fetch: lädt nur die neuen Dateien herunter, holt neue Commits und Referenzen vom Remote, ohne sie im aktuellen Branch unterzumischen
pull: ist ein fetch + merge in den aktuellen Branch
### Was passiert bei git push? 
Überträgt die lokalen Commits zum Remote und aktualisiert dort den Branch

 
## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests) 
### Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten? 
Jeder arbeitet auf einen eigenen Branch und die Ergebnisse werden per Merge zusammengeführt
### Welche Aufgabe haben Pull Requests bzw. Merge Requests? 
Ermöglichen Code-Review, Diskussion und automatische Tests vor der Integration
### Warum sollte der Hauptbranch möglichst stabil bleiben? 
Da er die lauffähige Version für Releases und die Grundlage aller neuen Branches ist.
