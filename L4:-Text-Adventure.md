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



8.0 Das große Abenteuer...! Assoziative Arrays und Interfaces eröffnen die Möglichkeit, komplexe Informationen sicher und gut zu strukturieren. Damit können Sie ihr einfaches Text-Adventure leicht auf mehrere Orte erweitern. Der nebenstehende Code zeigt bereits die hierfür erforderlichen Strukturen. Es sind dabei aber bislang nur zwei Orte „Hall“ und „Kitchen“ definiert. Untersuchen Sie zunächst intensiv diesen Code und durchdringen Sie ihn. Er ist so angelegt, dass er zusammen mit einem Hauptprogramm in einem Namespace (hier „AdventureBig“), aber in einer eigenen Datei verortet ist. Um die Strukturen dateiübergreifend im Hauptprogramm verfügbar zu machen, sind sie mit dem Schlüsselwort „export“ markiert. Das Hauptprogramm kann dann beispielsweise mit folgender Zeile beginnen: var currentLocation: Location = locations["Hall"];

8.0.1 Konzeption Planen Sie die Veränderungen an Ihrem Textadventure die erforderlich sind, um mit diesen Strukturen die Navigation durch mehrere Orte zu ermöglichen. Dem Nutzer sollen hierfür zusätzlich die Kommandos „north, east, west, south“ zur Verfügung stehen, mit denen er die angegebenen Verbindungen nutzen kann. Je nachdem wie geschickt Aufgabe 5.0 gelöst wurde, sind nur wenige Zeilen zu ändern und zu ergänzen oder es ist ein umfangreiches Redesign zu bewerkstelligen. Konzipieren Sie zudem die Erweiterung Ihres Codes und der Interfaces derart, dass jeder Ort die Anzahl der Besuche speichert und diese beim Betreten durch den Nutzer in der Konsole ausgegeben wird. Sofern Sie bislang Zeilenumbrüche in den Spieldaten untergebracht haben, konzipieren Sie zudem deren Eliminierung dort und die Behandlung derselben im darstellenden Code. 8.0.2 Implementation Kopieren Sie den nebenstehenden und ihren alten Code in einen neuen Ordner in zwei getrennte Dateien. Achten Sie auf die Reihenfolge der Einbindung in der HTML-Datei. Beginnen Sie dann mit der Umsetzung des Konzeptes. Wenn die zwei Orte voll begehbar und funktional sind, verändern Sie diese entsprechend der Geschichte, die Sie erzählen möchten, und ergänzen Sie wenigstens drei weitere Orte. Dabei darf es nicht mehr notwendig sein, dass Hauptprogramm zu verändern.


10.0 Das charaktervolle Abenteuer 
Adventures leben von der Interaktion mit Charakteren in der Spielwelt. Leiten Sie von der nebenstehenden Klasse „Character“ Subklassen ab, welche ganz verschiedene Arten von Charakteren beschreiben (z.B. Tiere, Monster, Menschen etc.), die sich in ihrem Verhalten unterscheiden. Dieses Verhalten ist hier reduziert auf die Reaktion auf einen Angriff durch den Spieler und die dabei und bei der Selbstbeschreibung zu generierende Zeichenkette für die Ausgabe. Verteilen Sie Objekte dieser Subklassen in den Räumen, damit der Spieler mit diesen interagieren kann. Die Interaktion ist ebenso reduziert auf die Anzeige der Selbstbeschreibung des Charakters beim Kommando „look“ und die Anzeige der Reaktion beim Kommando „hit“. 10.0.1 Konzeption Untersuchen Sie den nebenstehenden Code der Superklasse. Konzipieren Sie dann Ihre Subklassen und deren abweichendes Verhalten. Zeichnen Sie ein entsprechendes Klassendiagramm. 10.0.2 Produktion Integrieren Sie zunächst die nebenstehende Klasse „Character“. Zur Nutzung der Klasse (und der Subklassen) muss lediglich das Interface „Location“ um die Eigenschaft „character“ vom Typ „Character“ erweitert werden. Zur Platzierung eines Charakters wird dann einfach dieser Eigenschaft bei der Definition des Raumes eine neue Instanz einer Subklasse zugewiesen. Soll sich kein Charakter im Raum befinden, wird der Wert „null“ zugewiesen. null ist ein reserviertes Wort und ein gültiger Wert für Objektreferenzen. Er gibt an, dass kein Objekt referenziert wird. Erweitern Sie dann den look-case in Ihrem Hauptprogramm gemäß nebenstehender Vorlage, so dass die Selbstbeschreibung des Charakters in die Szenenbeschreibung integriert wird. Definieren Sie dann analog einen hit-case, mit welchem die Reaktion des Charakters provoziert und seine Antwort ausgegeben wird. Implementieren Sie dann Ihre Subklassen und deren Instanzen! export class Character { name: string; health: number; strength: number;

constructor(_name: string, _strength: number) {
    this.name = _name;
    this.health = 100;
    this.strength = _strength;
}

getDescription(): string {
    return this.name + 
	", a default-character, shouldn't be here...";
}

reactToHit(_damage: number): string {
    this.health -= _damage;
    if (this.isAlive())
        return this.name + 
" yells: \"Please don't hit me, my health dropped to " + this.health + "\"";
    else
        return "Aaargh!";
}

isAlive(): boolean {
    return this.health > 0;
}
}

Erweiterung des Kommandos „look“ im Hauptprogramm: if (currentLocation.character != null) { if (currentLocation.character.isAlive()) output += "You notice somebody: " + currentLocation.character.getDescription() + "\n"; else output += "There is a dead body on the ground...\n"; }