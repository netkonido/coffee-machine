# Coffee Machine Upgrade Plan

Plan to modify the existing coffee machine to give it smart capabilities

## Additional Features

- LCD screen
- Real Time Clock
- Time Delay Start
- Current Temperature Display
- Loaded Status Display
- Automatic Turnoff
- WiFi Connectivity

## General Description

Visually, the add-on will consist of a separate or integrated screen combined with a rotary encoder for manual control.
Internally the 5V power supply is hooked into the mains line, which powers the microcontroller, the screen and the relay.
A sensing wire through an isolator circuit is used to montitor the position of the main control knob on the coffee machine.
The wire for the heating element is interrupted by the relay.
Using the integrated wifi capabilities of the ESP, a website is hosted on the local network to control the machine remotely.

## Required Components

- 5V power supply
- Wemos D1 mini (ESP8266)
- Character LCD
- Relay for heater toggle
- Thermistor
- Rotary encoder for manual control
- RTC module
- Speaker or Buzzer

## Design Considerations

### Relay Current Calculation

The coffe machine has a rated power of **750 Watts**.
All power is assumed to be consumed by the heating element, which is a resistive load, thus the circuit has a **power factor of 1**. Mains voltage is assumed to be **240VAC**.
>750W/(240VAC*1) = 3.125A

Using a **5A rated relay** is sufficient, and results in a **safety margin of 1.6**

### Component Compatibilities

The ESP has a maximum voltage of 3.3V, but the Wemos board has a regulator allowing the use of 5V throughout the system.

The coil voltage of the relay is 5V, requiring a level shifter to operate it. The use of an NPN transistor as a low-side switch is sufficient.

The Wemos board has an internal voltage divider for the ADC of the ESP, and a 3.3V output, the thermistor can be connected to these pins in order to measure the resistance and temperature. A calibration function is required to set the correct temperature.

The votage required by the lcd screen is currently unknown, most likely 5V. Level shifters are required for control signals or an other method needs to be used. (control module with I2C)

The RTC Module can operate at 3.3V.

### Automatic Thermistor Calibration

When boiling water, the temperature of the vessel does not exceed 100C until all water has boiled away. Using this property, and knowing the approximate resistance value it is possible to accurately set the temperature at 100C when the water is at its boiling point (temperature stops increasing)

### Automatic Turnoff Function

By detecting when the water reaches its boiling point, and monitoring when the temperature rises above it, we can conclude that all the water has boiled away. If the measured temperature rises above a preset point, we can automatically turn the heater off.

### Automatic Time Setting

If the device is connected to the internet NTP can be used to acquire the exact time. From this, we can update the time stored in the RTC module to reflect the actual time.

## Method Of Operation

By default, the character LCD displays the status of the machine.

~~~sample
              coffee prepared     no coffee prepared

             |----------------|    |----------------|
connected    |  16:34   22°C  |    |  16:34   22°C  |
to Wifi      |[WiFi n]  Loaded|    |[WiFi na]  Empty|
             |----------------|    |----------------|

             |----------------|    |----------------|
No WiFi      |  16:34   22°C  |    |  16:34   22°C  |
connection   |No Wifi   Loaded|    |No Wifi    Empty|
             |----------------|    |----------------|
~~~

### Main Menu

By pressing on the rotary encoder, the user can enter the menu

Menu points in order:

- Brew / Stop
- Set/Unset Loaded Status
- WiFi Settings
- Set Time (automatic/manual)
- Display Settings
- Menu Timeout
- Exit

If no input is given in the menu for a set amount of seconds, the menu will exit 
