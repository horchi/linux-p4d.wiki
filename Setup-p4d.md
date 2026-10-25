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

**2. Kioskmodus**

Der Kioskmodus ist gemacht für Wandpanels. Damit ist die Anzeige optimiert indem die Schrift etwas größer ist und auch das Menü ausgeblendet wird. Aktiviert wird er durch die URL-Erweiterung '&Kiosk=1' wie zum Beispiel so: http://192.168.188.21:1111/index.html&kiosk=1

## Charts

**1. Allgemeines über Charts**

- Charts dienen perfekt bei der Fehlersuche und der Analyse um das beste Abbrandverhalten zu erzielen. 
- per mouseover im Chart selbst werden alle angewählten Werte an der Mausposition angezeigt. 

**2. Konfiguration der Charts** 

- Es werden sämtliche Einstellungen im Chart gespeichert und beim nächsten Aufruf beibehalten. 
- Man kann persönliche Lesezeichen erstellen indem man die gewünschten Werte in der Liste unten auswählt an und oben links auf das Symbol 'Lesezeichen hinzufügen' anklickt. Nun wird man nach einem Namen gefragt. Erstellte Lesezeichen können gelöscht werden indem man sie per Drag&Drop auf den Papierkorb zieht. 
- Der Refresh-Button lässt das Chart automatisch aktualisieren. 
- Unter dem Chart findet man Navigations-Buttons welche ein schnelles Vor- und Zurückspringen ermöglichen. 
- Für ein schnelles Ausblenden der Linien im Diagramm muss man nur auf seinen Namen klicken. Optional kann man auch den Haken unter dem Diagramm entfernen. 

## Fehler 

**Allgemeines über Fehler**
- Hier sieht man alle Fehler, die von der Heizung kommen. 

## MQTT

### Mosquitto

#### Info zu Mosquitto

* Mosquitto ist ein MQTT-Broker.
* Damit können Werte von der Fröling-Steuerung Lambdatronic 3200 gelesen und Parameter in die Fröling-Steuerung geschrieben werden.

#### Installation

```bash
sudo apt install mosquitto mosquitto-clients -y
```

#### Alle Sensoren aus p4d lesen

```bash
mosquitto_sub -v -t p4d2mqtt/sensor/#
```

* Ergebnis (Beispiel):

```text
p4d2mqtt/sensor/Heizkreispumpe_0x0/state {"value": 1.0}
p4d2mqtt/sensor/Kesseltemperatur_0x0/state {"value": 66.0}
p4d2mqtt/sensor/Status/state {"value": "Betriebsbereit"}
p4d2mqtt/sensor/Abgastemperatur_0x1/state {"value": 72.0}
p4d2mqtt/sensor/Betriebsmodus/state {"value": "Automatik"}
p4d2mqtt/sensor/Boardtemperatur_0x2/state {"value": 26.0}
```

#### Einzelne Werte aus p4d lesen

* Kesseltemperatur_0x0 lesen:

```bash
mosquitto_sub -t p4d2mqtt/sensor/Kesseltemperatur_0x0/state
```

* Ergebnis (Beispiel):

```text
{"value": 70.0}
```

* Status lesen:

```bash
mosquitto_sub -t p4d2mqtt/sensor/Status/state
```

* Ergebnis (Beispiel):

```text
{"value": "Heizen"}
```

* Betriebsmodus lesen:

```bash
mosquitto_sub -t p4d2mqtt/sensor/Betriebsmodus/state
```

* Ergebnis (Beispiel):

```text
{"value": "Automatik"}
```

#### Werte bestimmter Parameter in die Fröling-Steuerung Lambdatronic 3200 schreiben

Wichtig!  
Die Adresse ("address") muss hier Dezimal angegeben werden!  
Die ermittelte Adresse ("address") muss vorher von Hexadezimal in Dezimal umgerechnet werden.

* Beispiel 1 [Hier wird Adresse ("address") und Wert ("value") direkt im String angegeben]  
Uhrzeit 8:00 Uhr beim Parameter "Start der 1. Pelletsbefüllung" schreiben:

