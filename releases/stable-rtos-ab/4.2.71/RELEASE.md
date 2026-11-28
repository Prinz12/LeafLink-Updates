# LeafLink RTOS 4.2.71

Diese Firmware ergänzt die Wiederaufnahme eines unterbrochenen Updates im inaktiven Firmware-Slot. Mit LeafLink Android ab 4.2.19 hält der Lüfter fest, welche 4-KiB-Sektoren vollständig geschrieben und zurückgelesen sind. Kehrt das WLAN zurück, fragt die App den gesicherten Stand ab und sendet ab diesem Sektor weiter. Vor dem Start des neuen Slots prüft der Lüfter das vollständige Image und seine Signatur.

Die Wiederaufnahme steht für nachfolgende Updates zur Verfügung, sobald auf dem Lüfter eine Firmware mit dieser Funktion läuft. Beim ersten Update von einem älteren Stand bestimmt die bereits installierte Firmware den Übertragungsweg. Die App prüft nach dem Neustart die Zielversion, den Slot, die Einstellungen und den Hausplan.

Das signierte Flottenpaket unterstützt kompatible ESP8266-Lüfter mit 4 MiB Flash und bestätigtem A/B-Layout 2. In LeafLink unter **Firmware-Updates → Version prüfen** nach dem Angebot suchen. Bei älteren Ausgangsständen kann zuerst ein Zwischenupdate erscheinen.

**Wartungszähler beim Update.** Der Lüfter sichert Filter- und Großwartungslaufzeit alle sechs Motorstunden. Beim Neustart kann der Anteil seit der letzten Sicherung verloren gehen.
