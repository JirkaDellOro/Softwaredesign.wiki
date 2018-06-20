### Abschlussaufgabe  
Entwickeln Sie ein Text-Adventure (https://de.wikipedia.org/wiki/Adventure#Text-Adventures)

Die Spielerin soll ihren Avatar zwischen Räumen und Plätze navigieren können, hierzu stehen ihr Befehle wie beispielsweise `north(n), east(e), west(w), south(s)` zur Verfügung, die sie über die Konsole eingibt (in Klammern sind Vorschläge für Kürzel angegeben). Sofern in der angegebenen Richtung eine Verbindung zu einem anderen Raum existiert, wechselt der Avatar in jenen. Nach jeder Navigation wird eine kurze Beschreibung des aktuell umgebenden Raumes und eine Liste der darin befindlichen aufnehmbaren Gegenstände angezeigt. Durch Eingabe von z.B. `look (l)` wird diese Ausgabe wiederholt. `take(t) <item>` fügt den als <item> angegebenen Gegenstand dem Inventar der Spielerin an und entfernt ihn aus dem Raum. Mit `inventory(t)` wird die Liste der aufgenommenen Gegenstände angezeigt. Per `drop(d) <item>` wird ein mit <item> angegebener Gegenstand umgekehrt aus dem Inventar entfernt und in den Raum gelegt. An einem Ort abgelegte Gegenstände verbleiben dort und können auch nur dort wieder aufgenommen werden. 

Die Abbildung zeigt ein solches Fenster nach der Eingabe von `look` in einem beispielhaften Raum. 
```
You are in a barely lit cavern. You See
a club
a torch
a potion
What would you like to do?: commands
commands(c), look(l), inventory(i), take(t) item, drop(d) item, quit(q)]
What would you like to do?: : invento
```
Die Spielerin ist gerade dabei das Wort `inventory` einzugeben. Oben erscheint immer die Information zur letzten Aktion und ggf. die Liste der Gegenstände. Als Hilfestellung werden dem Nutzer nach Eingabe von `command(c)` eine Liste der Interaktionsmöglichkeiten dargestellt. Die Eingabe von `quit(q)` beendet das Programm. 

Adventures leben von der Interaktion mit Charakteren in der Spielwelt. Integrieren Sie also Nicht-Spieler-Charaktere wie Monster oder virtuelle andere Abenteurer usw., die sich in ihrem Verhalten unterscheiden. Das Minimal-Verhalten ist die  Generierung einer Selbstbeschreibung für `look` und die Reaktion auf Angriffe durch die Spielerin mit beispielsweise `attack(a) <character>`. Intelligentere Charaktere haben ein eigenes Inventory, verfügen über Gegenstände und auch Informationen, die sie mit der Spielerin austauschen können und können eigenständig zwischen den Räumen und Plätzen navigieren. Hier ist Ihre Kreativität gefragt, sie können die Charaktere nach Belieben ausbauen. Entscheiden Sie auch selbst, wie sich die Charaktere im Spiel darstellen und entwerfen Sie zusätzliche Interaktionsmöglichkeiten.

### Konzeption  
1. Entwerfen Sie zunächst eine Karte von einem Adventure mit wenigen (etwa 5) Räumen, Plätzen, Gegenständen und Charakteren, um sich einen Überblick über die Anforderungen zu verschaffen.

1. Entwerfen Sie vollständige und syntaktisch korrekte Klassendiagramme für die unterschiedlichen Entitäten im Spiel. Identifizieren Sie sinnvolle Klassenhierarchien und planen Sie diese.  

1. Entwerfen Sie umfangreiche und syntaktisch korrekte Aktivitätsdiagramme für die wichtigsten zu verwendenden Algorithmen.  

Hinweise: Achten Sie darauf, dass Sie Daten und Algorithmen trennen. Das bedeutet, dass es möglich sein muss, weitere Räume und Plätze, Gegenstände und Charaktere ins Spiel zu integrieren, wobei lediglich die Erzeugung und Platzierung im Programm angegeben werden muss und keine weiteren Änderungen der Programmlogik erforderlich sind. Zur Implementation eines neuen, komplexen Charakterstyps darf nur die Notwendigkeit der Erweiterung einer Subklasse bestehen. Achten Sie auch darauf, dass das Programm sinnvoll auf mehrere Code-Dokumente verteilt werden soll. 


### Konzeption  
Untersuchen Sie den nebenstehenden Code der Superklasse. Konzipieren Sie dann Ihre Subklassen und deren abweichendes Verhalten. Zeichnen Sie ein entsprechendes Klassendiagramm. 10.0.2 Produktion Integrieren Sie zunächst die nebenstehende Klasse „Character“. Zur Nutzung der Klasse (und der Subklassen) muss lediglich das Interface „Location“ um die Eigenschaft „character“ vom Typ „Character“ erweitert werden. Zur Platzierung eines Charakters wird dann einfach dieser Eigenschaft bei der Definition des Raumes eine neue Instanz einer Subklasse zugewiesen. Soll sich kein Charakter im Raum befinden, wird der Wert „null“ zugewiesen. null ist ein reserviertes Wort und ein gültiger Wert für Objektreferenzen. Er gibt an, dass kein Objekt referenziert wird. Erweitern Sie dann den look-case in Ihrem Hauptprogramm gemäß nebenstehender Vorlage, so dass die Selbstbeschreibung des Charakters in die Szenenbeschreibung integriert wird. Definieren Sie dann analog einen hit-case, mit welchem die Reaktion des Charakters provoziert und seine Antwort ausgegeben wird. Implementieren Sie dann Ihre Subklassen und deren Instanzen! export class Character { name: string; health: number; strength: number;

###  Produktion  
Setzen Sie das Programm syntaktisch korrekt Schritt für Schritt in C#-Code um.

### Erweiterung
Erweitern Sie ihre Konzeption um weitere Entitäten und versuchen Sie, eine Geschichte zu erzählen. Integrieren Sie dies dann ihn ihre Programmierung und prüfen Sie dadurch, ob sie richtig geplant haben und die Erweiterungen einfach zu implementieren sind. Refaktorieren Sie, sofern erforderlich. Gegebenenfalls können Sie auch die Logik erweitern, um beispielsweise Rätselmechaniken zu implementieren, wie das Öffnen von Schlössern mit den richtigen Schlüsseln.
