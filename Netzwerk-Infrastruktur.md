## Hardware
Es ist aktuell ein TP-Link-Router mit OpenWRT auf der Buga im Einsatz.
Dieser soll folgende Aufgaben übernehmen:
- OpenVPN-Client für Zugriff auf Cowo-Dienste
- DNS-Server
- DHCP-Server
- WAN Load-Balance / Failover
- WLAN-AP für Mitglieder
- MAC-Export für Presence

## Internet
Der Plan ist, alle vorhandenen Internetverbindungen per Failover / Load Balancer zu aggregieren um Bandbreite und Uptime möglichst hoch zu halten.

### Buga-WLAN
Während der Laufzeit der Buga wird es voraussichtlich WLAN vor Ort geben. Sicherheit (getrenntes verschlüsseltes Netz für Aussteller?), Ausfallsicherheit und Bandbreite sind aber unklar.

### Mobilfunk
Als Notfall-Uplink ist aktuell ein LTE-Router mit O2 Free Vertrag im Einsatz (1MBit/s unbegrenzt), was aber knapp wird, sobald wir mehr als nur Sensordaten zu übertragen haben.

### Richtfunk
Aktueller Plan ist, eine Richtfunkstrecke aufzubauen. Zum direkten Sichtkontakt vom Cowo zum Buga-Container ist allerdings knapp der Neckarturm im Weg und es war daher nicht möglich, eine direkte Verbindung mit den Richtfunk-APs (Ubiquiti NanoStation AC loco) herzustellen. Es muss auf den Silos hinterm Buga-Gelände eine Relaisstation aufgebaut werden, der Uplink geht vorerst Richtung @crexodon, wegen des anstehenden Umzugs des CFHN

## VPN
Es werden Dienste auf Servern im Cowo benötigt. Das passiert über einen VPN-Tunnel. Zugriff zwischen Cowo und Buga wird transparent durch den VPN geroutet.

## IPs
Geräte, die direkt angesprochen werden sollen, bekommen feste IPs (bzw. im Idealfall per statischem DHCP-Lease), andere Geräte automatisch per DHCP.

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
|192.168.11.12||NUC||
|192.168.11.13||MySensor Gateway|MQTT Client|
|192.168.11.20-26||Monitorwand||

## MAC-Export
Die verbundenen MAC-Addressen unter `/tmp/dhcp.leases` werden per Symlink in den Document Root gelinkt.

`ln -s /tmp/dhcp.leases /www/dhcp.txt`