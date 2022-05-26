# Overview
The ground station is based on the [TinyGS](https://github.com/G4lile0/tinyGS/wiki) platform. This means any hardware that is compatible with TinyGS will work in the same way. 


# Hardware
The following hardware was used
1. ESP32 development board
2. .96" OLED Display 
3. [E32-400M30S](https://www.ebyte.com/en/product-view-news.html?id=1624) 1W LoRa module
4. [E32-900M30S](https://www.ebyte.com/en/product-view-news.html?id=1515) 1W LoRa module (This is for the 915Mhz Station. Everything for this station is the same except the LoRa Module)
5. 1k&ohm; resistors 
6. [M2 Egg beater Antenna](https://www.dxengineering.com/parts/msq-eb432rk70cm)

note: The pinout on the silkscreen did not match the pinout shown in the [datasheet](https://www.ebyte.com/en/downpdf.aspx?id=1624). Through the [TinyGS telegram group](https://t.me/joinchat/DmYSElZahiJGwHX6jCzB3Q) I found out that the pinout on the datasheet is actually the correct one. They were also very helpful with other software related issues. 

# Schematic 
<img src="https://user-images.githubusercontent.com/105458846/170147732-6224d6e5-2fa8-4303-b873-fefa7730095c.png" width=75% height=75%>


The diagram below clarifies the discrepancies between the pinout on the silkscreen and datasheet.  
(This image was provided by Juan from the TinyGS Telegram Group)

![Schematic diagram with pictures](https://user-images.githubusercontent.com/105458846/170147790-aa0f92f7-8721-4a44-ad39-d63a27087c9a.jpg)

# PCB
A PCB was designed and manufactured for the ground station. The KiCAD files can be found [here](https://github.com/PyCubed-Mini/GroundStationTinyGS/tree/main/TinyGS_PCB/test_project)

![TinyGS PCB design](https://user-images.githubusercontent.com/105458846/170148558-f64edc12-7387-48e7-91f8-e64bea1df6e7.png)

# Antenna
An [Eggbeater Antenna from M2](https://www.dxengineering.com/parts/msq-eb432rk70cm) was used for the 433Mhz Station

<img src="https://static.dxengineering.com/global/images/prod/xlarge/msq-eb432rk70cm_xl.jpg" width=25% height=25%>

# Weatherproofing

