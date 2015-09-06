#Timers
This page contains information about the implementation of timers using the SUBLIBinal Timers peripheral library. Please use the following links to read more about the different parts of timer functionality.
### Timers:
* [[Structures|Timers#structures]]
* [[Enumerations|Timers#enumerations]]
* [[Functions|Timers#functions]]

### What are timers?
Timers are devices within the microcontroller that use the internal clock on the microcontroller to measure time. A timer is typically set to finish its count, for example, every second. When the second has passed, an interrupt service routine is called and certain code is executed. Timers are typically used for clocking events that need to occur repeatedly and at normal intervals, such as querying external devices. Timers can also be used for generating wave forms using the output compare module. SUBLIBinal implements this through the [[PWM peripheral library|PWMS]]. Timers are one of the most fundamental and easy to use peripherals within the microcontroller.

