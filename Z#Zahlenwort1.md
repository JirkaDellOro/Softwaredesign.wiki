b) Entwerfen Sie eine Methode „Zahlenwort(...)“ welche einen Integer-Wert entgegen nimmt, und das entsprechend ausgeschriebene Wort zurückliefert. Es genügt, wenn die Methode für einstellige Ganzzahlen von 0 bis 9 funktioniert, alles andere liefert ein Fragezeichen („?“). Zur Verdeutlichung: der Code links liefert mit Hilfe der Methode die Ausgabe rechts.

a) Entwickeln Sie die Zahlenwort-Methode weiter, indem Sie zu Beginn der Methode die möglichen Worte in ein Array schreiben. Nutzen Sie dann den übergebenen Parameter direkt als Index für dieses Array, um das richtige Wort für die Rückgabe zu ermitteln. Natürlich muss zuvor der Parameter geprüft werden.


a) Refaktorieren Sie Ihr Zahlenwort Programm aus der Aufgabe 7a. Entwerfen Sie dazu eine ZahlenSatz-Klasse. Einem Objekt dieser Klasse wird eine mehrstellige Ganzzahl (z.B. 845) bei der Erzeugung übergeben. Dabei wandelt es die Zahl zunächst in einen String (im Beispiel „845“) und speichert diesen als eigene Eigenschaft. Es stellt außerdem die folgenden über Objektmethoden zur Verfügung:
Über eine getAnzahl() Methode kann die Anzahl der Zahlen im Zahlenwort abgerufen werden. (für 845 z.B. 3)
Über eine getArray() Methode kann das Zahlenwort als Array abgerufen werden, welcher jede Zahl als Wort (String) enthält. (für 845 z.B. [„acht“, „vier“, „fünf“])
Über eine getString() Methode kann das Zahlwort als zusammenhängendes Wort ausgegeben werden. (für 845 z.B. „acht vier fünf“)
Verwenden Sie zum Umwandeln einzelner Zahlen in die Zahlenworte Ihre Methode aus 7a, die dazu in die Klasse Zahlensatz integriert werden soll. Erstellen Sie im Hauptprogramm ein Zahlensatz-Objekt mit Ihrer Matrikelnummer und stellen Sie die Rückgabewerte der drei get-Methoden dar.
