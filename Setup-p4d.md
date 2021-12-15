## Setup p4d

***

**1. Konfiguration der Dashboards**

- Durch Klick auf den Burger-Button kann man den Editiermodus aktivieren. Dazu selbst muss man nicht viel sagen. Den Titel des jeweiligen Dashboard kann man ändern und weitere Dashboard anlegen. 
- Zusätzlich kann man im Feld 'Symbol' MDI Symbole verwenden, die als kleines Icon angezeigt werden. Ein Beispiel wie das Format aussehen muss: 'mdi:mdi-radiator'. 
[Hier](https://pictogrammers.github.io/@mdi/font/6.5.95/) findet man eine Liste von Symbolen. 
- Neben dem Textfeld zum Erstellen eines neuen Dashboards findet man einen Button, mit dem man ein neues Widget erzeugen kann. 
- Die Widgets lassen sich einfach per Drag&Drop in der Reihenfolge ändern oder in den Papierkorb verschieben. 

**2. MQTT-Anbindung**
 - Im Reiter 'Setup'->'Allg. Konfiguration' findet man unter dem Menüpunkt 'MQTT Interface' Einstellungsmöglichkeiten damit der p4d per MQTT kommunizieren kann. 
- wenn man seinen Client auf 'p4d2mqtt/changes' hören lässt, werden alle zum vorigen Sendezeitpunkt (Standard: 60s vorher) geänderten Werte übergeben. 
dies kann so aussehen mit dem Beispiel für Vorlauf-Isttemperatur der FBH: 
`p4d2mqtt/changes : msg.payload : Object`
`id: "VA:0x15"`
`type: "VA"`
`address: 21`
`value: 31.5`