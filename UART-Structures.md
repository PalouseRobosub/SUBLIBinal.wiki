# UART Structures
This page contains information about the structures used within the UART configuration and modification. Please refer to the list below to be redirected to the appropriate documentation.

### Structures
* [[UART_Data|UART-Structures#uart_data]]
* [[UART_Config|UART-Structures#uart_config]]

---

### UART_Data
**Definition**

```C
    typedef struct UART_DATA {
        Queue Rx_queue; 
        Queue Tx_queue; 
        boolean Tx_is_idle; 
    } UART_Data;
```

**Description**  
The `UART_Data` structure is used as an internal reference structure. It is handed back by the initialization function, but it should not be modified by the user in any way. The purpose of this structure is to query the current status of the UART. If this structure is modified, the UART could potentially malfunction.

**Parameters**  
* _Rx_queue_: This parameter is the receive buffer for the UART
* _Tx_queue_: This parameter is the transmission buffer for the UART
* _Tx_is_idle_: This parameter specifies whether the UART is currently transmitting or not



_[[top|UART-Structures]]_

---

### UART_Config
**Definition**

```C
    typedef struct UART_CONFIG {
        uint speed;
        uint pb_clk;
        UART_Channel which_uart;
        uint8 *rx_buffer_ptr;
        uint rx_buffer_size;
        uint8 *tx_buffer_ptr;
        uint tx_buffer_size;
        void (*rx_callback);
        void (*tx_callback);
        boolean tx_en;
        boolean rx_en;
    } UART_Config;
```

**Description**  
The `UART_Config` structure is used for UART configuration. This structure should be completely populated when configuring the UART for proper functionality.

**Parameters**  
* _speed_: This is the desired baud rate that the user would like the UART to run at.
* _pb_clk_: This parameter is a speed that the peripheral bus clock is running at. This is used to properly set the UART baud rate.
* _which_uart_: This specifies which UART channel should be configured.
* _rx_buffer_ptr_: This should be a pointer to an array of memory for use by the RX buffer of the UART.
* _rx_buffer_size_: This is a size (in bytes) of the data pointed to by `rx_buffer_ptr`.
* tx_buffer_ptr_: This is a pointer to an array of memory for use by the TX buffer of the UART. This buffer should be different than the RX buffer, as the memory must be distinctly different.
* _tx_buffer_size_: This parameter specifies (in bytes) the size of the data pointed to by `tx_buffer_ptr`.
* _rx_callback_: This is a callback function that will occur whenever a receive is completed on the UART channel. Please refer to the [[callback documentation|Important-Library-Features#the-callback-function]] for more information. 
* _tx_callback_: This is a callback function that will occur whenever a transmission on the UART occurs. Please refer to the [[callback documentation|Important-Library-Features#the-callback-function]] for more information. 
* _tx_en_: This parameter specifies whether the transmission functionality of the UART should be enabled or not.
* _rx_en_: This parameter specifies whether the receive functionality of the UART should be enabled or not

_[[top|UART-Structures]]_
