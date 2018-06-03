> - Zeichnet ein Klassendiagramm folgender Sachverhalte (_kennt_ = "Was weiß es"):
>   - Eine `Person` _hat_ einen Namen und ein Alter
>   - Ein `Teilnehmer` _ist_ eine Person
>     - Zusätzlich _hat_ jeder Teilnehmer eine Matrikelnummer
>     - Jeder Teilnehmer _kennt_ die Kurse, die er besucht
>   - Ein `Dozent` _ist_ eine Person
>     - Zusätzlich _hat_ jeder Dozent eine Raum-Angabe seines Büros und 
>       eine Sprechstunde (Wochentag und Uhrzeit)
>     - Jeder Dozent _kennt_ die Kurse, die er hält
>   - Ein `Kurs` _hat_ einen Titel, einen Wochentag und und eine Uhrzeit und eine Raum-Angabe
>     - jeder Kurs _kennt_ den Dozenten, der den Kurs hält
>     - jeder Kurs _kennt_ die Teilnehmer, die am Kurs teilnehmen
> 
> - Implementiert das Klassendiagramm in C#
>   - Es gibt mehrere Möglichkeiten, die _kennt_ Beziehungen zu implementieren. Welche
>     sind geeignet?
>
> - Erweitert das Klassendiagramm um folgende Sachverhalte
>   - Jeder Kurs _kann_ einen Infotext (was, wer, wann, wo) ausgeben
>   - Jeder Dozent _kann_ eine Liste der von ihm gehaltenen Kurse ausgeben 
>   - Jeder Dozent _kann_ eine Gesamtliste der aktuell bei ihm eingeschriebenen _Teilnehmer_ generieren