# LeafLink RTOS 4.2.119

Die Pilotaufzeichnung erfasst bei der Sommerautomatik Messphase, Luftstromrichtung und die Ursache fehlender oder ungültiger Messwerte. Sie speichert außerdem gültige Innen- und Außentemperaturen sowie Rolle und Bereitschaft des Partners. Die Stundenbilanz ergänzt die Zeit mit Motor-Kommunikationsfehlern und den kleinsten im Sekundenraster beobachteten freien Heap.

LeafLink 4.2.26 zeigt die neuen Felder im CSV-Export. Die Aufzeichnung läuft nach einem Neustart weiter, sobald beide A/B-Slots für den Pilotbereich geeignet sind. Vorhandene Protokolldaten bleiben erhalten. Die Firmware gibt den Puffer für die Aufzeichnung nur frei, wenn beide Slots den Direktstart nutzen und im Pufferbereich keine fremden Daten liegen.

Das Flottenupdate ist für kompatible ESP8266-Lüfter mit 4 MiB Flash und Layout 2 vorgesehen. LeafLink prüft die Eignung des Ausgangsstands am Gerät.
