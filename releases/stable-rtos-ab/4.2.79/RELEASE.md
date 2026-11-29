# LeafLink RTOS 4.2.79

Kompatible Lüfter speichern den Namen ihrer Lüftungsgruppe direkt. LeafLink ab Android 4.2.20 kann ihn auch ohne Hausplan lesen und prüft nach dem Umbenennen für jeden erreichbaren Lüfter, ob der Name gespeichert wurde.

Das signierte Flottenpaket ist für kompatible ESP8266-Lüfter mit 4 MiB Flash und bestätigtem A/B-Layout 2 bestimmt. Der Updatepfad von RTOS 4.2.78 wurde für beide Ausgangsslots geprüft. Ältere Ausgangsstände können zuerst ein Zwischenupdate benötigen. Das Paket erscheint in LeafLink unter **Firmware-Updates → Version prüfen → Geräte prüfen**.

**Wartungszähler beim Update.** Der Lüfter sichert Filter- und Großwartungslaufzeit alle sechs Motorstunden. Beim Neustart kann der Anteil seit der letzten Sicherung verloren gehen.
