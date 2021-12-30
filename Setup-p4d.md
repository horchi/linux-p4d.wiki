## Dashboard

**1. Konfiguration der Dashboards**

- Durch Klick auf den Burger-Button kann man den Editiermodus aktivieren. Dazu selbst muss man nicht viel sagen. Den Titel des jeweiligen Dashboard kann man ändern und weitere Dashboards anlegen. 
- Zusätzlich kann man im Feld 'Symbol' MDI Symbole verwenden, die als kleines Icon angezeigt werden. Ein Beispiel wie das Format aussehen muss: 'mdi:mdi-radiator'. 
[Hier](https://pictogrammers.github.io/@mdi/font/6.5.95/) findet man eine Liste von Symbolen. 
- Links neben dem Textfeld zum Erstellen eines neuen Dashboards findet man einen Button, mit dem man ein neues Widget erzeugen kann (Viereck, Kreis, Dreieck, Plus) 
- Das Time-Widget ändert das Symbol zwischen Tag/Nacht. 
- Spacer-Widget erstellt einen Platzhalter oder einen Zeilenumbruch zwischen den Widgets. 
- Die Widgets lassen sich einfach per Drag&Drop in der Reihenfolge ändern. 
- Wenn man sich im Editiermodus befindet findet man weitere Einstellungen eines Widgets wenn man auf dessen Titel klickt. Man kann entweder das Widget wieder löschen, Widget-Art auswählen (Text, Chart, Wert, ...) 
- Den Editiermodus kann man durch klicken auf das 'X' oben links oder über den 'Burger Button -> Stop Setup' wieder beenden. 

## Charts

**1. Allgemeines über Charts**

- Charts dienen perfekt bei der Fehlersuche und der Analyse um das beste Abbrandverhalten zu erzielen. 
- per mouseover im Chart selbst werden alle angewählten Werte an der Mausposition angezeigt. 

**2. Konfiguration der Charts** 

- Es werden sämtliche Einstellungen im Chart gespeichert und beim nächsten Aufruf beibehalten. 
- Man kann persönliche Lesezeichen erstellen indem man die gewünschten Werte in der Liste unten auswählt an und oben links auf das Symbol 'Lesezeichen hinzufügen' anklickt. Nun wird man nach einem Namen gefragt. Erstellte Lesezeichen können gelöscht werden indem man sie per Drag&Drop auf den Papierkorb zieht. 
- Der Refresh-Button lässt das Chart automatisch aktualisieren. 
- Unter dem Chart findet man Navigations-Buttons welche ein schnelles Vor- und Zurückspringen ermöglichen. 

## Schema

**1. Allgemeines über das Schema**

- Das Schema ist ein Überblick der kompletten Anlage. In 'Setup'->'WEB-Interface'->'Schematische Darstellung' kann man vordefinierte Anlagen auswählen. 

**2. Konfiguration des Schema** 

- Wer sein eigenes Schema einfügen will kann es im Verzeichnis '/var/lib/p4d/img/schema' als .png ablegen und es anschließend in 'Setup'->'WEB-Interface'->'Schematische Darstellung' auswählen. 
- Oben links findet man den 'Anpassen' Button, damit kommt man in den Editiermodus. Jetzt kann man sämtliche Werte per Drag&Drop verschieben. Ein Klick auf den Wert lässt weitere Einstellungen zu. In diesem nun geöffneten Fenster kann man per JavaScript eigene Funktionen einfügen. Hier ein kleines Beispiel um sich Bilder per JS anzeigen zu lassen:  
`if (item.value == 5)`  
`"img/state/dark/state-fireoff.gif"`  
`else`  
`if (item.value == 3)`  
`"img/state/dark/state-fire.gif"`  
`else`  
`if (item.value == 6)`  
`"img/state/dark/state-dooropen.gif"`  
`else`  
`if (item.value == 4)`  
`"img/state/dark/state-firehold.gif"`  
  
[Hier ](https://www.w3schools.com/js/default.asp) gibt es genug Infos zum Thema JavaScript (nicht zu verwechseln mit 'Java')

- über den '+' Button kann man sich weitere Werte/Bilder/Texte anzeigen lassen. 
- Unter 'Setup -> Images' können eigene Bilder hochgeladen werden. Diese kann man sich als Bild im Schema ergänzen und sich dazu sein eigenes Schema "basteln"
- per JS Funktion getItem... kann man Werte eines anderen Sensors holen. Beispiel:  
var soll = getItem('VA:0x16'); // Variable 'soll' hat jetzt den Wert des Ausgangs 0x16

## Service Menü

**1. Allgemeines übers Service Menü**

- Hier kann man sämtliche Einstellungen an die Heizung übergeben, die auch als 'Service-Betrieb' eingestellt werden können. Hier sollte man also schon wissen was man macht. 

## Fehler 

**Allgemeines über Fehler**
- Hier sieht man alle Fehler, die von der Heizung kommen. 

## Pellets

## Setup
**1. Allgemeine Konfiguration**

### Untermenüs im Reiter 'Allg. Konfiguration' 

- Speichern: Aktuelle Einstellungen speichern
- Reset Peaks: Rücksetzen der Ausschläge/Maximalwerte im Dashboard. Der höchste Wert seit letztem Reset wird als Text in den Widgets angezeit (nicht bei allen) 
- Test Mail: Wenn die msmtp-Einstellungen richtig sind wird eine Testmail gesendet. Mehr dazu im [Git](https://github.com/horchi/linux-p4d#setup-and-configure-sending-mails)
- Init Service Menü: Hiermit werden alle Einstellungen fürs Service Menü geladen. Dies MUSS bei Inbetriebnahme des p4d erfolgen. 
- Init Sensoren: Wird benötigt um alle Ein- und Ausgänge ins IO Setup im p4d zu laden. Dies MUSS bei Inbetriebnahme des p4d erfolgen.

### MQTT
 - Im Reiter 'Setup'->'Allg. Konfiguration' findet man unter dem Menüpunkt 'MQTT Interface' Einstellungsmöglichkeiten damit der p4d per MQTT kommunizieren kann. 
- wenn man seinen Client auf 'p4d2mqtt/changes' hören lässt, werden alle zum vorigen Sendezeitpunkt (Standard: 60s vorher) geänderten Werte übergeben. 
dies kann so aussehen mit dem Beispiel für Vorlauf-Isttemperatur der FBH:  
`p4d2mqtt/changes : msg.payload : Object`  
`id: "VA:0x15"`  
`type: "VA"`  
`address: 21`  
`value: 31.5`  

### Einstellungen für das Wetter-Widget im Dashboard: 

- Angabe von Längen- und Breitengrad im Format lat/long. [Hier](https://www.latlong.net/) ein einfaches Hilfsmittel, seine Koordinaten zu bestimmen. 
- Openweathermap API Key: Um an einen API Key zu kommen muss man sich [hier](https://home.openweathermap.org/users/sign_up) ein kostenloses Konto anlegen. Im Anschluss ist auf der ['My API Keys'](https://home.openweathermap.org/api_keys) Seite der Key zu finden. 

**2. IO Setup**
- Es werden sämtliche von der Heizung kommenden Ein- und Ausgänge angezeigt. 'Aktiv' lässt den Wert im Dashboard/Schema anzeigen, 'Aufzeichnen' lässt den Wert als einen Verlauf in den Charts anzeigen. 
- 'Gruppe' dient als Gruppierung für MQTT Nachrichten. Diese Gruppen können im Reiter 'Baugruppen' angelegt werden. 

**3. User** 
- Hier kann man neue Benutzer anlegen, löschen und deren Rechte verwalten. 

**4. Sensor Alerts**
- E-Mail Benachrichtigungen anlegen: Adresse wird hier in Dezimal angegeben. Inhalt kann folgende Variablen enthalten: 
%time% für die Auslöseuhrzeit  
%title% für den im IO Setup angegebenen Sensornamen  
%value% für den Wert, den die angegebene Adresse zum Auslösezeitpunkt hatte.  
%weburl% für den Link des UI (kann im Reiter 'Setup' hinterlegt werden)  

**5. Baugruppen**
- Gruppeneinteilung um MQTT Nachrichten zu gliedern. 

**6. Syslog**
- Hier wird die Logdatei mit den letzten x Nachrichten angezeigt. Debugnachrichten können im Reiter 'Setup -> Allg. Konfiguration' unter 'Log Eloquence' an- und abwählen. 