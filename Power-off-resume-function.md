MKS H43 supports power-off-resume function, you need to config the Marlin source:

Configuration_adv.h file:

`#define POWER_LOSS_RECOVERY`

`#define PLR_ENABLED_DEFAULT true`
