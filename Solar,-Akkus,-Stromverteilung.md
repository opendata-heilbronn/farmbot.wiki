## Solar
### Panels
Auf das Dach des Buga-Containers werden zwei 80W-Solarpanels montiert.
### Verdrahtung
Die Panels werden auf dem Dach direkt von den MC4-Steckern auf Speakon adaptiert (mit Dioden parallel geschaltet wegen Max-Spannung des Ladereglers), um damit die Strecke zum Schaltschrank zu überbrücken.

[[panel-verteiler.jpg]]

### Laderegler
Der Laderegler ist ein Victron SmartSolar MPPT 100/15. Der Kommunikationsausgang wird über ein UART-to-Ethernet-Modul ins Netzwerk gebracht, um Statistiken dauerhaft aufzuzeichnen.

## Akkus
Es werden zwei 12V 45Ah Bleiakkus aufgestellt.

## Stromverteilung

### Licht
Phase L3
RCD 5-6
Finder Relais 1  ContsinerSeite Theke Gelbe Ader +
Finder Relais 2 Contsiner Seite Durchgang Weiße Ader +
Schwarz Gemeinsame Maße

### Theke
L1
Sicherung B16 Platz 10

### Steckdosen

####Seite Theke
L1
Sicherung B16

#### Seite Durchgang
L2 
Sicherung B16

### Rolltor

L3 
ohne RCD


### Netzteil
Zusätzlich zu den Bleiakkus wird ein Netzteil im Schaltschrank verbaut, um auch bei längeren Perioden ohne Sonne den Betrieb weiter führen können. Dieses wird über eine Diode auf den 12V-Bus (nach dem Trennrelais) gekoppelt, falls die Akkus wegen Unterspannung getrennt werden, werden die Verbraucher über die Diode weiter vom Netzteil versorgt.

### Blockdiagramm

[[[stromverteilung.png]]](https://github.com/opendata-heilbronn/farmbot/wiki/stromverteilung.png)

