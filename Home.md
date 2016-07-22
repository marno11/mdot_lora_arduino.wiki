1. <a href="#what">What Is LoRa & LoRaWAN?</a>
1. <a href="#purpose">What Is LoRaAT For?</a>

<a name="what" />
## What Is LoRa & LoRaWAN?

**LoRa** stands for Long Range Radio. It is the wireless technology mainly targeted for M2M and IoT networks.

**LoRaWAN** is a media access control (MAC) layer protocol designed for large-scale public networks with a single operator. It is built using Semtech's LoRa modulation scheme.

LoRaWAN network architecture is typically laid out in a star-of-stars topology in which **gateways** are a transparent bridge relaying messages between **end-devices** (**nodes**) and a central network **server** in the back-end. Multitech mDot's are one such end node, and Altoview maintains LoRaWAN gateways and back-end servers.

End nodes must issue join requests to start a session with LoRaWAN gateways.
Back and servers must have end nodes be registered to parse the data.

For an in-depth look at what LoRa is, see the LoRa Alliance web page: https://www.lora-alliance.org/What-Is-LoRa/Technology

<a name="purpose" />
## What Is LoRaAT For?

**LoRaAT** is an Arduino **LoRa**WAN **AT** library. The library is designed to do the following:

+ Interface with a Multitech mDot LoRa module using AT commands.
+ Set and get settings of the mDot.
+ Join LoRaWAN.
+ Send data packets over the network.
+ Build and fragment packets based on user data and available LoRaWAN data rate.
  + _Note: This is designed for use with the AltoView server, using these features may not work for other applications_.