```bash
mosquitto_pub -t p4d2mqtt/s3200/request -p 1883 -m '{ "command" : "parset", "address" : 60, "value" : "480" }'
```

* Beispiel 2 [Hier wird Adresse ("address") und Wert ("value") als Variable im String übergeben]  
Uhrzeit 8:00 Uhr beim Parameter "Start der 1. Pelletsbefüllung" schreiben:

```bash
# Variablen für Mosquitto Message-String zuweisen
MOS_ADDRESS_DEZ="60"
MOS_VALUE="480"
#
# Mosquitto Message-String zusammenbauen
MOS_PUB_MESSAGE=$(echo '{ "command" : "parset", "address" : ${MOS_ADDRESS_DEZ}, "value" : "${MOS_VALUE}" }' | sed s/\${MOS_ADDRESS_DEZ}/${MOS_ADDRESS_DEZ}/g | sed s/\${MOS_VALUE}/${MOS_VALUE}/g)
echo "MOS_PUB_MESSAGE: "${MOS_PUB_MESSAGE}
#
# Nun den Wert mit Mosquitto in die Fröling-Steuerung schreiben:
mosquitto_pub -t p4d2mqtt/s3200/request -p 1883 -m "${MOS_PUB_MESSAGE}"
```

* Vorher die Hex-Adresse des benötigten Parameter ermitteln:

```bash
p4 menu | grep "Start der 1. Pelletsbefüllung"
```

* Ergebnis (Beispiel):

```text
188) Address: 0x003c, parent: 0x0387, child: 0x0000; 'Start der 1. Pelletsbefüllung'
453) Address: 0x003c, parent: 0x03b9, child: 0x0000; 'Start der 1. Pelletsbefüllung'
```

* Ermittelte Hex-Adresse "0x003c" in Dezimal umrechnen:

```bash
ADRESSE_Hex="0x003c"
# Bei Hex-Adresse 0x entfernen:
ADRESSE_Hex_ohne_0x=$(echo ${ADRESSE_Hex} | sed 's/0x//')
# Klein- in Großbuchstaben umwandeln:
ADRESSE_Hex_ohne_0x=$(echo "${ADRESSE_Hex_ohne_0x}" | tr '[:lower:]' '[:upper:]')
# Adresse von Hexadezimal in Dezimal umrechnen:
ADRESSE_DEZ=$(echo "obase=10; ibase=16; ${ADRESSE_Hex_ohne_0x}" | bc)
echo "ADRESSE_DEZ: "${ADRESSE_DEZ}
```

* Ergebnis (Beispiel):

```text
ADRESSE_DEZ: 60
```

* Wert der Uhrzeit ermitteln:  
Die Uhrzeit entspricht Minuten am Tag.  
01:00 Uhr = 60  
08:00 Uhr = 480  
08:10 Uhr = 490  
12:00 Uhr = 720

### Mosquitto Remotezugriff

#### Infos

<https://diyusthad.com/2025/01/mqtt-authentication-enabling-secure-remote-access-to-your-mosquitto-broker.html>

<https://jmgandarias.com/industrial_informatics/mqtt/getting_started/part3_external_connections/#1-allow-external-connections>

#### Konfiguration

Es werden zwei Listener verwendet:

* Port 1883 (lokal)
  * Zugriff nur lokal (127.0.0.1)
  * **ohne** Kennwort
* Port 11883 (remote)
  * Zugriff von überall
  * **mit** Kennwort

##### 1. Passwort-Datei erstellen und berechtigen

* Passwort-Datei erstellen.  
  Wichtig!  
  Parameter "-c" erstellt eine neue Passwort-Datei und überschreibt die alte Datei.  
  Bei bereits vorhandener Passwort-Datei den Parameter "-c" weg lassen.  
  Dann wird der User zusätzlich in die Passwort-Datei eingetragen.  
  Das Passwort wird danach abgefragt.

```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd <username>
```

* Passwort-Datei berechtigen.  
  Besitzer und Gruppe ändern.  
  Rechte setzen, damit bei der Datei nur der Besitzer lesen|schreiben darf.

