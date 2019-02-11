Nachdem das Vorgehen während des Hackathons näher erläutert wurde, wird näher auf den Zusammenhang des Projekts zu der Vorlesung Internet of Things (IoT) eingegangen. Gleich zu Anfang des Kurses wurde erwähnt, dass IoT die Vernetzung von Dingen untereinander bedeutet. Im Falle des Course Evaluation Systems werden dabei die Dash-Buttons mit dem Raspberry Pi vernetzt. Dieser wiederum stellt eine Verbindung über die IFTTT-Plattform mit der Software Google Spreadsheet her. Somit werden letztendlich die Buttons über mehrere Stationen mit der Google Tabelle vernetzt. Auf diese Art und Weise erfolgt auch die Einbettung der Smart Objects, also der Dash-Buttons, in der realen Welt.
Des Weiteren wird von Netzwerken auf kleinem Raum gesprochen. Dazu wurde während des Projekts ein Router genutzt, der lediglich durch den Raspberry Pi und die Dash-Buttons genutzt wurde. So konnten Störfaktoren gut ausgeschlossen werden. Unser Projekt ist damit auch ein gutes Beispiel für die Netzwerkkonvergenz, bei der unterschiedliche Netzwerkprotokolle- und typen integriert werden, wobei in unserem Fall kein Gateway benötigt wird. Auch Anwendungskonvergenz ist gegeben durch die Integration unterschiedlicher Anwendungen und Geräte. Die grundsätzliche Herausforderung und das Prinzip unserer Anwendung ist es, die Grenze zwischen realer Welt (“Wie hat mir, als menschliches Individuum, die Lehreinheit gefallen”) und dem Internet zu schließen. Daraus folgend handelt es sich um ein System mit Integration der Nutzer und nicht nur ein M2M-System. Feedback bei der Interaktion mit dem System erhalten Nutzer durch die Status-Bekanntgabe der Dash Buttons durch unterschiedlich-farbige LED´s und der Dozent durch das Einsehen der Evaluationsergebnisse. 

Des Weiteren wurde in der Vorlesung näher auf die Bestandteile der IoT Vision eingegangen. Diese besteht aus den Daten, der Vernetzung und den Prozessen. Das Course Evaluation System erzeugt durch die Bewertungen der Studenten Daten, die wiederum automatisch und in Echtzeit von dem Google Spreadsheet und IFTTT verarbeitet werden. Die Ergebnisse stehen dem Professor daher sofort nach dem Tastendruck durch den jeweiligen Studenten zur Verfügung. Wie schon zuvor gesagt wurden die Geräte untereinander vernetzt und durch das Anbringen an den Tischen, Wänden und der Ausgangstür in den Alltag der Studenten eingebunden. Auf diese Art und Weise wird die Verbindung der realen Welt mit dem Internet erreicht und Medienbrüche reduziert. Zu guter Letzt wurde der Prozess der Lehrevaluation automatisiert. So sind die vernetzten Objekte wie zum Beispiel die Dash Buttons stark in diesem neuen, stark vereinfachten und automatisierten Prozess eingebunden. 
Während die Anwendung läuft, erfolgt die Kommunikation der Geräte untereinander über WLAN. Nur zur Einrichtung der Buttons wird Bluetooth benötigt. Die eindeutige Identifikation der Dash-Buttons im Netzwerk wird über die MAC-Adresse realisiert. Wie schon im vorherigen Kapitel erwähnt, führt dies natürlich dazu, dass am Router ein Single Point of Failure entsteht. Falls dieser ausfallen sollte, fällt auch das gesamte Course Evaluation System aus.
Bei der Nutzung des drahtlosen Kommunikation über WLAN kam es auch zu Problemen, wie zum Beispiel die Verringerung der Signalstärke. Dies ist sowohl auf die Entfernung der Geräte vom Router zurückzuführen, als auch auf Störfaktoren wie dicke Wände innerhalb des HHZ. Dieses Problem wurde gelöst, indem der Router für die Projektpräsentation innerhalb des Vorlesungsraums aufgebaut wurde. 

Es gibt mehrere Entwurfsprinzipien die bei IoT-Anwendungen eine Rolle spielen. Diese werden in der nachfolgenden Tabelle in Bezug auf das Course Evaluation System betrachtet.

