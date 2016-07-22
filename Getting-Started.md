## Pre-requisites
- Make sure the mDot serial port is configured to match the baud rate specified in `begin(<baud-rate>)` methods.
  1. `AT+IPR 38400` to change the BR to 38400 in this example.
  2. `AT&W` to save the changes.
- This library only supports Arduino boards with an AVR or SAM processors.

## How to use
- Clone the project to a preferred folder.
- Copy the **LoRaAT** folder to your `C:\Users\{user}\Documents\Arduino\libraries` directory which the Arduino IDE will access for it's libraries.
- Either Start a new project
  - Include the library in your project. `#include <LoRaAT.h>`
  - Instantiate the mDot object. `LoRaAT mdot;`
  - In the `setup()` loop, initialize the instance. `mdot.begin();`
  - Now you can use `join()`, `sendPairs()`, etc.
- Or, begin using an example.

### begin( )
This method beings serial communication with the mDot, and sets some default settings in it.

### join( )
This method sends a join request to the LoRa server.

### sendPairs( )
This method accepts a comma separated key-value pair in the form of a `String` or `array of chars`.

example:
`Temp1:26.00,Temp2:22.70,RH%:59,Moral%:100`

## Loop Count
The simplest use of LoRaAT is as follows:

```C++
/*
  This is an example program writen for the Seeeduino Stalker v2.3 to use the Multitech
  MDOT LoRa module running the Australian compatable AT enabled firmware. To send data
  to the Altoview server.

  This program,
   - Joins the LoRa Network
   - Sends loop count
*/

/*--------------------------------------------------------------------------------------
  Includes
  --------------------------------------------------------------------------------------*/
#include <LoRaAT.h>                              //1. Include LoRaAT libraray

/*--------------------------------------------------------------------------------------
  Definitions
  --------------------------------------------------------------------------------------*/
LoRaAT mdot;                                     //2. Create a LoRaAT object

/*--- setup() --------------------------------------------------------------------------
  Called by the Arduino framework once, before the main loop begins.

  In the setup() routine:
   - Opens serial communication with MDOT
   - Joins a network
  --------------------------------------------------------------------------------------*/
void setup() {
  mdot.begin();                                  //3. Begin/Setup the mDot

  mdot.join();                                   //4. Join the LoRa network
}

/*--- loop() ---------------------------------------------------------------------------
  Main loop called by the Arduino framework
  --------------------------------------------------------------------------------------*/
int loopNum = 0;
void loop() {

  mdot.sendPairs("L:" + String(loopNum++));      //5. Send data to Altoview

  delay(120000);
}
```

In this most basic example; no error checking is performed.

More examples and information can be found in the How To Use section.