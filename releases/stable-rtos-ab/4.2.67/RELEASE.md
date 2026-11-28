# LeafLink RTOS 4.2.67

Fällt der bisherige WLAN-Zugangspunkt aus, sucht der Lüfter weitere Zugangspunkte desselben WLANs. Steht die Funkverbindung bereits, fehlt aber die IPv4-Adresse, stößt die Firmware die Adressvergabe erneut an. Im Gerätetest wechselte ein Lüfter bei abgeschaltetem Mesh-Zugangspunkt innerhalb von rund 15 Sekunden ohne Stromneustart auf einen anderen Zugangspunkt.

Die Firmware verbessert die Weiterleitung von OTA-Daten und Empfangsbestätigungen im Leaf-Mesh. Zusammen mit einer App mit OTA-Pfadwechsel (getestet mit LeafLink 4.2.16) kann eine laufende Übertragung über UDP fortgesetzt werden, wenn der direkte Netzwerkweg ausfällt und ein geeigneter Vermittler erreichbar ist.

Das signierte Flottenpaket unterstützt kompatible ESP8266-Lüfter mit 4 MiB Flash und bestätigtem A/B-Layout 2. In der LeafLink-App unter **Firmware-Updates → Version prüfen** nach dem Update suchen. Für ältere Ausgangsstände kann die App zunächst ein Zwischenupdate anbieten.

**Wartungszähler beim Update.** Der Lüfter sichert Filter- und Großwartungslaufzeit alle sechs Motorstunden. Beim Neustart kann der Anteil seit der letzten Sicherung verloren gehen.
