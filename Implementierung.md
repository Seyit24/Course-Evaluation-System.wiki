Ansatz/Ziel:

Ziel dieses Projektes ist es, mit Hilfe von IoT-Unterstützung eine Evaluierung von Vorlesungen mit möglichst geringem Aufwand für die Studierenden zu ermöglichen. Der Aufwand soll sich in der benötigten Zeit, den benötigten Ressourcen und der Auwerung beschränken. Das Ziel dieses Projektes ist die Evaluierung so einfach und schnell wie möglich für alle Kursbeteiligten zu gestalten und dem Dozenten eine Rückmeldung zu geben, wie dieser Kurs bei den Studenten angekommen ist. Hierfür wurden folgende Mittel verwendet:

    Amazon Dash Buttons
    Rasperry Pi
    Google Spreadsheet zum lesen und schreiben von Ergebnissen

Durch die Amazon Dash Buttons ist es möglich, durch Knopfdruck eine Information im Bereich des WLAN-Netzwerkes zu versenden. Diese Buttons werden konfiguriert, sodass ein Ergebnis für den Erfolg des Kurses versendet wird. Die gegebene Info wird in die Datenbank geschrieben und kann zur Evaluierung eines Kurses verwendet werden.

Prozess: Die Dash-Buttons werden dazu verwendet, um eine Bewertung abzugeben. So sind immer 2 Dash-Buttons für eine Frage notwendig. Der eine Dash-Button liefert als Wert "True" zurück und der andere als Wert "false" (Ein Prozess zur Verwendung und Fremdentzweckung des eigentlichen Sinnes von Dash-Buttons finden Sie hier: [Dash-Button hacken]).

Die Dash-Buttons können durch einen Rasperry Pi konfiguriert werden. So wird durch einen Rasperry Pi die Verbindung des Dash-Buttons mit dem WLAN verändert, sodass beim Klick nicht die vorhergesehene Funktion erfüllt , sondern der codierte Wert versendet wird (Die Veränderung des Dash-Buttons durch den Rasperry Pi finden Sie hier: [Einsatz Rasperry Pi]).

Sobald gestartet, wird der Wert in eine Google-Tabelle (Spreadsheet) geschrieben. So steht der Eintrag des Datums und der Uhrzeit in einer Spalte, in der nächsten welcher Button, in der nächsten true oder false als wert (1 und 0) und dahinter die Bezeichnung (gut oder schlecht). Das Ergebnis wird täglich um 00 Uhr von der vorhandenen Spreadsheet Tabelle in eine weitere vorhandene Tabelle kopiert und die Tabelle geleert. So sind alle Ergebnisse in einer Tabelle (Tägliche Trennung) einsehbar und in der neuen Tabelle ist das tägliche Ergebnis vorhanden.

Im Spreadsheet wurde zusätzlich Makros eingebunden. Durch einen täglich laufenden Trigger auf den Code, wird von der vorhandenen Tabelle eine Kopie in eine weitere unter diesem Spreadsheet vorhandene Tabelle geschrieben. Durch mehrere "-" wird der Tagesunterschied in der "Backup-Tabelle" gespeichert. Die Haupttabelle in die der Rasperry Pi die Ergebnisse speichert, wird im Anschluss an die Kopie geleert, sodass neue Einträge vom kommenden Tag erfolgen.