```bash
sudo chown mosquitto:mosquitto /etc/mosquitto/passwd
```

```bash
sudo chmod 0600 /etc/mosquitto/passwd
```

* Datei prüfen:

```bash
ls -lh /etc/mosquitto/passwd
```

```bash
sudo cat /etc/mosquitto/passwd
```

##### 2. Konfigurations-Datei erstellen

```bash
sudo nano /etc/mosquitto/conf.d/remote.conf
```

* Text in Datei einfügen:

```text
# Aktiviert getrennte Authentifizierungsregeln pro Listener
per_listener_settings true

# --- Listener 1: Nur Lokal (Ohne Passwort) ---
# IPv4
listener 1883 127.0.0.1
allow_anonymous true
# IPv6
listener 1883 ::1
allow_anonymous true

# --- Listener 2: Extern & Abgesichert (Passwort) ---
# Anderer Port
# IPv4 und IPv6
listener 11883
allow_anonymous false
password_file /etc/mosquitto/passwd
# IPv4
# listener 11883 0.0.0.0
# allow_anonymous false
# password_file /etc/mosquitto/passwd
# IPv6
# listener 11883 ::
# allow_anonymous false
# password_file /etc/mosquitto/passwd
```

* Datei prüfen:

```bash
ls -lh /etc/mosquitto/conf.d/remote.conf
```

```bash
cat /etc/mosquitto/conf.d/remote.conf
```

* Mosquitto service neu starten und prüfen:

```bash
sudo systemctl restart mosquitto.service
sudo systemctl status mosquitto.service
```

* Port 1883 (lokal) und Port 11883 (remote) prüfen

```bash
sudo netstat -npl –tcp | grep 1883
```

* Ergebnis (Beispiel):

```text
tcp        0      0 127.0.0.1:1883          0.0.0.0:*               LISTEN      18786/mosquitto
tcp        0      0 0.0.0.0:11883           0.0.0.0:*               LISTEN      18786/mosquitto
tcp6       0      0 :::11883                :::*                    LISTEN      18786/mosquitto
tcp6       0      0 ::1:1883                :::*                    LISTEN      18786/mosquitto
```

* Log-Datei anzeigen:

```bash
sudo tail -n 100 /var/log/mosquitto/mosquitto.log
```

* Log prüfen

```bash
sudo journalctl -u mosquitto -f
```

## Schema

**1. Allgemeines über das Schema**

- Das Schema ist ein Überblick der kompletten Anlage. In 'Setup'->'WEB-Interface'->'Schematische Darstellung' kann man vordefinierte Anlagen auswählen. 

**2. Konfiguration des Schema** 

- Wer sein eigenes Schema einfügen will kann es im Verzeichnis '/var/lib/p4d/img/schema' als .png ablegen und es anschließend in 'Setup'->'WEB-Interface'->'Schematische Darstellung' auswählen. 
- Oben links findet man den 'Anpassen' Button, damit kommt man in den Editiermodus. Jetzt kann man sämtliche Werte per Drag&Drop verschieben. Ein Klick auf den Wert lässt weitere Einstellungen zu. In diesem nun geöffneten Fenster kann man per JavaScript eigene Funktionen einfügen. Hier ein kleines Beispiel um sich Bilder per JS anzeigen zu lassen:  
```
if (item.value == 5)
  "img/state/dark/state-fireoff.gif"
else if (item.value == 3)
   "img/state/dark/state-fire.gif"
else if (item.value == 6)
   "img/state/dark/state-dooropen.gif"
else if (item.value == 4)
   "img/state/dark/state-firehold.gif"
```
- Hier noch ein Beispiel. Damit werden Pumpen on/off angezeigt:
```
if (item.value != 0)
"img/icon/pump-up-on.gif"
else
"img/icon/pump-up-off.png"
```
  
