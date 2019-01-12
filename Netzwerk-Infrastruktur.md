## Hardware
Es ist aktuell ein TP-Link-Router mit OpenWRT auf der Buga im Einsatz.
Dieser soll folgende Aufgaben übernehmen:
- OpenVPN-Client für Zugriff auf Cowo-Dienste
- DNS-Server
- DHCP-Server
- WAN Load-Balance / Failover
- WLAN-AP für Mitglieder

## Internet
Der Plan ist, alle vorhandenen Internetverbindungen per Failover / Load Balancer zu aggregieren um Bandbreite und Uptime möglichst hoch zu halten.

### Buga-WLAN
Während der Laufzeit der Buga wird es voraussichtlich WLAN vor Ort geben. Sicherheit (getrenntes verschlüsseltes Netz für Aussteller?), Ausfallsicherheit und Bandbreite sind aber unklar.

### UMTS
Als Notfall-Uplink ist aktuell ein UMTS-Stick mit O2 Free Vertrag im Einsatz (1MBit/s unbegrenzt), was aber knapp wird, sobald wir mehr als nur Sensordaten zu übertragen haben.

### Richtfunk
Aktueller Plan ist, eine Richtfunkstrecke zum Cowo aufzubauen. Zum direkten Sichtkontakt vom Cowo zum Buga-Container ist allerdings knapp der Neckarturm im Weg und es war daher nicht möglich, eine direkte Verbindung mit den Richtfunk-APs (Ubiquiti NanoStation AC loco) herzustellen. Eventuell muss auf den Silos hinterm Buga-Gelände eine Relaisstation aufgebaut werden.

## VPN
Es werden voraussichtlich Dienste auf Servern im Cowo benötigt. Das soll über einen VPN-Tunnel passieren. Damit Gäste im Cowo nicht in kritischen Buga-Komponenten herumwühlen können, sollten nur bestimmte Server per Firewall vom Cowo-Netz ins Buga-Netz geroutet werden.

## IPs
Geräte, die direkt angesprochen werden sollen, bekommen feste IPs, andere Geräte per DHCP.

IP-Range auf der Buga ist `192.168.11.0/24`.

### Ranges:
| Range | Usage |
| --- | --- |
| 192.168.11.1-9 | Netzwerkinfrastruktur (Router, Switches, ...) |
| 192.168.11.10-49 | General-Purpose statisch |
| 192.168.11.50-254 | General-Purpose DHCP |

### Feste IPs:
| IP | Hostname | Gerät | Services |
|---|---|---|---|
|192.168.11.1||TP-Link Router|HTTP/80, SSH/22|
|192.168.11.10|buga-pi|Buga-Pi|SSH/22, Influx/8086, Influx-Management/8080, HASS/8123, NodeRED/9000|
|192.168.11.11||Solarregler TTL-Ethernet|HTTP/80, TCP-Serial/20108|