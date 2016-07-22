# Advanced Seeeduino Stalker v2.3 Example
The following example program uses a combination of more features of the LoRaAt library and the Seeeduino Stalker.

## Snippets
This section takes an in-depth look at some of the snippets of code used in this example program.

### Seeduino DS3231 RTC
The real time clock no only provides more dynamic data to test with, it also helps keep track for the LoRa session age, as seen in the next section.

**Reading from EEPROM**
The Arduino has three types of memory, one of which is EEPROM. EEPROM it's an older technology to implement re-writable non-volatile memory. It's normally used to store settings and other parameters between resets. See http://playground.arduino.cc/Code/EEPROM-Flash for more.

In the snippet below the data is read form EEPROM,
```C++
  EEPROM.get(1,loraSessionStart);                //Check the Arduino EEPROM for a saved time-stamp
```

The EEPROM is used to keep track of the LoRaWAN session age. The session age is used to choose when the Arduino needs to join or rejoin the network.

**Reading the RTC and writing to EEPROM**
The Seeeduino Stalker v2.3 comes with DS3231 which is a highly accurate I²C-Integrated RTC/TCXO/Crystal

The snippet below executes when the Arduino successfully joins the LoRa network. It gets the time and stores that in EEPROM so it is maintained across reboots.
```C++
    loraSessionStart = RTC.now();
    EEPROM.put(1,loraSessionStart);
```

### Join or Restore?
With the combined ability of the:
* mDot to save and restore sessions.
* Seeeduino to track real time.
* Arduino/Seeeduino to store session start times across reboots.

This example can either restore a session on power up or start/join a new session.

A new session is started if there isn't a restored session, or if the restored session exceeds a set age. 

In the snippet below the mDot method to restore a session is called, the session start time is retrieved from EEPROM. Then based on the session information and session start time either the join command is called, or the program continues using the restored session information.
```C++
  mdot.restoreLoraSession();                     //Restore any saved session on mDot

  EEPROM.get(1,loraSessionStart);                //Check the Arduino EEPROM for a saved time-stamp

  //If we have a blank session key, or an old session key, rejoin the LoRa network
  if ((mdot.networkSessionKey == "00.00.00.00.00.00.00.00.00.00.00.00.00.00.00.00") || ((RTC.now().get() - loraSessionStart.get() > MAX_SESSION_AGE))) {
    do {
      responseCode = mdot.join();
      delay(10000);
    } while (responseCode != 0);

    loraSessionStart = RTC.now();
    EEPROM.put(1,loraSessionStart);
  }
~~~

### Sending too much?
The library can only buffer so much, and the LoRaWAN protocol as payload size limits. This combination poses a dynamic limit on the max size of your message.

The sendPairs( ) method performs a few steps to get your message back to the Altoview server
1. The formatted set of key:value pairs in converted to JSON
1. The JSON is fragmented.
  * Fragmentation allows the message to fit within the mDot transmit data rate.
1. A group of fragments is passed to the send( ) command.
  * mDot transmit data rate permitting multiple fragments may fit within a send payload.

This process involving formatting and fragmenting the message causes the buffer usage to expand. The proportion of expansion is a factor of the individual key and data lengths. The longer the keys and data the less expansion will be a factor. The shorter the keys and data the higher the expansion rate will be. However short and meaningful keys are best. Messaged sizes less than 70 characters are recommended.

**What happens if the message expands past the buffer size?**
The library handles this by repeatedly dropping the last key:value until the message fits.

In this example this case is intentionally created, the generate pairs might look like this:

`"Temp RTC:26.50,Temp ATmega:29.25,Loop Count:313,Year:2000,Month:1,Day:1,Hour:3,Min:48,Sec:51"`

This is _just_ less than the buffer size, but when expanded into JSON the last key:value pair is always dropped. As the data takes up more character the second last key value pair gets dropped, until something like this is left:

`"{"Temp RTC":26.50,"Temp ATmega":28.43,"Loop Count":325,"Year":2000,"Month":1,"Day":1,"Hour":3}"`

Which gets fragmented and sent.

## Example Code

```C++
/*
 This is an example program written for the Seeeduino Stalker v2.3 and 
 uses the Multitech mDOT LoRa module running the Australian compatible AT
 enabled firmware.
 
 This program,
  * Checks for saved sessions.
  * Joins the LoRa Network if:
    * There is no saved session, or
    * The saved session is too old.
  * Sends example data:
    * Temperature from the DS3231,
    * Temperature from the ATmega382p,
    * The loop count, and
    * Time from the DS3231
*/

/*--------------------------------------------------------------------------------------
  Includes
  --------------------------------------------------------------------------------------*/
