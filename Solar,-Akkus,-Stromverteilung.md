## Solar
### Panels
Auf das Dach des Buga-Containers wurden zwei 80W-Solarpanels montiert.
### Verdrahtung
Die Panels werden auf dem Dach direkt von den MC4-Steckern auf Speakon adaptiert (über Dioden parallel geschaltet wegen Max-Spannung des Ladereglers), um damit die Strecke zum Schaltschrank zu überbrücken.

[[[panel-verteiler.jpg]]](https://github.com/opendata-heilbronn/farmbot/wiki/panel-verteiler.jpg)

(Doppeldiode hinter den Kabeln versteckt)

### Laderegler
Der Laderegler ist ein Victron SmartSolar MPPT 100/15. Der Kommunikationsausgang wird über ein UART-to-Ethernet-Modul ins Netzwerk gebracht, um Statistiken dauerhaft aufzuzeichnen.

Auf dem Raspberry `buga-pi` läuft eine selbstgeschriebene .NET Core-Anwendung (siehe https://github.com/opendata-heilbronn/victron-data-adapter), die die Daten übers Netzwerk vom Solarladeregler abfragt und in eine InfluxDB auf dem `buga-nuc` schreibt. Diese werden dann für die BUGA selbst mit einer Grafana-Instanz auf dem `buga-nuc` visualisiert.

Außerdem werden die Daten per NodeJS-Script auch auf die CFHN-InfluxDB-Instanz synchronisiert um diese auch in unserer öffentlichen Grafana-Instanz anzeigen zu können (Link: https://grafana.cfhn.it/d/KzmSYXQik/solar).

## Akkus
Es wurden zwei 12V 45Ah und zwei 12V 65Ah Bleiakkus aufgestellt. ~Diese sind jeweils im Paar in Reihe geschaltet.~ Das Paar 65Ah-Akkus scheint durch die Ladeendspannung, ihr Alter oder die Zyklen vorzeitig den Dienst eingestellt zu haben (kaum Kapazität, hoher Innenwiderstand), weshalb diese aktuell nicht mehr angeschlossen sind.

## Stromverteilung 24V

### Netzteil
Zusätzlich zu den Bleiakkus wird ein Netzteil im Schaltschrank verbaut, um auch bei längeren Perioden ohne Sonne den Betrieb weiterführen zu können. Dieses wird über eine Diode auf den DC-Bus gekoppelt, falls die Akkus wegen Unterspannung getrennt werden, werden die Verbraucher über die Diode weiter vom Netzteil versorgt.

### Aktueller Aufbau (Stand 2019-05-27)

#### Stromlauf
```
Akkus -> Stromverteiler Akku -> Solarladeregler -> Doppeldiode -> Stromverteiler 24V-Bus
Netzteil -> Doppeldiode -> Stromverteiler 24V-Bus

Stromverteiler 24V-Bus -> LSS 50A -> Sammelschiene mit 12x B16 LSS
```

### Blockdiagramm (ursprüngliche Planung, wurde so nie umgesetzt)

[[[stromverteilung.png]]](https://github.com/opendata-heilbronn/farmbot/wiki/stromverteilung.png)

## Stromverteilung 230V

| Verbraucher | Phase | RCD | LSS |
|---|---|---|---|
| Licht | L3 | #5-#6 | B6 #? |
| Theke | L1 | #? | B16 #? |
| Steckdosen Seite Farmbot | L1 | #? | B16 #? |
| Steckdosen Seite Durchgang | L2 | #? | B16 #? |
| Rolltor | L3 | - | B16 #? |

### Relais Licht
| Licht | Relais | Farbe Schaltlitze |
|---|---|---|
| Seite Farmbot | #1 | ? |
| Seite Durchgang | #2 | ? |
| Theke | #? | ? |
| Videowand | #? | ? |

Schwarz: Gemeinsame Masse