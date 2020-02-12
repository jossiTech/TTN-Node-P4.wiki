# TTN-Node P4     This is still DRAFT!! 
# LoRaWAN The Things Network Node TTN (easy to config)

(#TheThingsNetwork Node #Temperatur #Humidity #DHT22 #Generic Sketch #Easy configuration #Arduino #Cayenne #InfluxDB #Grafana #Node Red)

You can purchase the node on [Tindie](https://www.tindie.com/products/19287/)

### TTN-Node for precise temperature and humidity measurements, with pre-installed firmware. Easy configuring of the TTN-Credentials (DevEUI, AppEUI and AppKey) over PC-USB with FTDI-Adapter###

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/JT-P4_open_enclosure.JPG)

# Introduction

I built a TTN-Node (TheThingsNetwork-Node) to measure temperature and humidity with a precise DHT22-Sensor. The used microcontroller is a ATmEGA 328P-AU and the LoRa-Transceiver for transmitting to the Network is a RFM95W. The Node comes with a suitable enclosure as you can see in the picture. 

I wrote an Arduino-Sketch for the node which sends the temperature and humidity to the Things Network in Cayenne-Format, so you can easily continuy to process the values, e.g visualisation in Grafana.
The sketch is generic, the configuration of the individual TTN-config (DevEUI, AppEUI, AppKey) is quit simple by connecting the Node with an FTDI-Adapter to the PC.

# The Hardware 
The board was desined with Autodesk Eagle, you will find the Eagle-files [here.](https://github.com/jossiTech/TTN-Node-P4/tree/master/Eagle-files), also a PDF from the Schematic and the board-layout.

If you open the enclosure you see the PCB with the compontents shown in the picture.

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/JT-P4-Hardware.jpg)

## Power:
Use the Micro-USB-Port for powering the node. This port is only for power, no connection to the microcontroller over this port is possible, use instead the FTDI-Port.

## FTDI-Port: 
If you want to use the build-in firmware and want to configure your TTN-Node with the credentials (DevEUI, AppEUI and AppKey), you must use an FTDI-Adapter (USB to serial) and connect it to the FTDI-Port as shown in the picture. You can use the build in Serial Monitor from the Arduino IDE (boardsetting in Arduino IDE: "Arudino Duelmilanavo 328p"). If you don´t own a FTDI-Adapter, you can buy one for less money. Just google for it. 
Important: Use one which you can configure to use 3.3V and use this setting when connecting to the TTN-Node.

## ISCP-Port:
If you want to burn another bootloader you find a ISCP-Port on the PCB. If you use the ISCP-Port first you must change the default setting of the two DIP-Switches.

Using ISCP: Put the 3 switches from S2 (left) to "On" and the 3 switches from S1to (right)  "off"
Normal Operating: Put the 3 switches from S1 (right) to "On", and the 3 switches from S2 (left) to "off"

# Configure the Node 

Create a device in "The Things Netowork"-Console. Use OTAA, not ABP. 

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/OTTA-Config.JPG)

Then confiugure to use cayenne-LPP dataformat. This is the format the node will send, it is much easier to process the data in this format.

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/LPP-cayenne.JPG)

Open the enclosure of the node with the 2 screws (without this the FTDI-Adapter will not fit). Use a FTDI-Connector to configure DevEUI, APPEUI and APPkey in the Node. It is important to tell the FTDI-Adapter to operate at 3.3V. This is usally done by a Jumper on the Adapter.
Then connect the FTDI-Adapter with USB to a PC and plug it on the FTDI-Adapter on the board. Use the right direction as shown in the picture. Don´t plug the USB-Power from the Node, it get´s the necessary power from the FTDI-Adapter.

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/JT-P4-openFTDI.JPG)

The easiest way to configure the board is to open the serial monitor from the arduino IDE as shown in the picture. Choose the right port in the menue  TOOLS / Port. 

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/Arduino-SerPort.jpg)

Then you can open a serial monitor if you choose TOOLS / Serial Monitor. Be sure that you configure the monitor to 9600 bit/sec. 

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/JT-P4SerMonitor.JPG)

Push the reset-button on the Node. Then hopefully a message will appear on the Serial Monitor. You have 10 seconds to press "C" for configure and <ENTER>. Then you can copy / paste the DevEUI, APPEUI and AppKey from TheThingsNetwork Console. Take advice that you use LSB for DevEUi and DevAPP and MSB for AppKey as shown in the picture.

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/JT-P4-ConfigureOTAA.JPG)

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/TTN-Data.JPG)

# Visualize in cayenne 

You can easily visualize your data in "myDevices Cayenne". Of course you need an account in [https://cayenne.mydevices.com](https://cayenne.mydevices.com). For visualizing you only need the DEVEUI of the Device.
As a prerequisite you must add the "mydevices-Integration" in the TTN-Console. There is a tab "Integrations" in the Applications section. There you must choose "MyDevices." In the field "access-key" choose "default key".

![JT-P4](https://github.com/jossiTech/TTN-Node-P4/blob/master/images/TTN-myDevices-Integration.JPG)


Then you must register your TTN-Device the myDevices Cayenne Dashboard:

* Log in your myDevice Cayenne Dashboard
* click "Add new..."
* Choose "Device/Widget"
* Choose "LoRa"
* Choose "The Things Network"
* Choose "Cayenne LPP"

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/CayenneSettings.JPG)

In the settings page..
* choose a name for the device
* Give the DeviceEUI (you find it in the TTN-Console under the Device overview)
* Click "Add Device"

Then be patient. When the first data drops in, the fields get visible and the values refresh.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Cayenne_example.JPG)

# NodeRed, Influx, Grafana

Another ****very nice**** alternative is to use NodeRed, InfluxDB and Grafana to visualize your Data. Here is a screenshoot of Grafana.

![JT-P2](https://github.com/jossiTech/TTN-Node-P2/blob/master/images/Grafana.JPG)
This is a screenshoot of a Grafana Dahboard monitoring 4 different temperatures.

***
To achieve this I installed Node Red, InfluxDB and Grafana in Docker Containers.
A how-to Guide can be found [here](https://www.thethingsnetwork.org/labs/story/store-and-visualize-data-using-influxdb-and-grafana)
***
