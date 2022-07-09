## **Zu den Messungen**
* Zunächst alle Messungen, als statische Messungen (Fräsmotor dreht nicht)
* Anschließend dynamische Messungen (Fräsmotor dreht) in festgestelltem Messbereich.
> Fragen, wie hoch die mindestdrehzahl bei _"normalem"_ Bremsvorgang ist. Als Richtwert für Mindestdrehzahl des Fräsmotors. Bei Messungen von dieser Mindestdrehzahl in 500er Schritten auf 6000 min^-1 gehen (Maximaldrehzahl des Aktuators). Wenn das zeitlich zu aufwendig ist, in 1000er Schritten. **WICHTIG: Jeweils Messungen der Positionsabweichungen mit den verschieden Drehzahlen direkt abarbeiten, also zuerst xy-Ebene mit allen Drehzahlen, dann z-Richtung, dann Anstellbereich. Das ganze, um nicht unnötig Zeit zu verlieren.**
* Zunächst Messungen mit Abweichungen in **einer** Richtung. 
> Messungen mit Abweichungen in zwei Richtungen wird wahrscheinlich den Zeitrahmen sprengen. 
> -> Interessant für den Ausblick später, könnte die Messung in unter kombinierten Fehlausrichtungen sein. Wenn es zeitlich ein zu richten ist, dann nach Möglichkeit diese Messungen mit einbeziehen.
* **WICHTIG: Nach jeder Messung Plot speichern, entsprechend benennen und exportieren, um so Unsicherheiten und somit doppelt und dreifaches Messen zu verhindern!!!**

***
## **Grundlagen**
* Parameter der CNC-Maschine feststellen, für die der Magnet bestmöglich über dem Magneten positioniert ist.
* Als Nullpunkt zu definieren
* Parameter sichern, damit diese direkt angefahren werden kann.
> Die Position des Goniometertisches darf danach nicht mehr verändert werden, sonst neue Parameter für die CNC-Maschine.
> Schrauben müssen fest sein.
***

## **Messung in xy-Ebene**
* Winkel des Gonoimetertisches auf null Grad einstellen, Sperre auf Rückseite fest schrauben.
* Messung starten
> Von Nullpunkt aus in x-Richtung verfahren, bis kein Signal mehr gemessen wird, oder Signal unplausibel.
* Messung stoppen
> Fräsmotor auf Nullpunkt zurück fahren.
* Messung starten
> Von Nullpunkt aus in y-Richtung verfahren, bis kein Signal mehr gemessen wird, oder Signal unplausibel.
* Messung stoppen
> Fräsmotor auf Nullpunkt zurück fahren.
***

## **Messung in z-Richtung**
* Fräsmotor auf Nullpunkt fahren.
* Messung starten
> innerhalb der Möglichkeiten des Versuchsaufbaus einen Abstand feststellen, in dem noch ein Signal messbar ist.
* Messung stoppen
* Messung starten
> Signalqualität feststellen, wenn der Magnet den kleinsten möglichen Abstand (gerade auf dem Sensor aufliegend) zum Sensor hat.
* Messung stoppen
* vorläufig eine höhe des Magneten über dem Sensor definieren, für spätere Messungen.
***

## **Messungen unter Variation des Anstellbereiches**
* Sperre Goniometertisch hinten lösen.
* feststellen, um wie viele Schritte der Fräsmotor für jeden Winkel verfahren werden muss, damit der Magnet immer optimal über dem Sensor ist.
* Messung starten
> Für Ausreizung des Messbereiches, Anstellwinkel in Schritten zu je einem Grad, bis 11 Grad erreicht sind, verstellen.
> Zur Simulierung von Abweichungen bei Herstellung und Fertigung in Bereich von maximal 3 Grad (vorläufig) in Schritten, zu je 1/12Grad.
> Feststellen, ab wann Anstellwinkel für den Betrachter im Plot sichtbar wird. Dazu evtl. Diskusion bzgl. Sichtbarkeit von Signalabweichung auf der einen Seite und relevanz für die Praxis auf der anderen Seite. (In Abhängigkeit von den Messergebnissen)
> Oder auch fest stellen, um wie viel Grad der Anstellwinkel verstellt werden muss, um für den Betrachter im Plot sichtbar zu werden.
* Messung stoppen
***
