## Drehzahlmessung
* Drehzahlmessung unter Verwendung von Timestamped velocity mit Encoder des Referenzssensors am präzisesten
> Vielleicht hat das damit zu tun, dass des Sensor nicht ganz perfekt montiert ist, bzw. sitzt? Der repräsentative Sensor ist leicht exzentrisch zum Hallsensor angebracht (durch einspannen; Schon etwas gelöst, wenig Spannkraft könnte dazu führen, Welle sich löst und etwas beschädigt wird)
* Messungen bei laut UCCNC 2000 U/min
> Bei Erhöhung der Drehzahl auch hier extremer Ausschlag und es wird eine geringere Drehzahl Angezeigt. Vielleicht kommt der Encoder nicht hinterher?
* Rauschen sieht bei 2000 U/min aus, wie Oberwellen (Warum?)

## Datenblatt
* Slew rate funktioniert bei Abtastrate von 1 us laut Datenblatt nicht zuverlässig. Abhilfe: mit dem Programmerkit das "Enable slew rate Limit" setzen und die zeit auf 250 ns festlegen. 
* Weiterhin stärkere Ausschläge als bei repräsentativem Sensor. -> wahrscheinlich Matlab, ansonsten im Zweifel nochmal Sensor mit Programmer Kit verbinden. 
> Dann muss der Sensor allerdings neu verlötet werden, würde etwas länger dauern.

## Ansatz
* Drehzahlabhängiger Filter?
> Stärkerer Filter dämpft Schwingungen stärker.
* Warum wird mit steigender Drehzahl weniger Drehzahl im Controldesk angezeigt?


 