# Basics

## FW
This application is based on
* KNX stack from Thelsing
* KAENX-Creator from thewhobox
* some small parts from OGM-common

The OGM-common project was used to learn a bit about platformIO and completely stripped down the the minimal basics needed.
This process is not completed yet and still contains parts (e.g. regaring HW and controllers - which will not be supported ...) which have to be removed or adapted.


## HW
The device is based on 
* OpenKNX UP1 (https://github.com/OpenKNX/OpenKNX/wiki/OpenKNX-UP1)
* an own extension board for UP1
* a touch panel with BME280 sensor and space for a LCD modul
* a 1.44" LCD color display (128 x 128 pixel)