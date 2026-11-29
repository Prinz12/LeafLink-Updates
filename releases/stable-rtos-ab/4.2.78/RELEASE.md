# LeafLink RTOS 4.2.78

Die Webansicht lädt über HTTPS zuverlässiger. Die Übersicht zeigt wieder die aktuelle Laufphase, die Zeit bis zur nächsten Messung und die gespeicherte Feuchtigkeitsverteilung.

Unter **Alle Leaf-Geräte** stehen wieder Geräte, Gruppen, Funkpfade und verfügbare Verbindungszähler. Der geöffnete Lüfter misst den Funkverlauf direkt auf dem Gerät. Nach rund 60 Sekunden ist das erste Zeitfenster verfügbar und bleibt auch bei kurzzeitig unterbrochenen Webabrufen erhalten. Bei Geräten ohne passende Zähler zeigt die Übersicht, dass dafür keine Messdaten vorliegen.

Das signierte Flottenpaket unterstützt kompatible ESP8266-Lüfter mit 4 MiB Flash und bestätigtem A/B-Layout 2. Das Update erscheint in LeafLink unter **Firmware-Updates → Version prüfen**. Bei älteren Ausgangsständen kann zuerst ein Zwischenupdate angeboten werden.

**Wartungszähler beim Update.** Der Lüfter sichert Filter- und Großwartungslaufzeit alle sechs Motorstunden. Beim Neustart kann der Anteil seit der letzten Sicherung verloren gehen.
