Integrieren Sie hier Ihren Text in "schönstem Markdown" :-)

# 1. Milleniums Bug 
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

# 2. Patriot-Raketen-Fehler

Während des Golfkriegs verfehlte am 25.2.1991
in Saudiarabien eine amerikanische Patriot-Rakete
eine irakische Scud-Rakete.
Die Scud-Rakete traf eine Kaserne und tötete 28 Soldaten.

Ursache:
Ungenaue Berechnung der Zeit seit Systemstart
wegen Rundungsfehler.
Interne Uhr in zehntel Sekunden. Umrechnung:
Verstrichene Zeit mit 1/10 multipliziert, um die
verstrichene Zeit in Sek. zu berechnen. Dabei ist

1/10 = 2^{-4}+2^{-5}+2^{-8}+2^{-9}+2^{-12}+2^{-13}+...

Als Festkommazahl mit 24 Stellen also

0.00011001100110011001100

Rundungsfehler:

2^{-25}+2^{-26}+... approx 0.000000095=9.5*10^{-8}

Effekt:
Nach 100 Betriebsstunden 100*60*60*10=3.6*10^6
ergibt sich als Fehler (Zeitdifferenz)

9.5*10^{-8}*3.6*10^6=0.34 Sekunden

Scud-Geschwindigkeit 1.676 km/s=6034 km/h
Scud in der Zeit ca. 0.57 km weiter.
Damit ausserhalb der Reichweite des ``Aufspürsystems''
der Patriot.

Quelle: [Kleine BUGs, große GAUs: Softwarefehler](https://www5.in.tum.de/~huckle/bugs.html)