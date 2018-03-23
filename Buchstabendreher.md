 6.2  Buchstabendreher
Gegeben sind folgende Codezeilen zu Beginn eines Programms:
var input:string = prompt("Bitte einen kleinen Satz eingeben");
var letters: string = reverseLetters(input);
var words: string = reverseWords(input);
var sentence: string = reverseSentence(input);
alert(words + "\n" + sentence + "\n" + letters);

Implementieren Sie die Funktionen reverseLetters(...),  reverseWords(...) und reverseSentence(...), welche alle einen String entgegen nehmen. reverseLetters(...) gibt einen String mit der umgekehrten Zeichenfolge zurück. reverseWords(...) gibt einen String mit der umgekehrten Wortfolge zurück, innerhalb der Worte sind die Buchstaben aber in der ursprünglichen Reihenfolge. reverseSentence(...) gibt einen String mit der ursprünglichen Wortfolgen zurück, innerhalb der Worte sind die Zeichen aber umgekehrt gereiht. Nutzen Sie innerhalb dieser Funktion sinnvoll eine der zuvor definierten Funktionen.
 6.2.1  Konzeption
Setzen Sie sich zunächst mit der Funktion „prompt(...)“ auseinander und ergründen Sie deren Aufgabe. Finden Sie dann heraus, was der Datentyp String alles kann und wie sie dies für die Lösung der Aufgabe nutzen können.
 6.2.2  Produktion
Kopieren Sie die obigen Zeilen in Ihr neues Programm und implementieren Sie dann die Funktion syntaktisch korrekt. 