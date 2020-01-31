# DRAFT #

(#TheTingsNetwork #Cayenne #Temperatur #Humidity #Arduino )

### TTN-Node for precise temperature and humidity measurements, with installed firmware. Easy configuring TTN-Credentials over Serial port with FTDI-Adapter###

# Introduction

I have built a TTN-Node (TheThingsNetwork) to measure temperature and humidity. The microcontroller is a ATmEGA 328P-AU and the radio for transmitt to the Network is a RFM95W. The Node comes with a suitable enclosure as you can see on the picture. You can find the Eagle-Files from the PCB  [here.](https://github.com/jossiTech/TTN-Node-P4/tree/master/Eagle-Files). 

I have written a Arduino-Sketch for the node with sends the temperature and humidity to the Things Network in Cayenne-Format, so you can easily continuy to process the values, e.g visualisation in Grafana. 
The sketch is generic, the configuration of the individuell TTN-config (DevEUI, AppEUI, AppKey) is quit simple by connecting the Node with an FTDI-Adapter to the PC.


# The Arduino Sketch / the Arduino IDE
TBD: Sketch-Description  

# The Hardware

###ISCP-Port 
###DIP-Switches
###Power
###FTDI-Port (link to buy); for configuring or upload new sketch (Arudino Duelmilanavo 328p)


# Visualize in cayenne
TBD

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
