Zur Entwicklung sowie der Präsentation der Ergebnisse im Living Lab des Hermann Hollerith-Zentrums gab es einen zweitägigen Hackathon. Das Living Lab ist ein Vorlesungsraum am Hermann-Hollerith-Zentrum, der für Testzwecke von IoT-Projekten verwendet wird. Dort finden auch konventionelle Vorlesungen statt. Ein Hackathon steht für die Zusammenarbeit eines Teams über einen kurzen Zeitraum, um eine Idee zu bewerten, implementieren und den Fortschritt aufzuzeigen.
![--](https://user-images.githubusercontent.com/44967852/52563636-4f7e4b80-2e02-11e9-9859-8a30c22299eb.png)

Das Ziel war daher nach Abschluss dieser zwei Tage das MVP präsentieren zu können. So waren anderen Teilnehmer und Interessenten in der Lage einen Einblick in die Idee, die Umsetzung und das Ergebnis des Projektes erhalten.


## Vorbereitung:
Als Vorbereitung auf das Projekt wurde bereits recherchiert, welche Möglichkeiten bestehen um Amazons Dash Buttons umzufunktionieren. Sie wurden bisher insbesondere von Menschen genutzt, um das eigene Smart Home zu steuern. Dabei dienen sie unter anderem als günstige Lichtschalter. Des Weiteren gab es vereinzelt Personen die diese Hardware als Counter für bestimmte Dinge genutzt haben. Insbesondere die Vorgehen in Verbindung mit der Plattform IFTTT stellten sich dabei als besonders nützlich heraus. Für alle Lösungen die bei der Recherche gefunden wurden haben die Entwickler einen Raspberry Pi genutzt, weshalb auch wir uns für dieses Vorgehen entschieden haben.
 
Anschließend wurden die Aufgaben innerhalb des Teams verteilt, um eine Arbeitsgrundlage bis zum Start des Hackathons zu haben. Ein Teil befasste sich mit einer möglichen Umsetzung des Videos und der andere Teil mit konkreten Anwendungsfällen und deren Umsetzung.


## Durchführung:

### 1. Dash Button registrieren
Um die Dash-Buttons einzurichten wurde vorerst ein aktives Amazon Prime Konto benötigt. Um diese Voraussetzung zu erfüllen wurde ein privater Account eines Gruppenteilnehmers genutzt. Außerdem ist die zugehörige Amazon Shopping-App auf dem Smartphone notwendig. In dieser App gibt es den Tab _Meine Dash Buttons_. Hier können Kunden virtuelle Dash-Buttons anlegen. Um physische Dash-Buttons einzurichten muss man oben auf _Menü_ klicken und anschließend _Dash-Button Geräte verwalten_ wählen. Hier kann der Kunde _Einen neuen Dash Button einrichten_ wählen. Anschließend führt die App den Kunden durch den gesamten Einrichtungsprozess. Vorerst wird man darauf hingewiesen, dass man das WLAN-Passwort bereithalten sollte. Wir haben diesbezüglich das WLAN eines Routers genutzt, der extra für dieses Projekt in Betrieb genommen wurde. Innerhalb des Hochschulnetzwerkes könnte es eventuell zu Portproblemen und Zugriffsverweigerungen kommen. Anschließend muss man den Knopf des Dash Buttons solange drücken, bis die LED langsam Blau blinkt. Anschließend sollte Bluetooth an dem eigenen Handy angeschaltet werden und in der App _Verbinden_ gewählt werden. Daraufhin wird eine Verbindung zwischen dem Dash Button und dem Smartphone hergestellt. Danach muss das passende WLAN gewählt werden sowie das zugehörige Passwort eingegeben werden. Im letzten Schritt fordert Amazon den Kunden dazu auf ein Produkt zu wählen, das beim jeweiligen Tastendruck bestellt werden soll. Hier sollte man auf keinen Fall ein Produkt wählen, um zu verhindern dass aus Versehen ein Produkt bestellt wird bei der Evaluation der Lehrveranstaltung. Diesen Schritt kann man umgehen indem man in der Kopfleiste auf das _X_ drückt um den Vorgang abzubrechen. Nun ist der Dash Button zwar eingerichtet und verbindet sich mit dem WLAN, allerdings werden keine automatischen Bestellungen durchgeführt.
![Vorgehen Registrierung Dash-Buttons](https://user-images.githubusercontent.com/44967852/52563665-6624a280-2e02-11e9-9ae8-fa41f8caaebf.png)

### 2. Programm auf Raspberry Pi einrichten 

Nachdem die Dash Buttons eingerichtet wurden, konnte der Raspberry Pi darauf ausgerichtet werden die Anmeldung dieser Buttons im WLAN zu erkennen und dafür definierte Aktionen in Verbindung mit IFTTT durchzuführen. Dafür wurde vorerst die Speicherkarte des Raspberry Pies mit Hilfe eines Laptops oder Rechners ausgelesen. Anschließend kann man online ein Image von Raspbian herunterladen. Dabei handelt es sich um ein Betriebssystem für den Raspberry Pi. Um dieses Image auf der Speicherkarte zu installieren gibt es verschiedene Tools. Innerhalb des Projekts wurde dies mit Hilfe von Balena Etcher durchgeführt. Nach dem Abschluss dieses Vorgangs haben wir den Raspberry Pi an einen Bildschirm angeschlossen und mit der Stromzufuhr verbunden. Vor dem Start muss die Tastatur und eine Maus an das Gerät angeschlossen werden. Beim ersten Start sollte im Idealfall kein Passwort angegeben werden. Anschließend kann die Kommandozeile geöffnet werden. 

Innerhalb dieser Kommandozeile können die notwendigen Programme installiert werden. Es gibt mehrere Online-Projekte, die Dash Buttons bereits für verschiedene Nutzungsszenarien eingebunden haben. In der Regel funktioniert dies immer auf demselben Wege, indem der Raspberry Pi das WLAN-Netzwerk durchschnüffelt und sobald die definierte IP-Adresse eines Dash-Buttons erscheint eine bestimmte Funktion ausführt. Mit Hilfe der nachfolgenden Befehle wurde ein existierendes Github-Projekt auf dem Raspberry Pi importiert.
![Download des Github-Repositorys](https://user-images.githubusercontent.com/44967852/52563700-776daf00-2e02-11e9-9bb2-46b28389bee6.png)

Nach der Durchführung dieser Befehle konnte das Programm find_button im Ordner dasher durchgeführt werden durch folgenden Befehl:

_script/find_button_

Dieses Programm zeigt alle MAC-Adressen aller mit dem WLAN verbundener Geräte an. Sobald man einen der Dash Buttons drückt erscheint somit auch dessen MAC-Adresse und man kann sich diese für den jeweiligen Button notieren. Im nächsten Schritt musste ein Profil auf IFTTT angelegt werden. Hierzu wurde im ersten Schritt ein Google-Konto für das HHZ angelegt mit dem Namen _hhzboeblingen@gmail.com_ und dem Passwort _amazondash_. Danach kann man sich bei IFTTT mit Hilfe des Google Kontos anmelden. Auf dieser Plattform ist es möglich eigene If this then that-Regeln anlegen. Darauf wird zu einem späteren Zeitpunkt noch einmal eingegangen. Allerdings wurde für den folgenden Schritt noch der IFTTT-Maker Key benötigt. Diesen findet man unter _My Applets_ → _Services_ → Suchbegriff _Webhooks_ eingeben → _Webhooks_ auswählen → _Settings_. Als URL wird hier folgendes Format angezeigt, bei dem der Maker Key nach dem letzten Slash angezeigt wird: 

_https://maker.ifttt.com/use/MakerKey_

Nachdem alle MAC-Adressen aller Dash Buttons bekannt waren und die restlichen Vorbereitungen getroffen wurden konnte die Config-Datei des Projekts angepasst werden. Diese befindet sich ebenfalls in dem Ordner dasher und wird mit folgendem Befehl geöffnet:

_sudo nano config/config.json_

Nach Aufruf dieser Datei liegt bereits ein Code mit Beispielen vor. Diesen muss man entsprechend ändern, um dem Raspberry Pi zu zeigen auf welche MAC-Adresse er mit welchem Event reagieren soll. Die Anpassung erfolgte wie im folgenden Beispiel erklärt:
![Anpassung der Config-Datei](https://user-images.githubusercontent.com/44967852/52564079-7721e380-2e03-11e9-81d4-af2f423764a7.png)

So kann ein beliebiger Name für jeden Button festgelegt werden sowie die zugehörige MAC-Adresse. Innerhalb des Projekts wurde immer der Markenname des Dash Buttons sowohl als Name, als auch als Eventname festgelegt. So heißt das Event eines Schwarzkopf-Dash Buttons _schwarzkopf_button_. Zuletzt musste noch der IFTTT-Maker Key in der URL hinterlegt werden. Nach diesem Schritt waren alle notwendigen Programme auf dem Raspberry Pi angepasst. 

### 3. Aktionen in IFTTT erstellen

Um die richtigen Aktionen durch die definierten Post-Request in der Config-Datei des Raspberry Pis auszuführen, muss man ein Applet für jeden Button anlegen. Dafür geht man folgendermaßen vor:
1. Man meldet sich mit dem zuvor genannten HHZ-Gmail Konto auf IFTTT an
2. My Applets
3. New Applet
4. +this wählen
5. Webhooks-Service wählen
6. Receive a web request wählen
7. Als Eventname denselben Namen verwenden, der in der URL innerhalb der config-Datei auf dem Raspberry Pi verwendet wurde
8. +that wählen
9. Google Sheets wählen
10. Add row to spreadsheet wählen
11. Spreadsheet Name definieren: Dieser sollte für jedes der folgenden Applets jeweils derselbe sein. Innerhalb des Projekts wurde das Spreadsheet Course Evaluation System definiert.
12. Formatted Row definieren: Die Werte OccuredAt und EventName wurden verwendet, um eine Nachvollziehbarkeit der Ergebnisse für die Entwickler zu gewährleisten. Im produktiven Umfeld können diese Eigenschaften auch entfernt werden. Des Weiteren müssen Buttons die für Gut stimmen sollen eine 1 sowie das Wort Gut in jeweils eine eigene Zeile schreiben. Dies sieht wie folgt aus: _{{OccurredAt}} ||| {{EventName}} ||| 1 ||| Gut_. Bei Buttons die jeweils für Schlecht stimmen sollen wurde eine 0 sowie das Wort Schlecht hinzugefügt.
13. Drive folder path definieren: Dazu wird bei jedem Applet der Pfad auf _IFTTT/MakerWebooks_ angepasst. Falls sich in diesem Ordner noch kein Spreadsheet mit dem bei Punkt 11 definierten Namen befindet, wird ein neues Spreadsheet bei der ersten Bewertung erzeugt.
14. Create Action wählen
15. Finish wählen

Nachdem diese Schritte für jeden Button durchgeführt wurden sieht die Applet-Übersicht folgendermaßen aus:
![Applets](https://user-images.githubusercontent.com/44967852/52564217-e13a8880-2e03-11e9-9119-0c7ef780526e.png)

Für jeden Aufruf eines Applets wird nun eine neue Zeile in das aktuelle Spreadsheet geschrieben. Je nach Button steht jeweils eine 1 oder eine 0, sowie ein Gut oder Schlecht in der Zeile. Nach den erfolgreichen Tests konnte mit der Konfiguration des Spreadsheets begonnen werden.

### 4. Google Spreadsheet konfigurieren 

Wie schon zuvor erwähnt, wurde bereits ein Spreadsheet durch die Tests angelegt. Somit fehlte nur noch eine Übersicht, mit Hilfe derer der Professor jeweils auf den ersten Blick erkennen kann wie gut seine Vorlesung bewertet wurde. Dies wurde innerhalb der ersten zwei Zeilen umgesetzt. In einer Zelle werden die positiven Bewertungen gezählt, in der zweiten die negativen Bewertungen und in der dritten Zelle die gesamte Anzahl der Bewertungen. Daraus wiederum wird in Zelle vier der prozentuale Anteil der positiven Bewertungen berechnet. Die Formeln für die Berechnungen sind in Google Docs ähnlich denen von Microsoft Excel. 
![Tabellenkopf Spreadsheet](https://user-images.githubusercontent.com/44967852/52564280-121abd80-2e04-11e9-820b-6640bfc52834.png)
Da die neuen Werte der Dash Buttons jeweils in die erste noch nicht beschriebene Zeile geschrieben werden, kommt es hier zu keinerlei Problemen. 

### 5. Makro für die langfristige Speicherung der Spreadsheet-Daten

Nachdem die Umsetzung der Darstellung des Bewertungsergebnisses überprüft wurde, musste noch ein Weg gefunden werden um die Ergebnisse langfristig verfügbar zu machen. Dies wurde mit Hilfe eines Skripts umgesetzt, das im Hintergrund des Google Spreadsheets läuft. Dazu musste im Vorfeld noch ein neues Tabellenblatt mit dem Namen _Log_ angelegt werden, in dem die Bewertungen in Zukunft archiviert werden. Somit sind die zwei Tabellenblätter _Eingaben_ und _Log_ vorhanden um folgendes Skript auszuführen, welches über _Tools_ → _Skripteditor_ im Google Spreadsheet erreicht werden kann:
![Makro für Datenübertragung](https://user-images.githubusercontent.com/44967852/52564339-35de0380-2e04-11e9-9dd3-5071b098b5b7.png)

Wie man sehen kann, werden im ersten Schritt die Daten des _Eingaben_-Tabellenblatts in das _Log_-Tabellenblatt kopiert. So können Professoren auch in Zukunft die vergangenen Ergebnisse anschauen. Im zweiten Schritt werden alle Daten, außer die zwei Kopfzeilen, aus dem aktuellen Tabellenblatt gelöscht. Dieser Vorgang wird jede Nacht zwischen 0:00 Uhr und 1:00 Uhr durchgeführt. Um dies zu erreichen, musste ein Trigger definiert werden. Dies wurde unter _Bearbeiten_ → _Trigger des aktuellen Projekts_ → _Trigger hinzufügen_ getan. Hier werden alle im Skript vorhandenen Funktionen aufgeführt und der Benutzer kann festlegen zu welcher Zeit die jeweilige Funktion durchgeführt werden soll. Der Trigger wurde folgendermaßen definiert:
![Trigger Datenübertragung](https://user-images.githubusercontent.com/44967852/52564388-57d78600-2e04-11e9-9347-b40cc0430a76.png)

Um das Skript sofort zu testen kann man es auch über den Play Button im Skripteditor starten. Falls es bei den nächtlichen Übertragungsjobs zu Fehlern kommen sollte bekommt der Nutzer eine E-Mail.