#include <LoRaAT.h>                              //Include LoRa AT library
#include <EEPROM.h>
#include <Wire.h>
#include "DS3231.h"                              //http://www.seeedstudio.com/wiki/Seeeduino_Stalker_v2.3#Real_Time_Clock_.28RTC.29_Related
                                                 //https://github.com/bpg/DS3231

/*--------------------------------------------------------------------------------------
  Definitions
  --------------------------------------------------------------------------------------*/
LoRaAT mdot;                                     //Instantiate a LoRaAT object
DS3231 RTC;                                      //Create the DS3231 object

const uint32_t MAX_SESSION_AGE = 345600;         //Max session age allowed in seconds. e.g. 4 days => 4*24*60*60 = 345600
DateTime loraSessionStart;                       //Time the LoRa session began

/*--- setup() --------------------------------------------------------------------------
  Called by the Arduino framework once, before the main loop begins.

  In the setup() routine:
   - Opens serial communication with MDOT
  --------------------------------------------------------------------------------------*/
void setup() {
  int responseCode;                              //Response of mDot commands
  
  mdot.begin(38400);                             //Opens serial comms with MDOT
  Wire.begin();
  RTC.begin();

  mdot.restoreLoraSession();                     //Restore any saved session on mDot

  EEPROM.get(1,loraSessionStart);                //Check the Arduino EEPROM for a saved time-stamp

  //If we have a blank session key, or an old session key, rejoin the LoRa network
  if ((mdot.networkSessionKey == "00.00.00.00.00.00.00.00.00.00.00.00.00.00.00.00") || ((RTC.now().get() - loraSessionStart.get() > MAX_SESSION_AGE))) {
    do {
      responseCode = mdot.join();
      delay(10000);
    } while (responseCode != 0);

    loraSessionStart = RTC.now();
    EEPROM.put(1,loraSessionStart);
  }
}

/*--- loop() ---------------------------------------------------------------------------
  Main loop called by the Arduino framework
  --------------------------------------------------------------------------------------*/
int loopNum = 0;
void loop() {
  int responseCode;                              //Response code from the mdot
  String testMessage = "";                       //Message to be built and sent
  
  DateTime now = RTC.now();                      //get the current date-time

  //If we have an old session key, rejoin the LoRa network
  if (now.get() - loraSessionStart.get() > MAX_SESSION_AGE) {
    do {
      responseCode = mdot.join();
      delay(10000);
    } while (responseCode != 0);
  
    loraSessionStart = RTC.now();
    EEPROM.put(1,loraSessionStart);
  }
  
  //Build the message to send:
  String rtcTemp = F("Temp RTC:");
  testMessage = rtcTemp;
  RTC.convertTemperature();                      //Convert current RTC temperature into registers
  testMessage += RTC.getTemperature();

  String atTemp = F(",Temp ATmega:");
  testMessage += atTemp;
  testMessage += GetTemp();                      //Get the temperature from the ATmega
  
  String count = F(",Loop Count:");
  testMessage += count;
  testMessage += loopNum;

  String Year = F(",Year:");
  testMessage += Year;
  testMessage += now.year();
  
  String Month = F(",Month:");
  testMessage += Month;
  testMessage += now.month();
  
  String Day = F(",Day:");
  testMessage += Day;
  testMessage += now.date();

  String Hour = F(",Hour:");
  testMessage += Hour;
  testMessage += now.hour();
  
  String Min = F(",Min:");
  testMessage += Min;
  testMessage += now.minute();
  
  String Sec = F(",Sec:");
  testMessage += Sec;
  testMessage += now.second();

  responseCode = mdot.sendPairs(testMessage);

  delay(120000);
  loopNum++;
}

/*--- GetTemp() ------------------------------------------------------------------------
  Most new AVR chips (used in the Arduino) have an internal temperature sensor. It is not
  often used, since it is not accurate.

  For more information see: http://playground.arduino.cc/Main/InternalTemperatureSensor

  This function returns the temperature in degrees Celsius.
  --------------------------------------------------------------------------------------*/
double GetTemp(void) {
  unsigned int wADC;
  double t;

  // The internal temperature has to be used
  // with the internal reference of 1.1V.
  // Channel 8 can not be selected with
  // the analogRead function yet.

  // Set the internal reference and mux.
  ADMUX = (_BV(REFS1) | _BV(REFS0) | _BV(MUX3));
  ADCSRA |= _BV(ADEN);  // enable the ADC

  delay(20);            // wait for voltages to become stable.

  ADCSRA |= _BV(ADSC);  // Start the ADC

  // Detect end-of-conversion
  while (bit_is_set(ADCSRA,ADSC));

  // Reading register "ADCW" takes care of how to read ADCL and ADCH.
  wADC = ADCW;

  // The offset of 324.31 could be wrong. It is just an indication.
  t = (wADC - 324.31 ) / 1.22;

  // The returned temperature is in degrees Celsius.
  return (t);
}
```