* 5 pcs   - 5.1V Zener Diode 
* 4 pcs   - 1N4007 Diode (or other rectifier diode)
* 7 pcs   - 10K 	Ohm Resistor 
* 2 pcs   - 20K 	Ohm Resistor 
* 3 pcs   - 5.1k 	Ohm  Resistor 
* 5 pcs   - 150	Ohm Resistor (in scheme are 100R)
* 7 pcs   - 4.7K	Ohm  Resistor 
* 1 pcs   - 1	Ohm  Resistor 
* 2 pcs   - 220	Ohm  Resistor 
* 1 pcs   - LM7808 Linear Voltage Regulator
* 2 pcs   - 47uF 	Capacitor (from 24uF to 50 uF)
* 1 pcs   - 33uF	Capacitor (from 24uF to 50 uF)
* 3 pcs   - 33pF	Capacitor (from 22pF to 50 pF)
* 1 pcs   - 680uf 	Capacitor (from 400uf to 5000uf)
* 2 pcs   - SIP Read relay
* 2 pcs   - 40 Pin 2.54 mm Single Row Female Pin Header
* 10 pcs  - Single Row 40Pin 2.54mm Round Male Pin Header
* 200cm   - 1.27mm Spacing Pitch 40 Way 40Pin Dupont Flat
* [T6963](#T6963-LCD-240x64-5.2")   - Graphic LCD [supported] or other character type 
* 1 pcs   -  8Pin Socket DIP IC

# Extras

### Inside Temperature sens
This library supports the following devices :
* DS18B20
* DS18S20 - Please note there appears to be an issue with this series.
* DS1822
* DS1820
* MAX31820

_Temperature sensor must be connect thru wire to somewhere outside the dashboard.
More info at: https://github.com/milesburton/Arduino-Temperature-Control-Library_


###  Multifunction steering wheel

1 pcs -  8Pin Socket DIP IC

_ArduinoMID supports analog remote control. Since car audio variants are 
many and there is no common communication protocol, analog remote control 
may variate from MCP41050 (50k) to MCP41100 (100k)._

**Tested devices:**
* Sony XPlod is recommended MCP41050 [ Tested ]


### T6963 LCD 240x64 5.2" 

* In order to fit this type of screen in dashboard, you need to trim bottom edges.
![Trimmed lcd](images/t6963-trim-edge.png)

Recommended display: [White 240x64 Graphic LCD](https://www.ebay.com/itm/White-240x64-24064-Dots-Graphic-LCD-Module-Display-w-T6963-Controller-w-Tutorial/290998512246?hash=item43c0dcea76:g:QrUAAOxy3zNSjrpj)
