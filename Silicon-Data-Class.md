The SiliconData class is designed to store data from silicon detectors used in K600 coincidence experiments. The basic purpose of the this class is to take ADC and TDC information from the main part of the analyser, to look for front-back ADC and TDC coincidences, and to then store accepted events in a flexible manner.

To enable SiliconData, you must first make sure that SiliconData is enabled in f-plane.c, as well as the parts of the sort code which deal with the relevant detector system. To do this, you must find the lines in f-plane.c which read:

     #define _SILICONDATA 
     #define _MMM
     #define _W1

and ensure that these lines are uncommented or commented out as required.

The first of these directives, _SILICONDATA, enables the SiliconData class, _MMM and _W1 enable the MMM and W1 silicon detector sorting algorithms respectively.

Having set these values, the other main change to make is to set the channel mapping for the silicon detectors in the config (.cfg) file. This is quite straightforward and the methodology for this is set out inside the config.cfg file.