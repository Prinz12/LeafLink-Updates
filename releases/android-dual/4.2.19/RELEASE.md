# LeafLink Android 4.2.19

Bei Lüftern mit wiederaufnahmefähiger Firmware setzt die App unterbrochene Updates über verschlüsseltes UDP fort. Sobald die WLAN-Verbindung zurückkehrt, prüft sie den gekoppelten Lüfter und fragt den letzten vollständig geschriebenen Flash-Sektor ab. Bereits bestätigte Sektoren bleiben erhalten. Nach dem Neustart prüft die App Firmwareversion, Slot, Einstellungen und Hausplan.

Für ältere RTOS-Firmware wählt die App den zur installierten Version passenden Übertragungsweg. Die neue Fassung unterscheidet beim HTTPS-Verbindungsaufbau TCP, TLS und HTTP und erfasst fehlende oder verspätete UDP-Bestätigungen in der Diagnose.

Die neue App ist unter **App-Updates** erhältlich. Das passende Lüfterupdate findet sich unter **Firmware-Updates → Version prüfen**.
