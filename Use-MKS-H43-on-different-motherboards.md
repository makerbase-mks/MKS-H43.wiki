## MKS GEN_L V2.1
Connection: 
```
   MKS GEN_L V2.1 EXP1/EXP2 ------- MKS H43 Apdator-A ---------MKS H43
```   
Marlin Configuration:

Configuration.h: 
```
#define SERIAL_PORT 0
#define DGUS_LCD_UI_MKS
```
 Configuration_adv.h:
```
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 2
```
 
## MKS Robin E3 V1.1
Connection: 
```
   MKS Robin E3 V1.1 PA2 PA3 ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h: 
```
#define SERIAL_PORT 1
#define DGUS_LCD_UI_MKS 
```
Configuration_adv.h:
```                    
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 2
```

## MKS SGEN_L V1.0 /SKR V1.3
Connection: 
```
MKS SGEN_L V1.0 /SKR V1.3 AUX ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h: 
```
#define SERIAL_PORT -1
```
Configuration_adv.h:
```                      
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 0
```
## Robin E3P V2.0
Connection: 
```
Robin E3P V2.0 PA2 PA3 ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h: 
```
#define SERIAL_PORT 1
```
Configuration_adv.h:
```    
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 2
//#define SDCARD_CONNECTION ONBOARD //Note: need to be blocked in pin file 
```

## MKS SGEN_L V2.0
Connection: 
```
MKS SGEN_L V2.0 AUX ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h:   
```
#define SERIAL_PORT -1
```
Configuration_adv.h:
``` 
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 0
```
## MKS ROBIN NANO V1.2/ V2.0
Connection: 
```
MKS ROBIN NANO V1.2/ V2.0 serial port under the wifi module (need to solder header) ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h:   
```   
#define SERIAL_PORT 3
```
Configuration_adv.h:
```
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 1
```
## Creality3D V1.1.4
Connection: 
```
Creality3D V1.1.4 EXP1 ------- MKS H43 Apdator-B ---------MKS H43
```
Marlin Configuration:

Configuration.h:   
```   
#define SERIAL_PORT 0
```
Configuration_adv.h:
```
#if HAS_DGUS_LCD
#define LCD_SERIAL_PORT 1
```