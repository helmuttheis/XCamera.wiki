## Installation
Zuerst muss in Windows das sogenannte Sideloading aktiviert werden, dadurch können UWP-Apps installiert werden, die nicht über den Windows-Store heruntergeladen wurden. Dazu einfach in die Windows-Suche "Entwicklerfunktionen verwenden" eingeben und in dem sich öffnenden Fenster die Option "Apps querladen" auswählen. \n
Außerdem muss ein Zertifikat installiert werden, dieses liegt der Installtionsdatei bei. Durch Doppelklick kann das Zertifikat ausgeführt werden. Dann kann die Installation über "Zertifikat installieren" gestartet werden. Im ersten Fenster am Besten "Lokaler Computer" auswählen, andere konnte ich nicht testen. Im folgenden Fenster bei "Alle Zertifikate in folgendem Speicher speichern" "Vertrauenswürdige Stammzertifizierungsstellen" auswählen und die Installation abschließen. \n
Diese beiden Schritte sollten nur einmal ausgeführt werden müssen. 
Danach kann die Installationsdatei ".appxbundle" ausgeführt werden.

## Update
Zum Updaten der Anwendung vorgehen wie bei der Installation, beim ausführen der ".appxbundle"-Datei sollte in dem Fenster auch "Aktualiesieren" stehen. Bereits vorhandene Daten bleiben erhalten.

## Bilder aufnehmen
Aus der Liste auf der Startseite kann ein Projekt ausgewählt werden. Ist noch kein Projekt vorhanden oder soll ein neues erstellt werden, kann dies mit dem "neu" Button gemacht werden. Dann kann "Take Photo" ausgewählt werden und die Kamera öffnet sich (beim ersten Start nach Bestätigugn der Berechtigung). Nach Aufnahme und Bestätigung des Fotos öffnet sich in der App ein Fenster mit Auswahlmöglichkeiten in den verschiedenen Kategorien. Sind die passenden Tags noch nicht vorhanden können sie mit dem "+" hinzugefügt werden. Im unterstens Feld kann ein freier Kommentar eingegeben werden. Mit speichern werden die Daten in der Datenbank abgespeichert.

## Daten bearbeiten
Sollen Daten von bereits aufgenommenen Bildern nochmal bearbeitet werden, kann nach der Wahl des Projekts der Button "Pick Photo" ausgewählt werden. Dort erscheint nun eine Liste aller vorhandenen Bilder. Wählt man ein Bild aus öffnet sich das selbe Fenster wie bei der Aufnahme des Bilds.

## Datenbank vom Server laden
Um Daten vom Server (XCameraManager) laden zu können, muss der Server aktiv sein. Dann kann über den Button "verbinden" die IP-Adresse des Servers eigegeben werden und die Verbindung hergestellt werden. Es wird eine Liste mit allen auf den Server leigenden Projekten angezeigt, aus dieser kann ein Projekt ausgewählt werden, dessen Datenbank auf den Server geladen wird. Dies dient dazu, um nach der Ausfnahme eines Bildes in den Dropdowns alle Auswahlmöglichkeiten zu haben.

## Daten an Server senden
Um Daten an den Server senden zu können muss einmal die Verbindung, wie in "Datenbank vom Server laden" beschrieben, ausgeführt werden. Danach können einfach mit dem "Senden" Button an jeden Projekt, die neuen Bilder und ihre Daten übertragen werden. Der Server sollte entprechende Log-Meldungen anzeigen.