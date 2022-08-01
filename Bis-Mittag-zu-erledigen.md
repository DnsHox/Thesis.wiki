## 1. Zweiten Encoder als Referenzsensor integrieren
* Belegung Encoder herausfinden (messen)
* entsprechend verlöten
* Mapping des Boards der Microautobox für einen zweiten Encoder bestimmen
* Pins an crimpen und in Stecker befestigen

## 2. Stecker in Simulink implementieren
* sämtliche Blöcke der _PGI_SPI_Master_Blockset_ wahrscheinlich nochmal
> vielleicht auch nicht, da nochmal im Datenblatt zur Bibliothek nachschauen
* Probemessungen, auch unter Drehzahl

## 3. Fehler der beiden Sensorsignale über der Drehzahl plotten
* Dazu direkt den entsprechenden Ausgang des Blocks **INCR. ENCODER INPUT** verwenden
* Plots beginnend bei Drehzahl = 0, bis max. (erstmal 2000 U/min) bis 0 für die Radien 0, 1, 2, 3, 4