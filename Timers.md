This page documentation on the use of Timer Functions within SUBLIBinal.

# Please Refer to the links below to the relevant information.

### Important Structures:
* [[Timer_Config|Timers#timer_config]]

### Enumerations:
* Timer_Type
* Clock_Divider

### Functions available:
* 


## Timer_Config

Definition:
```C
    typedef struct TIMER_CONFIG {
        Timer_Type which_timer; 
        uint frequency;
        uint pbclk;
        void (*callback); 
        boolean enabled; 
    }Timer_Config; 
```

