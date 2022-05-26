# Flashing the ESP
The ESP32 was flashed with the [TinyGS firmware](https://github.com/G4lile0/tinyGS/wiki/Quick-Start) and configured with the MQTT credentials, wifi credentials, etc as shown on the [TinyGS configuration page](https://github.com/G4lile0/tinyGS/wiki/Ground-Station-configuration)

The default firmware isn't compatible with the E32-400M30S and needs to be modified in order to use the full 1W transmitting power. 

While the software can be modified before uploading using Platformio, it was easier to just give the station a software update over the air using the [modified file](https://github.com/PyCubed-Mini/GroundStationTinyGS/tree/main/Software) through the TinyGS configuration dashboard.  
**IMPORTANT NOTE: This means that the software of the ground station should NOT be updated to any newer software versions without them also being modified as it would disable the transmitting abilities of the GS**

note: This file and was provided by Juan from the TinyGS Telegram Server

# Operating the GS
The GS can be operated through the TinyGS portal. It can be manually tuned to these settings for our satellite boards.
![Screenshot 2022-05-23 at 1 58 37 PM](https://user-images.githubusercontent.com/105458846/170347845-cf853d5b-6af5-492f-8e68-72ab28c1c57a.png)

# Transmitting from the GS to the Sat
The satellite can transmit text, binary or hex to the satellite from the TinyGS portal. However, the RMF9X circuit python library running on the satellite requires a 4 byte header. And will ignore the first 4 bytes of the transmission. 