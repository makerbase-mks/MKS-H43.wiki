# Filiment runout configuration
In fact, just finish the configration on Marlin firmware, when the filiment has runout on printing, MKS H43 will stop the printer nozzle to a fixed position, and there will be a material interruption prompt on the screen.

So just config the common options on Marlin firmware source, find the DGUSDisplayDef.h file:
* Enable the material break detection:

`#define DGUS_MKS_RUNOUT_SENSOR`

* Set the filiment runout detection pin in the configuration item (Note: the filiment runout detection pin depends on The motherboard used is configured), eg:

`#define MT_DET_1_PIN P1_23`

* Set the filiment runout detection level in the configuration item (false or true), eg:
 #define MT_DET_PIN_INVERTING false