Einleitung:

Im Rahmen unseres Projektes im Modul IoT (Internet of Things) an der Hochschule in Reutlingen, haben wir uns in der Projektgruppe dem Thema Course-Evaluation-System gewidmet. Das Ergebnis soll zum INhalt des Hackatons am Hermann-Hollerlith-Zentrum beitragen und ein Vorschlag zur Evaluierung eines Kurses geben.

Problemstellung:

Evaluierungen von Kursen erfolgt wie bekannt zumeist vierteljährig oder am Ende des Semesters/ der Vorlesung durch einen Block an Fragen, die mit einer Zeitspanne von bis zu einer halben Stunde verbunden sind. Das ist entweder ein Fragebogen der ausgeteilt wird, oder eine Umfrage die per Mail versendet wird. Eine Teilnahmepflicht gibt es zumeist nicht. Die Evaluierung muss ausgewertet werden, dies benötigt auch einige Zeit, da von jedem Teilnehmer verschiedene Antwortmöglichkeiten gegeben werden können (Bsp.: Waren die Inhalte der Vorlesung verständlich? 1 bis 5 Punkte zur Auswahl). Durch die Zeitintensität ist eine Evaluierung selten gemacht. 


Ansatz/Ziel:

Ziel dieses Projektes ist es, mit Hilfe von IoT-Unterstützung eine Evaluierung von Vorlesungen mit möglichst geringem Aufwand für die Studierenden zu ermöglichen. Der Aufwand soll sich in der benötigten Zeit, den benötigten Ressourcen und der Auwerung beschränken. 
Das Ziel dieses Projektes ist die Evaluierung so einfach und schnell wie möglich für alle Kursbeteiligten zu gestalten und dem Dozenten eine Rückmeldung zu geben, wie dieser Kurs bei den Studenten angekommen ist.
Hierfür wurden folgende Mittel verwendet:
- Amazon Dash Buttons
- Rasperry Pi
- Datenbank zum lesen und schreiben von Ergebnissen

Durch die Amazon Dash Buttons ist es möglich, durch Knopfdruck eine Information im Bereich des WLAN-Netzwerkes zu versenden. Diese Buttons werden konfiguriert, sodass ein Ergebnis für den Erfolg des Kurses versendet wird. Die gegebene Info wird in die Datenbank geschrieben und kann zur Evaluierung eines Kurses verwendet werden.


Prozess:
Die Dash-Buttons werden dazu verwendet, um eine Bewertung abzugeben. So sind immer 2 Dash-Buttons für eine Frage notwendig. Der eine Dash-Button liefert als Wert "True" zurück und der andere als Wert "false" (Ein Prozess zur Verwendung und Fremdentzweckung des eigentlichen Sinnes von Dash-Buttons finden Sie hier: [Dash-Button hacken]). 

Die Dash-Buttons können durch einen Rasperry Pi konfiguriert werden. So wird durch einen Rasperry Pi die Verbindung des Dash-Buttons mit dem WLAN verändert, sodass beim Klick nicht die vorhergesehene Funktion erfüllt , sondern der codierte Wert versendet wird (Die Veränderung des Dash-Buttons durch den Rasperry Pi finden Sie hier: [Einsatz Rasperry Pi]).

Sobald gestartet, wird der Wert in eine Google-Tabelle geschrieben. So steht der Eintrag des Datums und der Uhrzeit in einer Spalte, in der nächsten welcher Button, in der nächsten true oder false als wert (1 und 0) und dahinter die Bezeichnung (gut oder schlecht).
<pictures>