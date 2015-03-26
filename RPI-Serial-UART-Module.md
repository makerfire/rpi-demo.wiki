## Product Specification

![](https://github.com/makerfire/rpi-demo/blob/master/img/uart-0.png)

## Produce Overview

The Serial Por module is specifically designed for Raspberry Pi. The module use Maxim MAX232 chip and DB9 port. So the user don’t need to connect Dupont Line and that avoid wrong wiring. User can use this module to debug Raspberry Pi easily.

## Produce Features
* Maxim MAX232 on chip
* DB9 port


## Port
* Raspberry Pi connection port
* DB9 port


## Product Parameters
* Working voltage: 5V
* Two Drivers and Two Receivers
* Operates Up To 120 kbit/s
* Low Supply Current,8 mA Typical


## Typical Application：
* Interface Translation 
* Multidrop RS-232 Networks
* Low-Power Modems


## How to use
Just insert the module to Raspberry Pi, like the below picture：

![](https://github.com/makerfire/rpi-demo/blob/master/img/uart-1.jpg)

## More information
The MAX220–MAX249 family of line drivers/receivers is intended for all EIA/TIA-232E and V.28/V.24 communications interfaces, particularly applications where ±12V is not available.    These parts are especially useful in battery-powered systems, since their low-power shutdown mode reduces power dissipation to less than 5µW. The MAX225, MAX233, MAX235, and MAX245/MAX246/MAX247 use no external components and are recommended for applications where printed circuit board space is critical. 


## Schematic diagram

![](https://github.com/makerfire/rpi-demo/blob/master/img/uart-2.png)

More information please check

[http://www.maximintegrated.com/cn/products/interface/transceivers/MAX232.html](http://www.maximintegrated.com/cn/products/interface/transceivers/MAX232.html)

## Testbench
* Connect the module to the Raspberry Pi
* Open the corresponding port through Putty
* Power up the Raspberry Pi, if the terminal print the boot information the module is OK!