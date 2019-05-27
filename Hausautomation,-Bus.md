## Steuerung
Auf dem `buga-nuc` ist eine HomeAssistant-Instanz installiert, mit der man die Komponenten steuern kann. Dort sind auch Tasks eingerichtet, um die Videowand und die Theke automatisch morgens ein- und abends auszuschalten.

## Blockschaltbild
[[[Hausautomation_Blockschaltbild.png]]](https://github.com/opendata-heilbronn/farmbot/wiki/Hausautomation_Blockschaltbild.png)

### Aktueller Stand (2019-05-27)
Bisher in Betrieb genommen:
* Ethernet-Gateway
* IO-Modul
    * Theke
    * Videowand
    * 2x Licht

## RS485-Bus
Die Geräte auf dem RS485-Bus kommunizieren per MySensors auf 9600 Baud

| Gerät | Aufgabe | Node-ID |
|---|---|---|
| Ethernet-Gateway | Ethernet | 0 |
| Rolltor | Rolltor auf/ab | 1 |
| IO-Modul | Taster, Licht, Pumpen, Ventile, 4..20mA-Sensor | 2 |
