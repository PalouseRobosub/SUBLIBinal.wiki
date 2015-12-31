# Timer Structures
This page contains information about the structures used when working with microcontroller timers.
Please use the list to navigate to the structure you would like to read about
### Structures:
* [[Timer_Config|Timer-Structures#timer_config]]

---

### Timer_Config

**Definition:**
```C
    typedef struct TIMER_CONFIG {
        Timer_Type which_timer; 
        float frequency;
        uint pbclk;
        void (*callback); 
        boolean enabled; 
    }Timer_Config; 
```
The `Timer_Config` structure is made up of 5 different parameters and is used for defining the characteristics of a timer. 

**Parameters:** 
* [[Timer_Type|Timer-Enumerations#timer_type]] _which_timer_:  The `which_timer` parameter describes which timer the structure is to be associated with.
* float _frequency_:  The `frequency` parameter should specify the desired frequency that a timer should interrupt at
* [[uint|SUBLIBinal-Definitions#uint]] _pbclk_:  the `pbclk` parameter contains the frequency of the peripheral bus clock. This is used to accurately determine timer frequency
* void *_callback_:  The `callback` parameter is the function callback for the timer interrupt service routine. For more information, please refer to the [[Callback Information|Important-Library-Features#the-callback-function]]
* [[boolean|SUBLIBinal-Enumerations#boolean]] _enabled_: This parameter specifies whether the timer should be enabled upon initialization. This can be either `TRUE` or `FALSE`
  
_[[top|Timer-Structures]]_
  