# Basics

## FW
This application is based on
* KNX stack from Thelsing
* KAENX-Creator from thewhobox
* some small parts from OGM-common
* a time managment library
* a queue managment library

The OGM-common project was used to learn a bit about openKNX and platformIO and was then completely stripped down to the minimal basics needed.
This process is not completed yet and still contains parts (e.g. regaring HW and controller definitions - which will not be supported ...). These parts will be removed or adapted after finalizing the first release of the device.





***

## HW
The device is based on 
* OpenKNX UP1 (https://github.com/OpenKNX/OpenKNX/wiki/OpenKNX-UP1)
* an own extension board for UP1
* a touch panel with BME280 sensor and space for a LCD modul
* a 1.44" LCD color display (128 x 128 pixel)