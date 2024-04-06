# Berühmte Softwarebugs

## 1. Milleniums Bug 
<img src="https://upload.wikimedia.org/wikipedia/commons/f/fb/Bug_de_l%27an_2000.jpg" width="250"/><br/>
Quelle: Wikipedia

Da Speicherplatz am Anfang der Computerära teuer und somit knapp war, wurde bei Jahresangaben nur die Zehner und Einser gespeichert, d.h. das Jahr **1979** wurde beispielsweise als **79** gespeichert. 
Die Probleme fingen dann bei der Jahrtausendwende an. **2000** muss nach der oben genannten Regel als **00** gespeichert
werden. Programme aus der damaligen Zeit würden jedoch **00** als **1900** interpretieren, was zu vielen Fehlern führen würde, z.B.

- Fehler beim Vergleichen von Jahreszahlen: `00 < 99` => `2000 < 1999`
- Fehler bei der Berechnung von Zeitangaben: `00 - 99 ≠ 1`, weil `1900 - 1999 = -99`
- Fehler bei der Zinsberechnung
- ...

[Das-Jahr-2000-Problem](https://de.wikipedia.org/wiki/Jahr-2000-Problem)

## 2. "NULL"-Kennzeichen
![Auto mit "NULL" als Kennzeichen](https://www.golem.de/1908/143211-205569-205568_rc.jpg)

Quelle: [Wikipedia](https://de.wikipedia.org/wiki/Liste_von_Programmfehlerbeispielen#Verkehr) und [Golem.de](https://www.golem.de/news/wunschkennzeichen-warum-null-kein-gutes-nummernschild-ist-1908-143211.html)

Sicherheitsexperte Joseph Tartaro versuchte 2016 bei der kalifornischen Verkehrsbehörde "DMV" ein neues Wunschkennzeichen für sein Auto zu wählen. Spaßeshalber trug er daher "NULL" ein, was in diversen Programmier- und Datenbanksprachen für die Abwesenheit eines Wertes steht. Überraschenderweise ließ sich dieses Nummernschild tatsächlich problemlos eintragen, was Tartaro zunächst freute, da er vermutete, dass sein Auto nun ein "quasi unsichtbares" Kennzeichen besaß.

2017 ließ sich dieser Eintrag nicht mehr erneuern, und als Tartaro 2018 fälschlicherweise einen Strafzettel fürs Falschparken zugestellt bekam, den er ohne zu zögern bezahlte, verknüpfte das dahinterstehende Inkassounternehmen schließlich die Fälle, in denen kein Kennzeichen registriert wurde (oder vergessen wurde, zu registrieren) mit Tartaros Kennzeichen, weil diese in der Datenbank unter "NULL" liefen. So summierten sich bei Tartaro, der keines der Vergehen begangen hatte, Forderungen im Wert von über 12.000 US-Dollar.