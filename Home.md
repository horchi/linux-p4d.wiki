## Welcome to the linux-p4d wiki

***

## Frequently asked Questions

**1. Was mache ich vor eine Support-Anfrage im Holzheizer-Forum oder einem Issue bei github**
  - lesen dieser FAQ
  - lesen des README https://github.com/horchi/linux-p4d/blob/master/README.md
  - prüfen auf Fehlermeldungen des p4d im syslog
  - prüfen auf Fehlermeldungen an der Browser Konsole

**2. Die Darstellung im Browser ist nicht richtig formatiert, Farben und Icons fehlen**
  - hilft ein Reload der Seite mit STRG-SHIFT-r 
  - ist der Link /var/lib/p4/stylesheet.css vorhanden?
    Wenn nicht diesen manuell anlegen: `ln -s /var/lib/p4/stylesheet-dark.css /var/lib/p4/stylesheet.css` und Seite neu laden
  - Browser Cache löschen
  - da es zu Problemen mit den Internet Explorer kommen kann wird empfohlen, den Chrome- oder Firefox- Browser zu nutzen

**3. Wie installiere ich den p4d**
  - Die einfachste Möglichkeit ist das fertige für den Raspberry Pi gebaute Debian (Raspbian Buster) Package zu verwenden.
  - Hierzu muss nur Raspbian Buster auf eine SD Karte geflasht, diese gebootet und das Package nach dieser Anleitung installiert werden[https://github.com/horchi/linux-p4d#install](install), fertig.


