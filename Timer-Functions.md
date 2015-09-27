# Functions
This page contains information about the functions used within the timer peripheral library of SUBLIBinal. Please use the following list to read more about individual timer functions available.

### Timer Functions:
* [[initialize_Timer|Timer-Functions#initialize_timer]]
* [[disable_Timer|Timer-Functions#disable_timer]]
* [[enable_Timer|Timer-Functions#enable_timer]]
* [[update_period_Timer|Timer-Functions#update_period_timer]]
* [[update_frequency_Timer|Timer-Functions#update_frequency_timer]]
* [[update_divider_Timer|Timer-Functions#update_divider_timer]]   

---   

### initialize_Timer
**Prototype**  
`Error initialize_Timer(Timer_Config config);`  

**Description**:  
This function will initialize a timer. The function will attempt to generate appropriate dividers and periods to acquire the provided frequency. If the function can not achieve the required frequency, it will set parameters to as close as it can to the defined frequency. That is, if a frequency is supplied that is beyond the capabilities of the timer, it will be set for the maximum divider and the maximum period.  

**Parameters**:  
* _config_:  `config` is a `Timer_Config` structure that has been filled out with all relevant parameters. All parameters should be filled out, with the exception of the callback function, which is optional.

**Return**:   
This function may return an error code. The only error codes that this function may return will be 'ERR_TIMER_FREQ_UNATTAINABLE'. This code will be thrown when a frequency is specified that the timer can not achieve (this will occur if the frequency is too low). If this error occurs, the library will assign the divider to 256 and the period to 65535 (maximum period). Otherwise, this function will return 'ERR_NO_ERR' on successful completion.

  
_[[top|Timer-Functions]]_
  ---
### disable_Timer
**Prototype**  
`void disable_Timer(Timer_Config config);`  

**Description**:  
This function will disable a timer and its associated interrupts. The current TIMER value is not reset.

**Parameters**:  
* _config_:  `config` is a `Timer_Config` structure that has been filled out. The only parameter that must strictly be filled out for this function is the `which_timer` parameter so that the function can properly disable the correct timer.

  
  
_[[top|Timer-Functions]]_
  ---
### enable_Timer
**Prototype**  
`void enable_Timer(Timer_Config config);`  

**Description**:  
This function will enable a timer and its associated interrupt. The interrupt is only activated if the callback function parameter is not `NULL`.

**Parameters**:  
* _config_:  `config` is a `Timer_Config` structure that has been filled out. The only parameter that must strictly be filled out for this function is the `which_timer` parameter so that the function can properly disable the correct timer.

  
  
_[[top|Timer-Functions]]_
  ---
### update_period_Timer
**Prototype**  
`Error update_period_Timer(Timer_Config config, int period);`

**Description**:  
This function updates the period of a timer. This function will only touch the period register of a timer and will not change the divider or the enable of the timer. This function will also reset the current value in the timer register to avoid problems associated with timer overflow.

**Parameters**:  
* _config_:  `config` is a `Timer_Config` structure that has been filled out. The only parameter that must strictly be filled out for this function is the `which_timer` parameter so that the function can properly disable the correct timer.
* _period_:  The `period` parameter should be an integer that you would like the timer period to be set to.

**Return**:   
This function may return the error code 'ERR_INVALID_PERIOD' if the supplied period parameter exceeds 65535 or falls below 1. Any value outside of these ranges is considered an invalid period value. Otherwise, the function will return 'ERR_NO_ERR'.
  
  
_[[top|Timer-Functions]]_
  ---
### update_frequency_Timer
**Prototype**  
`Error update_frequency_Timer(Timer_Config config, float frequency);`  

**Description**:  
This function will manually update the frequency of the supplied timer. Both the divider and the period of the timer will be changed. The calculation that `update_frequency_Timer` completes to determine divider and period is identical to that used by the `initialize_Timer` function, and behavior will be identical. The TIMER value will also be reset to 0 to avoid issues associated with timer overflow.

**Parameters**:
* _config_:  `config` is a `Timer_Config` structure that has been filled out. The only parameter that must strictly be filled out for this function is the `which_timer` parameter so that the function can properly disable the correct timer.
* _frequency_:  The `frequency` parameter is a value that the specified timer should be set to interrupt at. 

**Return**:   
This function may return an error code. The only error codes that this function may return will be 'ERR_TIMER_FREQ_UNATTAINABLE'. This code will be thrown when a frequency is specified that the timer can not achieve (this will occur if the frequency is too low). If this error occurs, the library will assign the divider to 256 and the period to 65535 (maximum period). Otherwise, this function will return 'ERR_NO_ERR' on successful completion.
  
  
_[[top|Timer-Functions]]_
 ---
  
### update_divider_Timer
**Prototype**:  
`Error update_divider_Timer(Timer_Config config, Clock_Divider div);`

**Description**:  
The `update_divider_Timer` function will simply update the timer divider associated with the configuration parameter. This function will not modify the period register or the current TIMER value.

**Parameters**:  
* _config_:  `config` is a `Timer_Config` structure that has been filled out. The only parameter that must strictly be filled out for this function is the `which_timer` parameter so that the function can properly disable the correct timer.
* _div_:  The `div` parameter is used to specify what the divider should be. Please note, if you are specifying a new divider for `Timer_1`, it will automatically upgrade to the closest divider available for timer 1. That is, if you attempt to update to `Div_2`, it will instead update to `Div_8`.

**Return**:   
This function may return the error code 'ERR_INVALID_DIVIDER' if a divider is specified for timer_1 that timer_1 can not achieve. Timer 1 may only accept dividers of Div_1, Div_8, Div_64, or Div_256. Any other divider will cause an error. Otherwise, this function will return 'ERR_NO_ERR'.

_[[top|Timer-Functions]]_