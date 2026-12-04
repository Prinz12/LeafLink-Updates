# LeafLink RTOS 4.2.124

Lüfter im Repeaterbetrieb antworten zuverlässiger auf die Gerätesuche. Ist die Funkweiterleitung im Gateway gerade belegt, hält es kurze Suchanfragen vor und sendet sie nach, solange der Funkweg gültig ist. Für Suchanfragen an die eigene Netzwerkadresse des Repeaters stehen jetzt vier eigene Pufferplätze bereit. Die Firmware berücksichtigt bei der Gatewaywahl auch Funkmeldungen, die gerade erst eingetroffen sind.

Im Vergleichstest auf derselben direkten Funkstrecke wurden nach der Gatewaykorrektur 44 von 44 Anfragen beantwortet. Vorher waren es 36 von 44. Die neue Paketprotokollierung zeigt für einzelne Suchanfragen, ob das Gateway sie weitergeleitet hat, ob der Funkempfänger sie gesehen hat und ob der Empfangspuffer sie verarbeitet hat.

Das signierte Flottenupdate ist für kompatible ESP8266-Lüfter mit 4 MiB Flash und A/B-Layout 2 verfügbar. In LeafLink unter **Firmware-Updates → Version prüfen** die angebotene Version abrufen. Die App prüft den Ausgangsstand des jeweiligen Lüfters.
