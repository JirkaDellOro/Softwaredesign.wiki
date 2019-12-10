Implementiere das Iterator-Pattern im Baum, so dass mit einer foreach(in)-Schleife über alle Knoten ab einem dabei gegebenen Startknoten im Baum iteriert werden kann. Folgender Code soll also ein sinnvolles Ergebnis liefern und dabei den Inhalt des gegebenen Knotens `root` und all seiner Nachkommen ausgeben:

```c#
foreach (TreeNode node in root)
  Console.WriteLine(node.ToString());
```