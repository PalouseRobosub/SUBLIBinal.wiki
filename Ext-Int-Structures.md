# External Interrupt Structures
This page contains information about the internal structures used for external interrupt configuration. Please refer to the following links to be redirected to the appropriate documentation.

### Structures:
* [[Interrupt_Config|Ext-Int-Structures#interrupt-config]]

---

### Interrupt Config
**Definition**

```C
    typedef struct INTERRUPT_CONFIG{
        Interrupt extInt;
        Pin pin;
        Polarity polarity;
        boolean enable;
        Resistor resistor;
        void *callback;
    } Interrupt_Config;
```
The `Interrupt_Config` structure is used for interrupt initialization and updating.

**Parameters**
* [[Interrupt|Ext-Int-Enumerations#interrupt]] _extInt_: `extInt` specifies which interrupt should be modified. Take note that for Interrupt_0, the pin may **not** be reconfigured. Interrupt_0 will always use Pin B7.
* [[Pin|SUBLIBinal-Enumerations#pin]] _pin_: `pin` specifies which pin should be used as the interrupt trigger. To see available pins, please refer to the [[pin documentation|External-Interrupt-Pins]].
* [[Polarity|Ext-Int-Enumerations#polarity]] _polarity_: this specifies what type of edge an interrupt should be triggered on.
* [[boolean|SUBLIBinal-Enumerations#boolean]] _enable_: this defines whether an interrupt is enabled on initialization or not.
* [[Resistor|Ext-Int-Enumerations#resistor]] _resistor_: this specifies whether a pull-up or pull-down resistor should be used internally.
* void * _callback_: This is the callback function that will be triggered when an interrupt is generated. Please refer to [[the callback function|Important-Library-Features#the-callback-function]] for more information.

_[[top|Ext-Int-Structures]]_