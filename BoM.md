# Bill of Materials
This is highly dependent on configuration and needs, but here is a list of the items that I used for my controller.

## ESP

## Relays
- 5 [Solid State Relays](https://www.aliexpress.us/item/3256807110976398.html) - These can be controlled directly by the ESP's GPIO pins.  2 control the contactors for the pool pump, 1 controls the relay used for the actuator, 1 controls the relay for the heat pump, and 1 supplies power to the 24VAC transformer which powers the actuator
- 2 [DPDT Relays](https://www.aliexpress.us/item/3256804812321362.html) - I needed a SPDT relay for the actuator and a relay with dry contacts to turn the heat pump ON/OFF.  I also wanted them to be DIN mount, these fit the bill nicely.
- 1 [NO/NC Contactor](https://www.aliexpress.us/item/2251832485590219.html) - This controls the speed of the pump by supplying power to either the high input or the low input
- 1 [2NO Contactor](https://www.aliexpress.us/item/2251832485590219.html) - This controls the power to the pump.  When it is turned on, power flows out to the NO/NC contactor which then directs it to the appropriate input on the pump

## Sensors
- DS18B20
