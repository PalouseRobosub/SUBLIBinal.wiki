# SPI Structures
This page outlines the structures implemented within the SPI peripheral library within SUBLIBinal. Please select the appropriate structure from the list below to be redirected to appropriate documentation.

### Structures
* [[SPI_Data|SPI-Structures#spi_data]]
* [[SPI_Config|SPI-Structures#spi_config]]

---

### SPI_Data
**Definition**  
```C
    typedef struct SPI_DATA {
        Queue Rx_queue;
        Queue Tx_queue;
        boolean is_idle;
    } SPI_Data;
```
**Description**  
The SPI Data structure is an internal structure for use by the SUBLIBinal library. A pointer to this structure is returned by the initialization function. This structure should not be modified by the user of the library and is intended to be used to query the status of the SPI module. The library will function normally if a pointer to the SPI function is not maintained in the main program.

**Parameters**  
* _Rx_queue_: The `Rx_queue` is an internal buffer used for received SPI communications.
* _Tx_queue_: The `Tx_queue` is an internal buffer used for transmission along the SPI communication line.
* _is_idle_: this parameter species whether or not the SPI module is currently idle.

_[[top|SPI-Structures]]_

---

### SPI_Config
**Definition**  
```C
    typedef struct SPI_CONFIG {
        uint speed;
        uint pb_clk;
        SPI_Channel which_spi; 
        uint8 clk_edge; 
        uint8 *tx_buffer_ptr; 
        uint tx_buffer_size; 
        void (*tx_callback); 
        boolean tx_en; 
        uint8 *rx_buffer_ptr; 
        uint rx_buffer_size; 
        void (*rx_callback); 
        boolean rx_en; 
    }SPI_Config;
```

**Description**  
The SPI configuration structure is used for initializing the SPI module. Not all sections of the structure must be initialized for proper functionality.

**Parameters**  
* _speed_: This specifies the baud rate that this desired for SPI communication
* _pb_clk_: This parameter is the speed of the peripheral bus clock that is running the SPI module and is used for configuring the communication speed
* _which_spi_: This parameter specifies which SPI channel should be configured
* _clk_edge_: This specifies when an activation occurs during SPI communication. This is defined as either a rising or a falling edge on the communication line.
* _tx_buffer_ptr_: This parameter should be a pointer to a buffer of memory to be used by the transmission section of SPI. This data must not leave scope, and can only be used by the SPI module. Modification of this memory can cause the SPI module to malfunction.
* _tx_buffer_size_: This should indicate the size of memory pointed to by `tx_buffer_ptr` in bytes.
* _tx_callback_: the `tx_callback` function will be triggered whenever a communication is encountered on the SPI transmission line. Please see [[callback functions|Important-Library-Features#the-callback-function]].
* _tx_en_: This parameter specifies whether or not the transmission section of the SPI module should be enabled.
* _rx_buffer_ptr_: This parameter should be a pointer to a buffer of memory to be used by the receiving section of SPI. This data must not leave scope, and can only be used by the SPI module. Modification of this memory can cause the SPI module to malfunction.
* _rx_buffer_size_: This parameter specifies the amount of data pointed to by `rx_buffer_ptr` in bytes.
* _rx_callback_:the `rx_callback` function will be triggered whenever a communication is encountered on the SPI receive line. Please see [[callback functions|Important-Library-Features#the-callback-function]].
* _rx_en_: This parameter specifies whether or not receiving should be enabled on the SPI module.

_[[top|SPI-Structures]]_
