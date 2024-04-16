# KNX_UP_Switch_Sensor_Display_Binary

## Functionality
* Color display for
  * date and time
  * BME280 sensor data (temperature, humidity, pressure)
  * extern sensor data (temperature, humidity, pressure)
  * state bars
  * up to 12 info screens (explaining button usage, or external measurements, ...)
  * display on/off according presence
* up to 12 touch buttons and up to 12 virtual buttons (long touch)
  * states can optionaly be used for presentation of external binary information
* 4 binary inputs
* 3 binary outputs (one as dry contact)


> [!NOTE]
> All functions are configurable via ETS and can be active in parallel

## FW Concept
In order to save as much time for the KNX loop, all functions are split into small tasks. These tasks are queued and handled one by one with each KNX loop cycle. 

Beneath the queue handling a time management is implemented allowing many simultaneous timers with a resolution of 100ms. This allows a flexible timing 
* of measuerments
* debouncing of inputs
* repeated sending of ComObjs
* recurring and on demand timer

