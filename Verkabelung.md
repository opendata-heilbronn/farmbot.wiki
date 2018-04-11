![](https://github.com/opendata-heilbronn/farmbot/blob/master/Dokumentation/Farmbot%20RAMPS%20Pinout.png)
## Endstops (Verkabelung und Position)
[Bilder von Farmbot Prototype mit makierung welcher Endstop wo]

|Endstopbezeichnung | Arduino Pin                         |
|:-----------------:|:--------- 
|XA                 |                 
|XB                 |        
|YA                 |
|YB                 |
|ZA                 |
|ZB                 |

## Motorbelegung (Festgelegt ?)
X-Achse  
Y-Achse  
Z-Achse

# UTM

|UTM Pin    |UTM Wire   | Angeschlossen an                  |  Verwendung           |
|:---------:|-----------|-----------------------------------|-----------------------|
|A          |RED        |  +5V                              |  Soil sensor          |                       
|B          |BLACK      |  Ground (0V)                      |  Ground               
|C          |GREEN      |  Pin D63 (A9) - Digital-In        |  Tool verification    
|D          |Yellow     |  Pin D59 (A5) - Analog-In         |  Soil sensor         
|E          |BLUE       |  Pin D64 (A10) - Digital-In       |  Anything you want    
|F          |GREY       |  Your choice                      |  Anything you want    
|G          |BROWN      |  Your choice                      |  Anything you want    
|H          |WHITE      |  Your choice                      |  Anything you want    
|I          |PURPLE     |  Your choice                      |  Anything you want    
|J          |PINK       |  Your choice                      |  Anything you want    
|K          |           |  Your choice                      |  Anything you want    
|L          |           |  Your choice                      |  Anything you want   
|1          | 1         |  Schlauch                         |  Vacumpumpe                     
|2          | 2         |  Schlauch                         |  Nicht genutzt
|3          | 3         |  Schlauch                         |  Wasserpumpe

![UTM](https://github.com/opendata-heilbronn/farmbot/blob/master/Dokumentation/UTM.jpg)

# Weitere Angeschlossene dinge 

|Arduino     |	is connected to	and used for                       
|:---------- |:-------------------------------
|D10(Mosfet) | Vacumpump
|D9(Mosfet)  | Wasserpumpe
|D8(Mosfet)  | nicht genutzt

## Raspberry Pi Versorgung

Da wir  kein zweites Netzteil für den Pi am Frambot verwenden haben wir uns für einen kleinen 2A Stepdown entschieden der Aus den 12V des Farmbot Netzteiles Die 5V für den Pi macht.

# Weitere Wichtige Pinouts
## RAMPS
![](http://domoticx.com/wp-content/uploads/RAMPS-Shield-1.4-overzicht-connectors.png)