![Tabelle Designprinzipien](https://user-images.githubusercontent.com/44967852/52562964-6b80ed80-2e00-11e9-8708-a4ca53ea41df.png)

### Ökonomisches Prinzip nach E. Fleisch

_Reduktion der Medienbrüche_

Wie schon zuvor erwähnt erfolgt die Reduktion der Medienbrüche über die Einbettung der Dash-Buttons in die reale Welt. Diese Daten werden automatisch in das Google Spreadsheet geschrieben. Es kommt also nicht mehr zu einem Wechsel des Mediums, wie er zum Beispiel bei der Übertragung von Befragungsergebnissen auf Papier in eine Excel-Tabelle vorhanden wäre. Durch den zusätzlichen Service der Datenarchivierung werden Medienbrüche komplett aus dem Prozess entfernt.

_High Resolution Sensing_

In der Vorlesung wurde bereits darauf eingegangen, dass einzelne Sensorereignisse durch die automatisierte Erfassung dieser Sensordaten günstiger erfasst werden können. Deshalb können die Zustände öfter erfasst werden, was allgemein als _Rebound Effekt_ bezeichnet wird. Diesen Effekt kann man auch innerhalb des Course Evaluation Systems erkennen. Durch das Anbringen der Sensoren und deren automatisierte Datenverarbeitung ist es möglich die Meinungen nach jeder Vorlesung mit geringen Kosten abzufragen. Dies steht ganz im Gegensatz zu Umfragen die lediglich einmal pro Semester mit hohem Aufwand durchgeführt werden. Bei den Vorlesungsbewertungen schließen sich somit die Lücken der Informationserfassung und es wird ein wesentlich genaueres Stimmungsbild abgezeichent, als bei halbjährlichen Umfragen.

_IoT Value Driver_
* Machine to Machine Communication(M2M)
Durch Machine to Machine Kommunikation können Geräte automatisch Informationen austauschen, ohne menschlichen Eingriff. Innerhalb dieses Projekts geschieht dies auf mehreren Wegen. Zu Beginn handelt es sich um eine indirekte Kommunikation, da die Dash-Buttons nicht aktiv den Kontakt zu dem Raspberry Pi suchen. Dieser allerdings fängt deren Signal ab. Danach wird das Signal und die dazugehörige MAC-Adresse genutzt um eine direkte Kommunikation mit dem Google Spreadsheet über den Webhooks-Dienst von IFTTT zu starten. In diesem Spreadsheet werden die Daten automatisch gespeichert und nach jedem Tag automatisch archiviert

* Integration mit Nutzern
Die Smart Objects, also die Dash-Buttons, werden genutzt um das Feedback der Studenten automatisch zu verarbeiten. Dieses Feedback wiederum wirkt sich direkt auf die Vorlesungsqualität aus, wenn der Professor kritikfähig ist. 

_Innovation durch IoT_

Im aktuellen Fall wird IoT genutzt um das Feedback der Studenten über einen innovativen Weg zu erfassen. Bei einem großflächigen Einsatz dieser Technologien wären Hochschulen in der Lage lückenlose Bewertungen für jede Vorlesung zu generieren. Dies wiederum kann zu einer Verbesserung der Lehrqualität führen. Es wäre denkbar diese Services noch auszubauen, sodass die Lehrkräfte eine automatische Nachricht mit dem Ergebnis nach jeder Vorlesung auf eine App bekommen.

_Das Course Evaluation System als hybrides Produkt_

IoT-System sind in der Regel hybride Konstrukte, die sowohl aus Elementen der realen (physischen) Welt und der digitalen Welt bestehen. Fleisch et al. abstrahieren die Wertschöpfung dieser Produkte in einem Schichtenmodell. Dieses wird in der nachfolgenden Abbildung dargestellt. 
![](https://github.com/Seyit24/Course-Evaluation-System/blob/master/fleisch.JPG)

Im Folgenden wird das Modell auf unser Produkt angewandt

Schicht 1: 
Das physische Produkt aus der realen Welt. In unserem Fall sind das die Dash Buttons. Als physische Entität sind diese immer an einen festgelegten Standort (z.B. einen Raum) gebunden. 

Schicht 2: 
Stellt die Sensorik und den Aktor (Aktuator) dar. Die physische Entität (die Dash Buttons) werden erweitert um einen Mikrocomputer (Raspberry Pi) oder ähnliche antriebstechnische Baueinheiten, die Sensor-Signale erfassen können. In unserem Fall erfasst der Raspberry Pi wenn die einzelnen Dash Buttons gedrückt werden. 

Schicht 3: 
In dieser Schicht wird die Verbindung mit dem Internet hergestellt. Die Elemente der darunterliegenden Schichten werden nun über und durch das Internet zugreifbar gemacht. 

Schicht 4: Die Analytics-Schicht: Die Verbindung mit dem Internet hat keinen Selbstzweck. Erst durch die Analyse bzw. Verarbeitung der gesendeten Daten wird ein Mehrwert generiert. Die Analyseschicht findet in unserem Projekt hauptsächlich im Google Spreadsheet statt, in dem die Evaluationsergebnisse gespeichert werden. 

Schicht 5:
Dies ist die finale Schicht. Hier wird ein digitaler Dienst basierend auf den darunterliegenden Schichten erstellt. In unserem Fall ist der Dienst die Berechnung des Evaluationsergebnisses und die Archivierung vergangener Lehreinheiten. Die Darstellung bzw. Interaktion durch den Nutzer findet dabei über eine komfortable Benutzungsschnittstelle statt: das Google Spreadsheet. Auf den Dienst kann man überall, unabhängig vom Standort, nur durch Authentifizierung mit dem Google-Konto, zugreifen. 

Jede Schicht, für sich allein betrachtet, generiert keinen Mehrwert. Nur durch Kombination (und häufig Bidirektionalität) entsteht ein Mehrwert. Fleisch et al. reduzieren die Logik von IoT-Geschäftsmodellen auf eine einfache Formel: Der Wert einer IoT-Lösung auf Herstellungsseite begründet sich auf der Kombination eines klassischen Produkts, das noch nicht mit dem Internet verbunden war, wird nun angereichert durch Die Schichten 2 und 4 des Modells. Der Kunde erfährt den Mehrwert auf der Schicht 5 durch die Kombination aus dem physischem Produkt und dem nun damit verbundenen zusätzlichen Dienst. 

vgl.: Fleisch, Weinberger, Wortmann (2014) Business Models and the Internet of Things, Bosch IoT Lab White Paper 