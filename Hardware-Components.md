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
* 100cm   - 1.27mm Spacing Pitch 40 Way 40Pin Dupont Flat
* [T6963](#T6963-LCD-240x64)   - Graphic LCD [supported] or other character type 
* 1 pcs   -  8Pin Socket DIP IC


## Dom component export: 
_Components exported from PCB scheme_ 

|№	|Name	        |Pcs|   Scheme name                     |   Datasheet       | 
|---|---------------|---|-----------------------------------|--------------------|
|1	|Arduino	    | 1 |   MEGA2560                        |	|
|2	|LM7808	        | 1 |   U1                              |[LM7808](https://store.comet.bg/download-file.php?id=7360)     |
|3	|1R	            | 1 |   R2                              | |
|4	|1N4007	        | 4 |   D1,D2,D6,D7                     |[1N4007](https://store.comet.bg/download-file.php?id=15634)    |
|5	|20K	        | 3 |   R1,R3,R33                       | |
|8	|4.7K	        | 4 |   R5,R7,R8,R9                     | |
|9	|33pF	        | 3 |   C2,C3,C1                        | |
|10	|33uF(47uF)     | 2 |   C4,C5                           | |
|11	|5.1K	        | 2 |   R10,R11                         | |
|12	|100R	        | 7 |   R12,R13,R16,R17,R18,R29,R32     | |
|13	|10k	        | 8 |   R14,R15,R25,R30,R31,R34,R4,R6   | |
|14	|DS18B20+	    | 1 |   U3                              | |
|15	|SIP-1A05(MD-5) | 2 |   K1,K2,K3                        |[Read-Relay](https://store.comet.bg/download-file.php?id=556)  | 
|16	|4.7k	        | 3 |   R19,R21,R26                     | |
|17	|5.2k	        | 1 |   R20                             | |
|18	|33uF	        | 1 |   C6                              |[33uF 16V](https://store.comet.bg/download-file.php?id=10106)  | 
|19	|Pin-Header	    | 1 |   P3                              | |
|20	|MPC41050	    | 1 |   U2                              | |
|21	|220R	        | 1 |   R22                             | |
|22	|2k	            | 2 |   R23,R24                         | |
|23	|Pin-Header	    | 1 |   J1                              | |
|24	|MID-pin Header | 1 |   P1                              | |
|25	|680uF+         | 1 |   C7                              | |
|26	|1N4733A(1N5231)| 5 |   D10,D5,D8,D9,D3                 |[1N4733](https://store.comet.bg/download-file.php?id=2266)      |
|27	|0R	            | 2 |   R27,R28                         | |
|28	|100nF	        | 1 |   C8                              | |
|29	|BUZZER 	    | 1 |   SG1                             |[PB0927PQ](https://store.comet.bg/download-file.php?id=4376)    |
|31	|1000uf	        | 2 |   C9,C10                          | |
|32	|100uf	        | 1 |   100uf                           | |


# Extras

### Inside Temperature sens
This library supports the following devices :
* DS18B20
* DS18S20 - Please note there appears to be an issue with this series.
* DS1822
* DS1820
* MAX31820

Use shielded headphones wire to mount thermometer  in desired place.

_Temperature sensor must be connect thru wire to somewhere outside the dashboard.
More info at: https://github.com/milesburton/Arduino-Temperature-Control-Library_


###  Multifunction steering wheel

1 pcs -  8Pin Socket DIP IC

_ArduinoMID supports analog remote control. Since car audio variants are 
many and there is no common communication protocol, analog remote control 
may variate from MCP41050 (50k) to MCP41100 (100k)._

**Tested devices:**
* Sony XPlod is recommended MCP41050 [ Tested ]


### T6963 LCD 240x64

* In order to fit this type of screen in dashboard, you need to trim bottom edges.
![Trimmed lcd](images/t6963-trim-edge.png)

Recommended display: [White 240x64 Graphic LCD](https://www.ebay.com/itm/White-240x64-24064-Dots-Graphic-LCD-Module-Display-w-T6963-Controller-w-Tutorial/290998512246?hash=item43c0dcea76:g:QrUAAOxy3zNSjrpj)
