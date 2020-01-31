# DRAFT #

(#TheTingsNetwork #Cayenne #Temperatur #Humidity #Arduino )

### TTN-Node for precise temperature and humidity measurements, with installed firmware. Easy configuring TTN-Credentials over Serial port with FTDI-Adapter#

# Introduction

I have built a TTN-Node bringing 4x 1-Wire-Channels to screw-terminals. I personally connect 4x 18B20 Temperature-sensors to visualize the diffrent temperatures of my heating system, i messure the inlet temperature, the return temperature, the temperatur oft the hot water tank, the outside temperature and the humidity in the heating room.

There is also a connector to plug in a cheap DHT11-Sensor, so you can measure the humidity (and temperature of course) near to the enclosure.

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/picture.jpg)
From Breadboard to boxed PCB...

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Cayenne_Grafana_example.JPG)
Visualizing with Cayenne or Grafana

I don´t want this on a breadboard so i have designed a little PCB that fits in a suitable enclosure as you can see on the picture. You can find the EAGLE-Files [here.](https://github.com/jossiTech/TTN-Node-P2/tree/master/Eagle-Files) 

The node consist of an Arduino Pro Micro (3.3V) and a RFM95W Radio to communicate with „The Things Network.“ The RFM95W-Radio-Model use 3.3 Volt, so when using the 3.3 Volt Version of the Arduino Pro Micro no level shifting is necessary.
 
You find the suitable enclosure for the PCB by searching for "strabubox 524"
I have ordered a few PCBs from [Eurocircuits](https://www.eurocircuits.com/) and a few sets of components of my favorite chinese distributer. If you´re interested in the PCB or the PCB with the components and the enclosure you can find it on [Tindie.](https://www.tindie.com/stores/jossitech/)

[Here](https://github.com/jossiTech/TTN-Node-P2/tree/master/code) you can find the sketch that work fine for the board, feel free to use and modify it for your needs.

I descirbed HERE (add LINK) a straightforward way to visualize 4 temperatures and the humidity on Cayenne.




# Build it with a breadboard

## Required:
* Breadboard
* Arduino Pro Micro 3.3V
* RFM95W with soldered wires (RFM95W don‘t fit basically on a breadboard)
* Anntenna soldered on RFM95W (don‘t power up without connnected antenna.
* One or more 18B20 Temperature-Sensors
* 4.7k Resistor für each Sensor (connect DATA with VCC)
* Suitable 5V Power Supply

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/breadboard.JPG)

If you use a breadboard make the following connections:


        RFM95W	==>	Arduino Pro Micro 3.3V
        =========================================

        DIO0	==>	D2

        DIO1	==>	D6

        DEO2	==>	D7

        NSS		==>	D10

        SCK		==>	SCK (ISCP) 15

        MOSI	==>	MOSI (ISCP) 16

        MISO	==>	MISO (ISCP) 14



If you connect the components in this way the LMIC-Part in the Arduino-Sketch should be like this :


         const lmic_pinmap lmic_pins = {

           .nss = 10,

           .rxtx = LMIC_UNUSED_PIN,

           .rst = 9,

           .dio = {2, 6, 7},};


        static osjob_t sendjob;


* Connect the VCC-Pins from the Sensors to the VCC-PIN from the • Arduino Pro Micro.
* Connect GND from the Sensors to GND from the Arduino
* Connect DATA Temp1 to Arduino A3
* Connect DATA Temp2 to Arduino A4
* Connect DATA TEMP3 to Arduino A8
* Connect DATA Temp4 to Arduino A9
* Optional connect the DATA-PIN from a DHT11 to Arduino A0, GND to GND and VCC
from DHT11 to Arduino VCC.


# Using a PCB

## Required:
* Ready to solder PCB [(Tindie)](https://www.tindie.com/products/jossitech/lorawan-the-things-network-node-4-channels/)
* Arduino Pro Micro 3.3V ([(Example Distribution)](https://www.aliexpress.com/item/Free-Shipping-New-Pro-Micro-for-arduino-ATmega32U4-5V-16MHz-Module-with-2-row-pin-header/1871481789.html?ws_ab_test=searchweb0_0,searchweb201602_6_10065_10068_10547_319_317_10548_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_35,ppcSwitch_0&algo_expid=890fa0d2-9b45-438b-8f1c-1766114ff951-0&algo_pvid=890fa0d2-9b45-438b-8f1c-1766114ff951&transAbTest=ae803_4)
* RFM95W
* Antenna with SMA-Connector
* Enclosure strabubox 154

Simple solder the components on the right position of the board.
The positions are labeled, it is not difficult.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/JT-P2-Sensors.JPG)

Please note: You will find an area on the board with is labeld as optional. This can be used to connect a Relais with a transistor as a driver. If you use this, the Relais is triggered with the Port A1 of the Arduino.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/JT-P2-Sensors-USB-Antenna-closed_b.JPG)

# Connect the Sensors

On a 1-Wire Bus you can basically connect serveral 1-Wire-Devices. On the PCB 4 connectors are available for connect 4 1-Wire-Busses. Because of the identification of the different sensors it might be a good idea to connect only one Device to each bus, in most cases the possibility to connect 4 devices is enough.

18B20-Temperature-Devices are available with 1-3 meters of connection cable. Typically they have 3 wires: VCC, GND and DATA. On the PCB the connectors have labels, so it is easy to connect.

Breadboard:
If you connect the wires directly to a breadboard, connect the DATA-PINS to A3, A4, A7 and A8. The provided sketch expect the sensors on this pins. Please spend the used DATA-Pins a 4.7k Resistor to VCC. (see Shematic LINK)

# Configure TTN
I presume you have a valid account in  "The Things Network." 
* Login and go to https://console.thethingsnetwork.org/applications 
* click add application.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/add_application.JPG)

* fill with proper values
* click "add applicaton", you will see the Application overview

* on the Application overview click "Integrations"
* click "add integration" and choose "Cayenne"

    _just see, that they have change the point to "myDevices", just choose this instead of "Cayenne", rest is the same..._
![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/cayenne_integration.JPG)
* Process ID is "cayenne"
* Access Key is "default"
* click "Add integration"

* Click "Payload formats"
![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/payload_format.JPG)
* Choose "Cayenne LPP" for the payload format
* click "save"

* under your new created Application click "Devices"
* click "register device"
![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/register_device.JPG)
* you must give a well defined Device ID in lowercase
* Device EUI and APP KEY will generated automatically
* click "register"

# The Arduino Sketch / the Arduino IDE

Here you can find a Arduino Sketch ([LINK](https://github.com/jossiTech/TTN-Node-P2/blob/master/code/JossiTec-P2_DHT11_v1.ino)). You should verify that you have installed the nessesary libraries in your Arduino IDE Environment:
* lmic.h
* hal/hal.h
* CayenneLPP.h
* OneWire.h
* DallasTemperature.h
* DHT.h

Perhaps it is nessesary to add "https://adafruit.github.io/arduino-board-index/package_adafruit_index.json" under "Additional boards manager URL´s" in "File / Preferences" and then install the package "Adafruit AVR Boards" under Tools / Board... / Boardmanager. Then you must select the board "Adafruit Feather 32U4" under "Tools / Boards"

In the header of the sketch you must replace three values with the values of your configurtion, you find them in "Device Overwiev" in the TTN Console:
* DEVICE EUI in lsb-Format
* Application EUI in lsb-Format
* App-Key in msb-Format

Attention!
The USB-Typ-B Connector on the PCB-Board only supplies the cuircuit with power. So for uploading the sketch please disconnect the Typ-B-Connector and only connect your PC to the Micro-USB-Connector on the Arduino Pro Micro.

# Visualize in cayenne

Of course you need an account in cayenne.mydevices.com. For visualize you only need the DEVEUI of the Device. 
Steps for register your device

* click "Add new..."
* Choose "Device/Widget"
* Choose "LoRa"
* Choose "The Things Network"
* Choose "Cayenne LPP"
 
![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Cayenne_settings.JPG)

In the settings page..
* choose a name for the device
* Give the DeviceEUI (you find it in the TTN-Console under the Device overview)
* Click "Add Device" 

Then be patient. When the first data drops in, the fields get visible and the values refresh.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Cayenne_example.JPG)

# NodeRed, Influx, Grafana

Another ****very nice**** alternative is to use NodeRed, InfluxDB and Grafana to visualize your Data. Here is a screenshoot of Grafana.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Grafana.JPG)
This is a screenshoot of a Grafana Dahboard monitoring 4 diffrent Temperatures.

***
To achieve this I have installed Node Red, InfluxDB and Grafana in Docker Containers.
Please give me a hint, if you´re interested in a Lab Story how to realize this….
***
