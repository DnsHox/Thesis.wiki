## Bestandteile der Messstrecke 
* magnetischer Winkelsensor
* elektrische Maschine 
* Mikrokontroller

## Eigenschaften Winkelsensor
* optimalerweise zwei eingearbeitete Wheatstone Brücken im 45 Grad Winkel zueinander
* Nutzung des magnetoresitiven Effektes
> Änderung des Widerstandes, abhängig von der Richtung des induzierten Magnetfeldes.
* Winkelfehler bei bis zu 18000rpm <= 1°
* Fehler von bis zu 20% kompensierbar
> radiale Fehler bis 1 mm, axiale bis 5 mm , Stromfehler bis 400A
* Verfahren entspricht digitalem Filter.

## Erwähnte Fehler
* Amplituden (Sinus, Kosinus) des zwei Komponenten Sensorsignals 
* Offsetfehler
* Versatzfehler, wenn Sensor nicht zentriert an Rotor angebracht (entspräche mindestens Abweichung in xy-Ebene)
* Vor allem werden Strom/Versatzfehler berücksichtigt

# Arbeitsweise
* Strom- und/oder Versatzfehler werden geschätzt. Gemessener Winkel wird um den abgeschätzten Winkel korregiert. 
* Im Anschluss wird Rotorlage aus Winkelsignal berechnet.
* Berechnungen während des Betriebs der elektrischen Maschine.
* 
