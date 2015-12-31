# External Interrupt Functions
This page outlines the functions provided in the external interrupt peripheral library in SUBLIBinal. Please select the relevant function from the list below to be redirected to documentation.

### Functions:
* [[initialize_Interrupt|Ext-Int-Functions#initialize_interrupt]]
* [[disable_Interrupt|Ext-Int-Functions#disable_interrupt]]
* [[enable_Interrupt|Ext-Int-Functions#enable_interrupt]]

---

### initialize_Interrupt
**Definition**

`Error initialize_Interrupt(Interrupt_Config config);`

**Description**:  
This function initializes an interrupt with the supplied configuration. Resistor configuration and tristate variables are contained within this function and do not need to be implemented externally.

**Parameters**:
* [[Interrupt_Config|Ext-Int-Structures#interrupt-config]] _config_: this parameter is a completely filled out [[Interrupt_Config|Ext-Int-Structures#interrupt-config]] structure. All parameters should be initialized to some known value to ensure desired interrupt functionality is achieved.

**Return**

This function will return an error code associated with its success:
* `ERR_INVALID_ENUM`: This will be returned if the enumeration was not a valid enumeration for an external interrupt.
* `ERR_INVALID_PIN`: This will be returned if the specified pin is not available for the specified interrupt.
* `ERR_INVALID_POLARITY`: This will be returned if the polarity is specified as rising_or_falling. External interrupts only support single edge triggers.

_[[top|Ext-Int-Functions]]_

---

### disable_Interrupt
**Definition**

`void disable_Interrupt(Interrupt extInt);`

**Description**:  
This function simply disables the interrupt specified in the interrupt parameter.


**Parameters**:
* [[Interrupt|Ext-Int-Enumerations#interrupt]] _extInt_: this parameter specifies which [[Interrupt|Ext-Int-Enumerations#interrupt]] should be disabled.

_[[top|Ext-Int-Functions]]_

---

### enable_Interrupt
**Definition**

`void enable_Interrupt(Interrupt extInt);`

**Description**:
This function simply enables the interrupt specified in the interrupt parameter.

**Parameters**:  
* [[Interrupt|Ext-Int-Enumerations#interrupt]] _extInt_: this parameter specifies which [[Interrupt|Ext-Int-Enumerations#interrupt]] should be enabled.

_[[top|Ext-Int-Functions]]_

---


