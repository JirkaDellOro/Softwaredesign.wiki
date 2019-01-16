### Abschlussaufgabe  
Entwickeln Sie eine Software zur Generierung von Stundenplänen an der Fakultät Digitale Medien.  

In einer zu ladenden Datei befinden sich Informationen zu den Anzahlen der Studis jedes Semesters jedes der drei Bachelor-Studiengänge (Kohorte), und deren zu besuchenden Pflichtkurse für das Semester. Weiterhin Informationen zu Dozentis, welche Kurse sie anbieten und zu welchen Zeiten sie verfügbar oder verhindert sind, zu der Gesamtheit aller angebotenen Kurse, jeweils eine kurze Beschreibung dazu und welche Ausstattung zur Durchführung erforderlich ist, sowie Informationen zu den Räumen, deren Kapazität und Ausstattung.

Bei Programmstart werden die Informationen geladen und auf dieser Basis Objekte verschiedener Klassen erstellt, sowie deren Laufzeitbeziehungen untereinander aufgebaut. Dann wird ein Gesamtstundenplan generiert und für jeden Kurs berechnet, wann er wo stattfinden soll. Dauert die Berechnung länger als eine bestimmte vorgegebene Zeit, soll sie mit einem Nutzerhinweis abgebrochen werden.

Ist die Berechnung erfolgreich, kann der Nutzer sich einen Stundenplan für eine Kohorte, ein Dozenti oder einen Raum ausgeben lassen. Auch ist es möglich, eine Liste aller Kurse mit ihren Zeit- und Raumzuordnungen zu erhalten.  

Selbstverständlich sollten Sie die Ausgangsdaten zu wählen, dass ein Stundenplan schließlich erstellt werden kann. Werden alle Kurse nur von einem Dozenti gehalten, ist das sicher nicht möglich. Bilden Sie also ungefähr die realen Daten an unserer Fakultät ab und schätzen Sie die Studizahlen.

### Konzeption  
1. Entwerfen Sie zunächst eine Karte von einem Adventure mit wenigen (etwa 5) Räumen, Plätzen, Gegenständen und Charakteren, um sich einen Überblick über die Anforderungen zu verschaffen.

1. Entwerfen Sie vollständige und syntaktisch korrekte Klassendiagramme für die unterschiedlichen Entitäten im Spiel. Identifizieren Sie sinnvolle Klassenhierarchien und planen Sie diese.  

1. Entwerfen Sie umfangreiche und syntaktisch korrekte Aktivitätsdiagramme für die wichtigsten zu verwendenden Algorithmen.  

Hinweise: Achten Sie darauf, dass Sie Daten und Algorithmen trennen. Das bedeutet, dass es möglich sein muss, weitere Räume und Plätze, Gegenstände und Charaktere ins Spiel zu integrieren, wobei lediglich die Erzeugung und Platzierung im Programm angegeben werden muss und keine weiteren Änderungen der Programmlogik erforderlich sind. Zur Implementation eines neuen, komplexen Charakterstyps darf nur die Notwendigkeit der Erweiterung einer Subklasse bestehen. Achten Sie auch darauf, dass das Programm sinnvoll auf mehrere Code-Dokumente verteilt werden soll. 

###  Produktion  
Setzen Sie das Programm syntaktisch korrekt Schritt für Schritt in C#-Code um. Beachten Sie dabei die im Rahmen dieser Veranstaltung vermittelten Inhalte und unsere [Code-Konventionen](https://github.com/JirkaDellOro/Softwaredesign/blob/master/L04_CleanCode/readme.md#konventionen-von-prof-m%C3%BCller), sowie die von [Microsoft](https://docs.microsoft.com/de-de/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

### Erweiterung
Erweitern Sie ihre Konzeption um weitere Entitäten und versuchen Sie, eine Geschichte zu erzählen. Integrieren Sie dies dann ihn ihre Programmierung und prüfen Sie dadurch, ob sie richtig geplant haben und die Erweiterungen einfach zu implementieren sind. Refaktorieren Sie, sofern erforderlich. Gegebenenfalls können Sie auch die Logik erweitern, um beispielsweise Rätselmechaniken zu implementieren, wie das Öffnen von Schlössern mit den richtigen Schlüsseln.


Bei Wahlpflichtkursen noch besuchbar wären
Schließlich kann auch für eine Kohorte noch ausgegeben werden, welche Wahlpflichtmodule noch besuchbar wären.
