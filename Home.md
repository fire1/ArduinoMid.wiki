

This project is rebuild of on-board computer for Vauxhall/Opel vehicles 
 made  between 2000/2004 with gray(32 pin) MID plug.
In this project is used Mega2560 RV3 board.
The project sourcecode is based on Internet published information!

**BY USING THIS SOFTWARE, YOU ARE AGREEING TO BE BOUND BY THE FOLLOWING APPLE TERMS:**
* MIT license agreement
* Authors of the project are not responsible for any kind and damages!


## Schematics
   _Hardware is  in development..._
   
   **NOT YET TESTED VERSION!**
   
   * [PCB Shield Development Beta version](https://easyeda.com/fire1.a.zaprianov/MID2-a3445ff633e5483aa7c6525f325a687a)
   * [LCD Connections](https://easyeda.com/fire1.a.zaprianov/MID_LCD_240x64-eee21a1e00ac4a4da848eed4253e9cf7)


## Printable PCB
   
   [Donwload printable PCB layers](https://github.com/fire1/ArduinoMid/raw/master/PCB/amid-pcb.pdf)
   
   [Donwload component outlines](https://github.com/fire1/ArduinoMid/raw/master/PCB/amid-e.pdf)
        
        

## ArduinoMid supported features

* Multi screen support. For now 16x2 and 240x64.
* Engine RPMs.
* Vehicle speed in KMh RPMs.
* Display back-light works with dashboard lighting.
* Consumption for distance and instance [not tested well]
* Trip time and distance.
* Speed alarm City / Highway / Out-City
* Smart Speed alarm auto off/on
* Average speed braking and engine revolutions.
* Outside temperature [needs more tests / TODO inside temperature]
* Steering wheel buttons handler.
* Support Sony xPlod to vehicles steering wheel media buttons.
* Fuel gauge/switch support [analog detection from fuel switch].
* Car Inspection menu detects critical level for Oil, Window washer, Brake ware, voltage [Todo lamps, belt, and other ]
* Engine temperature.
* Power saving operation [factory Bord. Comp. have energy drain when engine is off ...]
* Check menu - based on worked time / distance [Todo]
* Brake pedal as button [Todo ]
* Resolving driving gears
* Sport mode [Todo ... luring ECU signal]
* Two fuel lines supported [For benzine & propane-butane ... ]
* [TODO] Breaking time detection
* [Adittional] Stopwatch menu
* [Adittional] Drag racing menu [Todo ... Gets best speed / time for 402 maters]
* [Adittional] From 0 to 100km [Todo ... Gets acceleration time from 0 to 100 kilometers]
* [Adittional] Trip distance/time save
* Block the ignition [hiddant code to detect owner of the car]
* Todo more ...