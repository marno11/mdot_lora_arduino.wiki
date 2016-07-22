1. <a href="#what">What Is LoRa & LoRaWAN?</a>
1. <a href="#purpose">What Is LoRaAT For?</a>

<a name="what" />
## What Is LoRa & LoRaWAN?

**LoRa** stands for Long Range Radio. It is the wireless technology mainly targeted for M2M and IoT networks.

**LoRaWAN** is a media access control (MAC) layer protocol designed for large-scale public networks with a single operator. It is built using Semtech's LoRa modulation scheme.

<a name="purpose" />
## What Is LoRaAT For?

**LoRaAT** is an Arduino **LoRa**WAN **AT** library. The library is designed to do the following:

+ Interface with a Multitech mDot LoRa module using AT commands.
+ Set and get settings of the mDot.
+ Join LoRa networks.
+ Send data packets over the network.
+ Build and fragmentize packets based on user data and available LoRa data rate.
  + _Note: This is designed for use with the AltoView server, using these features may not work for other applications_.