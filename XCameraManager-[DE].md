
## Installation
Entpacken der XCameraManager.zip Datei an einen beliebigen Ort. Starten des Programm mit der XCameraManager.exe Datei.
Beim ersten Starten der Anwendung muss bei der Auswahl "Verzeichnis" der gewünschte Speicherort für die Bilder (außerhalb des Installationsordners ist empfohlen) und die zugehörigen Datenbanken ausgewählt werden.

## Update
Zum updaten des Programm genauso vorgehen wie bei der Installation und die vorhandenen Daten überschreiben. Alle Einstellungen sollten erhalten bleiben.
### Datenbankupdate
Sollte ein Datenbankupdate nötig sein, kann dies über "Extras > Patch Datenbank" durchgeführt werden. Infos ob ein Datenbankupdate nötig ist, können in der [[Versionshistorie|https://github.com/helmuttheis/XCamera/wiki/Was-ist-neu-%5BDE%5D#datenbankupdate]] gefunden werden. 

## Einrichtung des Speicherortes
Standardmäßig werden die Fotos und die Datenbank in einem Ordner mit dem Projektnamen in dem im Manager gewählten Verzeichnis abgelegt. Es gibt die Möglichkeit die Fotos und die Datenbank auch tiefer in der Ordnerstruktur abzulegen. Zum Beispiel anstelle von "...\<Projektname>\" in "...\<Projektname>\Fotos\XCamera\". Dafür muss in der Datei "XCameraManager.xml", die im Installationsverzeichnis des Managers liegt, bei der Einstellung "pathDbSuffix", bzw. "pathPicSuffix", zwischen den spitzen Klammern `Fotos\XCamera` hinzugefügt werden. Dabei darauf achten und dass davor und danach keine Backslash sind, ansonsten kann der Ordner frei verändert werden.


Wenn schon Fotos und Datenbanken vorhaden sind, kann mit "Extras > Daten verschieben" die Ordnerstruktur angepasst werden. In dem sich öffnenden Fenster einfach die alten und neuen Suffixe eingeben. Mit "OK" kopiert das Programm alle Datenbanken und zugehörigen Bilder an die neuen Orte. Die neuen Suffixe werden auch direkt in die Config eingetragen.
> **Hinweis** Diese Funktion bitte aktuell noch vermeiden zu nutzen, da ich noch nicht genug testen konnte, dass dabei keine Daten verloren gehen können!
Und nur bei frisch gestartetem Programm verwenden!

## Neues Projekt erstellen 
Ein neues Projekt kann unter dem Menüpunkt "Projekt > Neu" erstellt werden. Nach Bestätigung der Namenseingabe kommt eine Meldung ob Demodaten erzeugt werden sollen, dies ist noch übrig geblieben von unseren Tests. "Nein" erzeugt in diesem Fall ein leeres Projekt.

## Projekt öffnen und bearbeiten
Im Dropdown-Menü "Projekte" werden alle Projekte im festgelegten Ordner angezeigt. Die drei Punkte daneben öffnen den Datei-Explorer mit dem Ordner des Projekts.
### Neue Tags hinzufügen
Neue Tags können einfach eigegeben und mit Enter bestätigt werden.
### Suchen
Suchbegriffe können in den Dropdowns ausgewählt werden. Soll kein Suchbegriff für eine Kategorie ausgewählt werden, kann der Text wieder gelöscht werden. Die gefundenen Bilder werden in der Liste darunter angezeigt. Ist ein Bild ausgewählt wird es rechts angezeigt und darüber stehen die zugehörigen Tags.

## (experimentell) Bilder in Liste anzeigen
Am unteren rechten Rand des Fenster ist eine Auswahl "Bilder in Liste anzeigen", diese Zeit die Bilder nach der Suche klein in der Liste mit an. Aktuell nur für wenige Bilder geeignet, da das gesamte Bild geladen wird und daher viel Arbeitsspeicher verbraucht wird.

## Verbindung starten
Eine Verbindung kann bei "Extras > Verbindung" gestartet werden. In dem sich öffnenden Fenster muss die IP-Addresse ausgewählt werden, die im Lokalen Netzwerk gültig ist. Dann kann der Server gestartet werden, solange der Server läuft können Daten von anderen Geräten übertragen werden. Ist die Übertragung abgeschlosse, kann der Server mit "Stop" wieder beendet werden und das Fenster schließt sich automatisch.
### Übertragen lokal
Zur Nutzung der XCamera-App und des Manager einem Windows 10 Rechner muss der Zugriff für die App lokal erlaubt werden. Dies erfolgt über den Menüpunkt "Extras > XCamera lokal Freischalten". Dieser Schritt muss auf jeden Rechner nur einmal durchgeführt werden.

## Aktuelle Suche in Word exportieren
Über den Menüpunkt "Projekt > Als Word Dokument" können die aktuell gesuchten Bilder in ein Word-Dokument exportiert werden. Dabei werden die Daten nach einem Template eingefügt, weitere Infomationen finden Sie hier: [[Export in Word [DE]|https://github.com/helmuttheis/XCamera/wiki/Export-in-Word-%5BDE%5D#export-in-word]].