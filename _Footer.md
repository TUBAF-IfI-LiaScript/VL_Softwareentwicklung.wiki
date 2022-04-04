# 7. Ariane V88
Der Erstflug der europäischen Schwerlast-Trägerrakete Ariane 5 am 4. Juni 1996 **endete etwa 40 Sekunden nach seinem Start**. Die **vier Cluster-Forschungssatelliten**, mit denen das Erdmagnetfeld auf kurze räumliche und zeitliche Veränderungen dreidimensional untersucht werden sollte, **explodierten mit dem Rest der Rakete**. Schuld daran war ein **Fehler in einem Softwaremodul der inertiellen Navigationssysteme(INS)** der Steuerungseinheit, bei dem wie im Ghandibeispiel ein _Zählerüberlauf_ stattfand. Die Software war unverändert und ohne Systemtests vom Vorgängermodell übernommen worden. 36 Sekunden nach Raketenstart lieferten die INS nach vollständigem Ausfall der Lenk- und Lagefunktionen nunmehr Diagnoseinformationen an den Flugcomputer. Der fasste diese jedoch als Flugdaten auf und **korrigierte fälschlicherweise die Flugbahn** mit einer **Abweichung von mehr als 30°** zur tatsächlichen Flugbahn. Aufgrund der hohen aerodynamischen Kräfte kam es in etwa 4000m Höhe zu dem **etwa 290 Mio.€** teuren Fehler.

Die Codezeile, die zum Fehler führte, lautete wie folgt:

`P_M_DERIVE(T_ALG.E_BH) := UC_16S_EN_16NS (TDB.T_ENTIER_16S
((1.0/C_M_LSB_BH) *
G_M_INFO_DERIVE(T_ALG.E_BH)))`

Quelle: [Wikipedia](https://de.wikipedia.org/wiki/Ariane_V88#Einzelnachweise)