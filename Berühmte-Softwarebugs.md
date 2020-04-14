Integrieren Sie hier Ihren Text in "schönstem Markdown" :-)

# Milleniums Bug 
<img src="https://upload.wikimedia.org/wikipedia/commons/f/fb/Bug_de_l%27an_2000.jpg" width="250"/><br/>
Quelle: Wikipedia

Da Speicherplatz am Anfang der Coputerära teuer und somit knapp war, wurde bei Jahresangaben nur die Zehner und Einser gespeichert, d.h. das Jahr **1979** wurde beispielsweise als **79** gespeichert. 
Die Probleme fingen dann bei der Jahrtausendwende an. **2000** muss nach der oben genannten Regel als **00** gespeichert
werden. Programme aus der damaligen Zeit würden jedoch **00** als **1900** interpretieren, was zu vielen Fehlern führen würde, z.B.

- Fehler beim Vergleichen von Jahreszahlen: `00 < 99` => `2000 < 1999`
- Fehler bei der Berechnung von Zeitangaben: `00 - 99 ≠ 1`, weil `1900 - 1999 = -99`
- Fehler bei der Zinsberechnung
- ...

[Das-Jahr-2000-Problem](https://de.wikipedia.org/wiki/Jahr-2000-Problem)