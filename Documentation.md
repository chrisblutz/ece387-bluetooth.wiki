## Table of Contents

- [Library Settings](#library-settings)
  - [Clock, Pin, and Timer Configuration](#clock-pin-and-timer-configuration)
    - [`F_CPU`](#f_cpu)
    - [`BT_RX_*`](#bt_rx_)
    - [`BT_TX_*`](#bt_tx_)
    - [`BT_STATE_*`](#bt_state_)
    - [`BT_TIMER_*`](#bt_timer_)
  - [Functionality Configuration](#functionality-configuration)
    - [`BT_BAUD_RATE`](#bt_baud_rate)
    - [`BT_ENABLE_CONNECTION_HANDLER` and `BT_ENABLE_DISCONNECTION_HANDLER`](#bt_enable_connection_handler-and-bt_enable_disconnection_handler)
    - [`BT_TIMEOUT_MS`](#bt_timeout_ms)
    - [`BT_UART_ENDIANNESS`](#bt_uart_endianness)
    - [`BT_ENABLE_CONFIGURATION_FUNCTIONS`](#bt_enable_configuration_functions)
    - [`BT_ENABLE_COMPLEX_OBJECT_RX_TX_FUNCTIONS`](#bt_enable_complex_object_rx_tx_functions)

## Library Settings

All user-configurable settings for the Bluetooth library can be found in `bluetooth_settings.h`.  Each setting (and possible values) are detailed below.

### Clock, Pin, and Timer Configuration

#### `F_CPU` 

This value should be set to the clock speed of the device running the Bluetooth library.  By default, this is set to 16MHz (the clock speed for the Arduino Uno Rev. 3).  This value may also be provided on the command line at compile time, in which case this value in the header file is ignored.

#### `BT_RX_*`

These pin settings determine which pin is used for the UART receiver.  By default, this is set up to pin `PD3` (digital pin `3`).

**Note:** The RX in on the microcontroller side corresponds to the TX pin on the Bluetooth side (since the Bluetooth module "transmits" to the microcontroller "receiver").

#### `BT_TX_*`

These pin settings determine which pin is used for the UART transmitter.  By default, this is set up to pin `PD2` (digital pin `2`).

**Note:** The TX in on the microcontroller side corresponds to the RX pin on the Bluetooth side (since the microcontroller "transmits" to the Bluetooth module "receiver").

#### `BT_STATE_*`

These pin settings determine which pin is used for the Bluetooth module's `STATE` output.

#### `BT_TIMER_*`

These settings determine how the timer is set up for the baud rate clock.  All computation of tick count and timer comparison values is performed internally, so these settings only initialize the prescaler value and the interrupt vectors.

By default, these settings are set up to use `TIMER0` with a prescaler of `8`.

### Functionality Configuration

#### `BT_BAUD_RATE`

This value controls the baud rate for the UART connection to the Bluetooth module.  By default, this is 9,600bit/sec.  The datasheet for the HM-11 contains a list of all supported baud rates, and the appropriate AT command must be used to update the baud rate on the Bluetooth module's side of the UART connection before the library will function correctly under another baud rate.

Also, the library is set up by default to use an 8-bit timer.  Depending on the baud rate chosen, the tick count required to produce it may necessitate a larger timer.  A warning during compilation should appear if this is the case.

#### `BT_ENABLE_CONNECTION_HANDLER` and `BT_ENABLE_DISCONNECTION_HANDLER`

These values control whether the library will run special code blocks when a remote device connects or disconnects from the Bluetooth module (`1` for enabled, `0` for disabled).  By default, these are disabled.

If either of these are enabled, their respective handler must also be defined.  The handlers can be defined as `BT_ON_CONNECTION { /* actions */ }` and `BT_ON_DISCONNECTION { /* actions */ }`.

#### `BT_TIMEOUT_MS`

This value is used when reading consecutive bytes (e.g. in AT command responses where no terminator is used), and it determines how long the library will wait before indicating that no further bytes are available.  The default value is 50 milliseconds.

Setting this value too low may cause problems for configuration commands or other read/write operations, especially if the Bluetooth module does not send all bytes immediately one after another (e.g. if there is a delay between them).

#### `BT_UART_ENDIANNESS`

This value determines how integer values are read off of the UART connection.  If the value is `0`, this indicates big-endianness, which means that the first byte read becomes the most significant byte in the resulting integer (e.g. reading bytes `0x11 0x22 0x33 0x44` would result in an integer value of `0x11223344`).  A value of `1` indicates little-endianness, which means that the first byte becomes the least significant byte in the resulting integer (e.g. reading bytes `0x11 0x22 0x33 0x44` would result in an integer value of `0x44332211`).  The default value is `0` (big-endianness).

#### `BT_ENABLE_CONFIGURATION_FUNCTIONS`

This value determines if the AT configuration functions are compiled with the library.  Since the configuration functions are usually only used when initially configuring the Bluetooth module, there may not be a need for them in the actual Bluetooth program.  Disabling them in the actual program (after configuring the module with another program) can result in a reduction of ~3KB from the flash memory space required by the library.

#### `BT_ENABLE_COMPLEX_OBJECT_RX_TX_FUNCTIONS`

This value determines if the advanced I/O functions (`readString()`, `writeInt32()`, etc.) are compiled with the library.  Since these may not be required by every program, they may be disabled if they are not needed, which results in a reduction of ~1KB from the flash memory space required by the library.

## Configuration Functions

## UART and I/O