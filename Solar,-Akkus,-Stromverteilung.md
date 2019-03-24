## Solar
### Panels
Auf das Dach des Buga-Containers wurden zwei 80W-Solarpanels montiert.
### Verdrahtung
Die Panels werden auf dem Dach direkt von den MC4-Steckern auf Speakon adaptiert (über Dioden parallel geschaltet wegen Max-Spannung des Ladereglers), um damit die Strecke zum Schaltschrank zu überbrücken.

[[[panel-verteiler.jpg]]](https://github.com/opendata-heilbronn/farmbot/wiki/panel-verteiler.jpg)

(Doppeldiode hinter den Kabeln versteckt)

### Laderegler
Der Laderegler ist ein Victron SmartSolar MPPT 100/15. Der Kommunikationsausgang wird über ein UART-to-Ethernet-Modul ins Netzwerk gebracht, um Statistiken dauerhaft aufzuzeichnen.

## Akkus
Es wurden zwei 12V 45Ah und zwei 12V 65Ah Bleiakkus aufgestellt. Diese sind jeweils im Paar in Reihe geschaltet.

## Stromverteilung 24V

### Aktueller Aufbau (Stand 2019-03-24)

#### Stromlauf
Akkus -> Stromverteiler 10mm² -> Solarladeregler -> Stromverteiler 10mm² -> LSS 50A -> Sammelschiene mit 12x B16 LSS

### Netzteil
Zusätzlich zu den Bleiakkus wird ein Netzteil im Schaltschrank verbaut, um auch bei längeren Perioden ohne Sonne den Betrieb weiterführen zu können. Dieses wird über eine Diode auf den DC-Bus gekoppelt, falls die Akkus wegen Unterspannung getrennt werden, werden die Verbraucher über die Diode weiter vom Netzteil versorgt.

### Blockdiagramm (ursprüngliche Planung)

[[[stromverteilung.png]]](https://github.com/opendata-heilbronn/farmbot/wiki/stromverteilung.png)



## Stromverteilung 230V

| Verbraucher | Phase | RCD | LSS |
|---|---|---|---|
| Licht | L3 | #5-#6 | B16 #? |
| Theke | L1 | #? | B16 #? |
| Steckdosen Seite Farmbot | L1 | #? | B16 #? |
| Steckdosen Seite Durchgang | L2 | #? | B16 #? |
| Rolltor | L3 | - | B16 #? |

### Relais Licht
| Licht | Relais | Farbe Schaltlitze |
|---|---|---|
| Seite Farmbot | #1 | Gelb |
| Seite Durchgang | #2 | Weiß |

Schwarz: Gemeinsame Masse