[Hier ](https://www.w3schools.com/js/default.asp) gibt es genug Infos zum Thema JavaScript (nicht zu verwechseln mit 'Java')

- über den '+' Button kann man sich weitere Werte/Bilder/Texte anzeigen lassen. 
- Unter 'Setup -> Images' können eigene Bilder hochgeladen werden. Diese kann man sich als Bild im Schema ergänzen und sich dazu sein eigenes Schema "basteln"
- per JS Funktion getItem... kann man Werte eines anderen Sensors holen. Beispiel:  
var soll = getItem('VA:0x16'); // Variable 'soll' hat jetzt den Wert des Ausgangs 0x16

## Service Menü

**1. Allgemeines übers Service Menü**

- Hier kann man sämtliche Einstellungen an die Heizung übergeben, die auch als 'Service-Betrieb' eingestellt werden können. Hier sollte man also schon wissen was man macht. 

## Setup

### Allg. Konfiguration

**Untermenüs im Reiter 'Allg. Konfiguration'**

- Speichern: Aktuelle Einstellungen speichern
- Reset Peaks: Rücksetzen der Ausschläge/Maximalwerte im Dashboard. Der höchste Wert seit letztem Reset wird als Text in den Widgets angezeit (nicht bei allen) 
- Test Mail: Wenn die msmtp-Einstellungen richtig sind wird eine Testmail gesendet. Mehr dazu im [Git](https://github.com/horchi/linux-p4d#setup-and-configure-sending-mails)
- Init Service Menü: Hiermit werden alle Einstellungen fürs Service Menü geladen. Dies MUSS bei Inbetriebnahme des p4d erfolgen. 
- Init Sensoren: Wird benötigt um alle Ein- und Ausgänge ins IO Setup im p4d zu laden. Dies MUSS bei Inbetriebnahme des p4d erfolgen.

**MQTT Interface**
 - Im Reiter 'Setup'->'Allg. Konfiguration' findet man unter dem Menüpunkt 'MQTT Interface' Einstellungsmöglichkeiten damit der p4d per MQTT kommunizieren kann. 
- wenn man seinen Client auf 'p4d2mqtt/changes' hören lässt, werden alle zum vorigen Sendezeitpunkt (Standard: 60s vorher) geänderten Werte übergeben. 
dies kann so aussehen mit dem Beispiel für Vorlauf-Isttemperatur der FBH:  
```
p4d2mqtt/changes : msg.payload
{
  id: "VA:0x15",
  type: "VA",
  address: 21,
  value: 31.5
}
```
**Einstellungen für das Wetter-Widget im Dashboard**

- Angabe von Längen- und Breitengrad im Format lat/long. [Hier](https://www.latlong.net/) ein einfaches Hilfsmittel, seine Koordinaten zu bestimmen. 
- Openweathermap API Key: Um an einen API Key zu kommen muss man sich [hier](https://home.openweathermap.org/users/sign_up) ein kostenloses Konto anlegen. Im Anschluss ist auf der ['My API Keys'](https://home.openweathermap.org/api_keys) Seite der Key zu finden. 
- Im IO Setup WEA:0x01 aktivieren. Danach kann im Dashboard das Widget hinzugefügt werden. 
- Hinweis: Die Vorhersage der kommenden 5 Tage (3 Stunden Raster) erhält man durch Klick auf das Wetter Widget im Dashboard

### IO Setup
- Es werden sämtliche von der Heizung kommenden Ein- und Ausgänge angezeigt. 'Aktiv' lässt den Wert im Dashboard/Schema anzeigen, 'Aufzeichnen' lässt den Wert als einen Verlauf in den Charts anzeigen. 
- 'Gruppe' dient als Gruppierung für MQTT Nachrichten. Diese Gruppen können im Reiter 'Baugruppen' angelegt werden. 
- Beispiele zum Einlesen von Sensorwerten, die in einer Datei zur Verfügung stehen.

Den p4d kann man gut als Visualisierung für beliebige Sensoren nutzen, die mit der Heizung gar nichts zu tun haben, deren Werte aber in (Text-)Dateien oder in der Linux-Shell verfügbar sind.

Ein Beispiel ist die Temperatur der CPU des lokalen Rechners, die auf Linux-Rechnern oft unter

/sys/class/thermal/thermal_zone0/temp zur Verfügung steht.
cat /sys/class/thermal/thermal_zone0/temp

liefert dann z. B. 36000.

Um p4d diesen Wert als "Sensor" mitzuteilen, erstellt man ein Sensor-Skript in /etc/p4d/scripts.d.

z.B. hier CPU-Temp.sh (Endung .sh, als ausführbar markieren):

Code
#! /bin/bash
temperature="$(< /sys/class/thermal/thermal_zone0/temp)"
echo -n '{ "kind" : "value", "unit" : "°C", "value" : ' $(($temperature / 1000)) '}'
exit 0
Zum Testen führt man das Script am Shell-Prompt aus:

>./CPU-Temp.sh

{ "kind" : "value", "unit" : "°C", "value" : 37 }

Wenn man mit Integer-Werten nicht zufrieden ist, kann man im Skript auch mit bc mit Fließkomma-Werten arbeiten.

Das folgende Beispiel pressure.sh liest einen Bosch BMP180 Drucksensor aus:

Code
#! /bin/bash
pressure="$(< /sys/bus/iio/devices/iio:device1/in_pressure_input)"
echo -n '{ "kind" : "value", "unit" : "mBar", "value" : ' $(echo $pressure*10 | bc -l) '}'
exit 0
Ausgabe:

>./pressure.sh

{ "kind" : "value", "unit" : "mBar", "value" : 957.620000000 }

Nachdem ein neues Skript erstellt ist, startet man den p4d mit

#service restart p4d

neu und aktiviert in Setup / IO Setup / Skripte den neu erschienenen Sensor.

Nach dem Speichern, steht der Sensor im Setup des Dashboards zur Verfügung.

### User
- Hier kann man neue Benutzer anlegen, löschen und deren Rechte verwalten. 

### Sensor Alerts
- E-Mail Benachrichtigungen anlegen: Adresse wird hier in Dezimal angegeben. Inhalt kann folgende Variablen enthalten: 
%time% für die Auslöseuhrzeit  
%title% für den im IO Setup angegebenen Sensornamen  
%value% für den Wert, den die angegebene Adresse zum Auslösezeitpunkt hatte.  
%weburl% für den Link des UI (kann im Reiter 'Setup' hinterlegt werden)  

### Baugruppen
- Gruppeneinteilung um MQTT Nachrichten zu gliedern. 

### Syslog
- Hier wird die Logdatei mit den letzten 150 Nachrichten angezeigt. Debugnachrichten können im Reiter 'Setup -> Allg. Konfiguration' unter 'Log Eloquence' an- und abwählen. 

## Webseiten-Probleme

### Schlechte Reaktionszeiten der Webseite

Es gibt immer mal wieder Meldungen zu nicht bedienbarer Webseite.

#### Beispiele

* Webseite reagiert so gut wie nicht mehr.
* Webseite wird erst gar nicht aufgebaut.
* Webseite wird regelmäßig (z.B. jede Minute) neu aufgebaut.
* Webseite zuckt regelmäßig (z.B. jede Minute). Sprich, sie ist meist kurz weg und dann wieder zu sehen.
* Die Seite "Charts" ist regelmäßig (z.B. jede Minute) ohne Inhalt.

#### Ursache eingrenzen

Um die Ursache für schlechte Reaktionszeiten der Webseite einzugrenzen, gibt es einen weiteren Log Level "LoopTimings".

Zur Fehlersuche bitte den Log Level "LoopTimings" aktivieren und prüfen.

* Im WebIF Log Level "LoopTimings" aktivieren und speichern:  
`Setup > Konfiguration > Daemon > Log Eloquence > LoopTimings`

* p4d.log im WebIF auswählen:  
`Setup > Syslog > System Log > p4d.log`

* Im p4d.log sind folgende Einträge mit "duration" relevant:

```text
2025-03-19T17:56:54.373601+01:00 froelingp4d85 p4d: duration 'loop total' was (7310ms)
2025-03-19T17:56:54.373492+01:00 froelingp4d85 p4d: duration 'afterUpdate' was (5664ms)
2025-03-19T17:56:54.373223+01:00 froelingp4d85 p4d: duration 'P4d::calcStateDuration (as part of afterUpdate)' was (3018ms)
2025-03-19T17:56:51.354549+01:00 froelingp4d85 p4d: duration 'P4d::updateErrors (as part of afterUpdate)' was (2645ms)
2025-03-19T17:56:48.708562+01:00 froelingp4d85 p4d: duration 'updateInputs' was (1ms)
2025-03-19T17:56:48.708109+01:00 froelingp4d85 p4d: duration 'storeSamples' was (139ms)
2025-03-19T17:56:48.568958+01:00 froelingp4d85 p4d: duration 'process' was (0ms)
2025-03-19T17:56:48.568840+01:00 froelingp4d85 p4d: duration 'updateScriptSensors' was (1ms)
2025-03-19T17:56:48.557257+01:00 froelingp4d85 p4d: duration 'updateSensors' was (1494ms)
2025-03-19T17:56:48.557048+01:00 froelingp4d85 p4d: duration 'P4d::updateSensors' was (1494ms)
2025-03-19T17:56:47.063938+01:00 froelingp4d85 p4d: duration 'updateWeather' was (0ms)
2025-03-19T17:56:47.063348+01:00 froelingp4d85 p4d: duration 'updateInputs' was (0ms)
```

Wenn 'loop total' größer als 5000ms (5 Sekunden) ist, dann läuft er in den Timeout.  
Im Beispiel ist 'loop total' 7310ms (also gut 7 Sekunden).

#### "LoopTimings"-Problem lösen

Um das Problem zu lösen, kann man den Timeout von default 4 Sekunden auf 10 Sekunden stellen.

Dazu in der Datei  
`/var/lib/p4d/main.js`  
den Default-Eintrag  
`var pingTimeoutMs = 4000;`  
auf  
`var pingTimeoutMs = 10000;`  
ändern.

* Ablauf für nicht Linux-Erfahrene:

```bash
# Datei "main.js" sichern/kopieren
sudo cp /var/lib/p4d/main.js /var/lib/p4d/main.js.orig
ls -lh  /var/lib/p4d
# Datei "main.js" editieren
sudo nano /var/lib/p4d/main.js
#
# Datei-Inhalt:
#----------
// var pingTimeoutMs = 4000;
var pingTimeoutMs = 10000;
#----------

# Dienst p4d – neu starten | Status anzeigen
sudo systemctl restart p4d
sudo systemctl status p4d

# Ggf. Log prüfen
sudo journalctl -u p4d -f
# Abbruch mit Ctrl+C
```

#### Aufzeichnungs-Intervall, Historie, Aggregation

Hier nochmals der Hinweis auf die Aggregation der Daten.
Es sollte die Auflösung der Daten auf 60 Sekunden für die letzten 365 Tage genügen, für alle älteren Daten reicht eine Auflösung von 15 oder sogar mehr Minuten.

* Im WebIF folgende Einstellungen prüfen und speichern:

```text
Setup > Konfiguration > Daemon
```

```text
Intervall der Aufzeichnung: 60
Historie [Tage]: 365
Aggregate Intervall der historisierten Daten [m]: 15
```

![Screenshot_2025-03-18_11-28-27](https://github.com/user-attachments/assets/b1c8a9e4-e173-4f80-8afe-69cd822f74da)

Grundsätzlich macht ein Intervall von unter 60 Sekunden wenig Sinn macht - so schnell ändern sich die Temperaturen auch nicht.
Auch hat der Intervall eine zweifache Auswirkung auf die Performance.
Zum einen kann er dazu führen, dass die Verarbeitung der Sensor-Daten nicht mehr endet (wenn er kleiner als 'loop total' ist).
Zum anderen werden die einzelnen Schritte durch die vielen Messwerte in der Tabelle auch deutlich langsamer - vor allem, wenn die Datenbank auf einem langsamen System wie dem Raspberry Pi betrieben wird.
