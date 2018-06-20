### Abschlussaufgabe  
Entwickeln Sie ein Text-Adventure (https://de.wikipedia.org/wiki/Adventure#Text-Adventures)

Die Spielerin soll durch Räume und Plätze navigieren können, hierzu stehen ihr Befehle wie beispielsweise `north (n), east (e), west (w), south (s)` zur Verfügung, die sie über die Konsole eingibt (in Klammern sind Vorschläge für Kürzel angegeben). Nach jeder Navigation wird eine kurze Beschreibung des Raumes und eine Liste der darin befindlichen aufnehmbaren Gegenstände angezeigt. Durch Eingabe von z.B. `look (l)` wird diese Ausgabe wiederholt. `take (t) <item>` fügt den als <item> angegebenen Gegenstand dem Inventar der Spielerin an und entfernt ihn aus dem Raum. Mit `inventory (t)` wird die Liste der aufgenommenen Gegenstände angezeigt. Per `drop (d) <item>` wird ein mit <item> angegebener Gegenstand umgekehrt aus dem Inventar entfernt und in den Raum gelegt.

Die Abbildung zeigt ein solches Fenster nach der Eingabe von „look“ in einem beispielhaften Raum. 
```
You are in a barely lit cavern. You See
a club
a torch
a potion
What would you like to do?: commands
commands(c), look(l), inventory(i), take(t) item, drop(d) item, quit(q)]
What would you like to do?: : invento
```
Die Spielerin ist gerade dabei das Wort „inventory“ einzugeben. Oben erscheint immer die Information zur letzten Aktion und ggf. die Liste der Gegenstände. Als Hilfestellung werden dem Nutzer nach Eingabe von `command(c)` eine Liste der Interaktionsmöglichkeiten dargestellt. Die Eingabe von `quit(q)` beendet das Programm. 

Adventures leben von der Interaktion mit Charakteren in der Spielwelt. Integrieren Sie also Nicht-Spieler-Charaktere wie Monster oder virtuelle andere Abenteurer usw., die sich in ihrem Verhalten unterscheiden. Das Minimal-Verhalten ist die  Generierung einer Selbstbeschreibung für `look` und die Reaktion auf Angriffe durch die Spielerin mit beispielsweise `attack(a) <character>`. Intelligentere Charaktere haben ein eigenes Inventory, verfügen über Gegenstände und auch Informationen, die sie mit der Spielerin austauschen können und können eigenständig zwischen den Räumen und Plätzen navigieren. Hier ist Ihre Kreativität gefragt, sie können die Charaktere nach belieben ausbauen.  

### Konzeption 


Verteilen Sie Objekte dieser Subklassen in den Räumen, damit der Spieler mit diesen interagieren kann. Die Interaktion ist ebenso reduziert auf die Anzeige der Selbstbeschreibung des Charakters beim Kommando „look“ und die Anzeige der Reaktion beim Kommando „hit“. 

### Konzeption  
Untersuchen Sie den nebenstehenden Code der Superklasse. Konzipieren Sie dann Ihre Subklassen und deren abweichendes Verhalten. Zeichnen Sie ein entsprechendes Klassendiagramm. 10.0.2 Produktion Integrieren Sie zunächst die nebenstehende Klasse „Character“. Zur Nutzung der Klasse (und der Subklassen) muss lediglich das Interface „Location“ um die Eigenschaft „character“ vom Typ „Character“ erweitert werden. Zur Platzierung eines Charakters wird dann einfach dieser Eigenschaft bei der Definition des Raumes eine neue Instanz einer Subklasse zugewiesen. Soll sich kein Charakter im Raum befinden, wird der Wert „null“ zugewiesen. null ist ein reserviertes Wort und ein gültiger Wert für Objektreferenzen. Er gibt an, dass kein Objekt referenziert wird. Erweitern Sie dann den look-case in Ihrem Hauptprogramm gemäß nebenstehender Vorlage, so dass die Selbstbeschreibung des Charakters in die Szenenbeschreibung integriert wird. Definieren Sie dann analog einen hit-case, mit welchem die Reaktion des Charakters provoziert und seine Antwort ausgegeben wird. Implementieren Sie dann Ihre Subklassen und deren Instanzen! export class Character { name: string; health: number; strength: number;


### Konzeption  
Untersuchen Sie die splice-Methode der Arrays, sie wird hilfreich sein. Definieren Sie die zu verwendenden Gegenstände und die für den Raum und das Inventar erforderlichen Arrays um die Gegenstände aufzunehmen. Konzipieren Sie dann zunächst die Ausgaben, so dass die Befehle „look“ und „inventory“ schon funktionieren könnten. Halten Sie dann fest was getan werden muss, um einen Gegenstand vom Raum-Array in das Inventar-Array und zurück zu bringen. Damit wären dann auch die Befehle „take“ und „drop“ schon abgearbeitet. Halten Sie nun fest, mit welchen Strukturen Sie es bewerkstelligen können, dass immer wieder ein prompt-Fenster mit unterschiedlichen Ausgaben erscheint, und die Eingaben des Nutzers zu den verschiedenen Aktionen und Ausgaben führen. 5.0.2 Produktion Setzen Sie den Code syntaktisch korrekt Schritt für Schritt um. Da keine grafische Ausgabe erforderlich ist, soll Setup.js bei dieser Aufgabe nicht eingebunden werden. Zur Trennung der Zeilen im Popup nutzen Sie das Sonderzeichen für eine neue Zeile: „\n“. Beachten Sie, dass die Gegenstände in Listen zeilenweise untereinander dargestellt werden sollen. Versuchen Sie auch Grenzfälle sinnvoll darzustellen. Wenn beispielsweise der Nutzer versucht, aus dem leeren Inventar einen Gegenstand fallen zu lassen, sollte nicht „undefined“ oder ein unvollständiger Satz angezeigt werden, sondern z.B. nebenstehendes. Tipp: ermöglichen Sie auch die Eingabe der Buchstaben l,i,d,t und q als Abkürzungen der Befehle um das Testen zu vereinfachen.



8.0 Das große Abenteuer...! Assoziative Arrays und Interfaces eröffnen die Möglichkeit, komplexe Informationen sicher und gut zu strukturieren. Damit können Sie ihr einfaches Text-Adventure leicht auf mehrere Orte erweitern. Der nebenstehende Code zeigt bereits die hierfür erforderlichen Strukturen. Es sind dabei aber bislang nur zwei Orte „Hall“ und „Kitchen“ definiert. Untersuchen Sie zunächst intensiv diesen Code und durchdringen Sie ihn. Er ist so angelegt, dass er zusammen mit einem Hauptprogramm in einem Namespace (hier „AdventureBig“), aber in einer eigenen Datei verortet ist. Um die Strukturen dateiübergreifend im Hauptprogramm verfügbar zu machen, sind sie mit dem Schlüsselwort „export“ markiert. Das Hauptprogramm kann dann beispielsweise mit folgender Zeile beginnen: var currentLocation: Location = locations["Hall"];

8.0.1 Konzeption Planen Sie die Veränderungen an Ihrem Textadventure die erforderlich sind, um mit diesen Strukturen die Navigation durch mehrere Orte zu ermöglichen. Dem Nutzer sollen hierfür zusätzlich die Kommandos „north, east, west, south“ zur Verfügung stehen, mit denen er die angegebenen Verbindungen nutzen kann. An einem Ort abgelegte Gegenstände verbleiben dort und können auch nur dort wieder aufgenommen werden. Je nachdem wie geschickt Aufgabe 5.0 gelöst wurde, sind nur wenige Zeilen zu ändern und zu ergänzen oder es ist ein umfangreiches Redesign zu bewerkstelligen. Konzipieren Sie zudem die Erweiterung Ihres Codes und der Interfaces derart, dass jeder Ort die Anzahl der Besuche speichert und diese beim Betreten durch den Nutzer in der Konsole ausgegeben wird. Sofern Sie bislang Zeilenumbrüche in den Spieldaten untergebracht haben, konzipieren Sie zudem deren Eliminierung dort und die Behandlung derselben im darstellenden Code. 8.0.2 Implementation Kopieren Sie den nebenstehenden und ihren alten Code in einen neuen Ordner in zwei getrennte Dateien. Achten Sie auf die Reihenfolge der Einbindung in der HTML-Datei. Beginnen Sie dann mit der Umsetzung des Konzeptes. Wenn die zwei Orte voll begehbar und funktional sind, verändern Sie diese entsprechend der Geschichte, die Sie erzählen möchten, und ergänzen Sie wenigstens drei weitere Orte. Dabei darf es nicht mehr notwendig sein, dass Hauptprogramm zu verändern.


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