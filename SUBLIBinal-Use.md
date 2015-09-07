# SUBLIBinal Library Use
This wiki page describes how SUBLIBinal is intended to be used on a basic level. Please refer to the table of contents to be redirected to the appropriate documentation

### Library Use
* [[Basic Implementation-Use#basic-implementation]]
* [[Callback Functions|SUBLIBinal-Use#callback-functions]]
* [[Background Processes|SUBLIBinal-Use#background-processes]]
* [[Interrupts|SUBLIBinal-Use#interrupts]]

---

### Basic Implementation
SUBLIBinal has been developed in a way that is intuitive and easy to use. The basic implementation of the library is to declare a structure for configuration, fill in the structure, and then call an initialization function. Configuration structures are typically named XXX_Config and initialization functions are typically named initialize_XXX(), where XXX refers to the module that you are implementing.  Please refer to the [[main page|Home#features]] for a list of available features within SUBLIBinal.
A typical example of a timer implementation is shown below.

```C
//....
int main() 
{
    Timer_Config configuration = {0};
    //....fill out structure
    initialize_Timer(configuration);

    while (1)
    {

    }
}
//....

```

### Callback Functions