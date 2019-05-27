## Hardware
Es ist aktuell ein TP-Link-Router mit OpenWRT auf der Buga im Einsatz.
Dieser soll folgende Aufgaben übernehmen:
- OpenVPN-Client für Zugriff auf CFHN-Dienste
- DNS-Server
- DHCP-Server
- WAN Load-Balance / Failover
- WLAN-AP für Mitglieder
- MAC-Export für Presence

## Internet
Alle vorhandenen Internetverbindungen werden per Failover / Load Balancer aggregiert, um Bandbreite und Uptime möglichst hoch zu halten.

### Buga-LTE
Von der BUGA ist ein LTE-Router incl. SIM-Karte im Einsatz.

### Mobilfunk
Als Notfall-Uplink ist aktuell ein LTE-Router mit O2 Free Vertrag im Einsatz (1MBit/s unbegrenzt), was aber knapp wird, sobald wir mehr als nur Sensordaten zu übertragen haben.

### Richtfunk
Aktueller Plan ist, eine Richtfunkstrecke aufzubauen. Zum direkten Sichtkontakt vom Cowo zum Buga-Container ist allerdings knapp der Neckarturm im Weg und es war daher nicht möglich, eine direkte Verbindung mit den Richtfunk-APs (Ubiquiti NanoStation AC loco) herzustellen. Es muss auf den Silos hinterm Buga-Gelände eine Relaisstation aufgebaut werden, der Uplink geht vorerst Richtung @crexodon, wegen des anstehenden Umzugs des CFHN.

## VPN
Es werden Dienste auf CFHN-Servern benötigt. Das passiert über einen VPN-Tunnel. Zugriff zwischen CFHN-Server, MSE, Cowo und Buga wird durch den VPN geroutet.

## IPs
Geräte, die direkt angesprochen werden sollen, bekommen feste IPs (bzw. im Idealfall per statischem DHCP-Lease), andere Geräte dynamisch per DHCP.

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
|192.168.11.1||TP-Link Router|SSH/22, HTTP/80, Prometheus/9100|
|192.168.11.10|buga-pi|Buga-Pi|SSH/22, Portainer/9000, Prometheus/9100|
|192.168.11.11||Solarregler TTL-Ethernet|HTTP/80, TCP-Serial/20108|
|192.168.11.12|buga-nuc|NUC|SSH/22, FarmBot/3000, Grafana/5000, InfluxDB-UI/8080, InfluxDB/8086, HomeAssistant/8123, Videowand-HTTP/8888, Portainer/9000, Prometheus/9100|
|192.168.11.13||MySensor Gateway|MQTT Client|
|192.168.11.20-26||Monitorwand||

## MAC-Export
Die verbundenen MAC-Addressen unter `/tmp/dhcp.leases` werden per Symlink in den Document Root gelinkt, um die aktuell verbundenen Geräte tracken zu können.

`ln -s /tmp/dhcp.leases /www/dhcp.txt`