## Ansatz/Ziel:

Ziel dieses Projektes ist es, mit Hilfe von IoT-Unterstützung eine Evaluierung von Vorlesungen mit möglichst geringem Aufwand für die Studierenden zu ermöglichen. Der Aufwand soll sich in der benötigten Zeit, den benötigten Ressourcen und der Auwerung beschränken. Das Ziel dieses Projektes ist die Evaluierung so einfach und schnell wie möglich für alle Kursbeteiligten zu gestalten und dem Dozenten eine Rückmeldung zu geben, wie dieser Kurs bei den Studenten angekommen ist. Hierfür wurden folgende Mittel verwendet:

    Amazon Dash Buttons
    Rasperry Pi
    Google Spreadsheet zum lesen und schreiben von Ergebnissen

Durch die Amazon Dash Buttons ist es möglich, durch Knopfdruck eine Information im Bereich des WLAN-Netzwerkes zu versenden. Diese Buttons werden konfiguriert, sodass ein Ergebnis für den Erfolg des Kurses versendet wird. Die gegebene Info wird in die Datenbank geschrieben und kann zur Evaluierung eines Kurses verwendet werden.

Prozess: Die Dash-Buttons werden dazu verwendet, um eine Bewertung abzugeben. So sind immer 2 Dash-Buttons für eine Frage notwendig. Damit die Dash-Buttons vom Rasberry Pi gefunden werden können, muss folgender Code ausgeführt werden:

`#!/bin/sh`

`sudo node node_modules/node-dash-button/bin/findbutton`

Die Dash-Buttons werden anschließend gedrückt und vom Rasberry Pi gefunden. Der eine Dash-Button liefert als Wert "True" zurück und der andere als Wert "false" (Ein Prozess zur Verwendung und Fremdentzweckung des eigentlichen Sinnes von Dash-Buttons finden Sie hier: [Dash-Button hacken](https://www.giga.de/unternehmen/amazon/tipps/amazon-dash-button-hack-so-baut-ihr-den-dash-button-um/)).

Die Dash-Buttons können durch einen Rasperry Pi konfiguriert werden. So wird durch einen Rasperry Pi die Verbindung des Dash-Buttons mit dem WLAN verändert, sodass beim Klick nicht die vorhergesehene Funktion erfüllt , sondern der codierte Wert versendet wird (Die Veränderung des Dash-Buttons durch den Rasperry Pi finden Sie hier: [Einsatz Rasperry Pi]).
So werden den Rasberry-Pi die Daten eines Amazon-Dash-Buttons mitgeteilt:
![button-code](https://user-images.githubusercontent.com/44341107/52163612-9ffbf780-26e4-11e9-9417-21067df33033.PNG)

Den Code zur Ergebnisverwaltung und Übergabe an Google Spreadsheets finden Sie hier: [Dasher.js](https://github.com/Seyit24/Course-Evaluation-System/blob/master/dasher.js)

Sobald gestartet, wird der Wert in eine Google-Tabelle (Spreadsheet) geschrieben. So steht der Eintrag des Datums und der Uhrzeit in einer Spalte, in der nächsten welcher Button, in der nächsten true oder false als wert (1 und 0) und dahinter die Bezeichnung (gut oder schlecht). Das Ergebnis wird täglich um 00 Uhr von der vorhandenen Spreadsheet Tabelle in eine weitere vorhandene Tabelle kopiert und die Tabelle geleert. So sind alle Ergebnisse in einer Tabelle (Tägliche Trennung) einsehbar und in der neuen Tabelle ist das tägliche Ergebnis vorhanden.

Im Spreadsheet wurde zusätzlich Makros eingebunden. Durch einen täglich laufenden Trigger auf den Code, wird von der vorhandenen Tabelle eine Kopie in eine weitere unter diesem Spreadsheet vorhandene Tabelle geschrieben. Durch mehrere "-" wird der Tagesunterschied in der "Backup-Tabelle" gespeichert. Die Haupttabelle in die der Rasperry Pi die Ergebnisse speichert, wird im Anschluss an die Kopie geleert, sodass neue Einträge vom kommenden Tag erfolgen.

## Problem bei der Implementierung

Das größte Problem ist die unveränderbare Zeiteinstellung bei den Amazon-Dash-Buttons. Es kann nicht eingestellt werden, wie oft in welcher Zeitspanne die Dash-Buttons bedient werden können. Nach jedem Klick wird durch das Verbinden und wieder ausschalten insgesamt 10 Sekunden beansprucht. Somit ist es nur möglich, alle 10 Sekunden den gleichen Button zu betätigen. 
Einen Umgang dieses Problems haben wir damit erreicht, dass wir an 4 verschiedenen Stellen Gut/Schlecht-Buttons angebracht haben, sodass es sich an der Tür beim Ausgang nicht staut, sondern das einzelne Tischreihen auch die Möglichkeit haben, den Button zu drücken und anschließend rauszulaufen.

Ein weiteres Problem ist das der Rasberry-Pi bei einem Neustart den Dienst für die Ergebnisannahme der Dash-Buttons nicht automatisch startet. Der Dienst ist im Autostart, wird jedoch nicht automatisch gestartet. So muss der Prozess erneut gestartet werden, kann jedoch direkt nach dem Booten durch folgenden Befehl gestartet werden:
(Wie wird der Ausgeführt?)